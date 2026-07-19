# Architecture — Domain

Pure business rules and invariants of the Kanban simulator. **Zero framework dependencies** (enforced by `DomainPurityTest`). This page is the reference for the model and the ubiquitous language.

Since **ADR-0038** the domain is split by bounded context into three Gradle modules
(`domain-simulation → domain-kanban → domain-common`); the package FQNs are unchanged
(`com.kanbanvision.domain.*`).

---

## Module partition

```mermaid
flowchart LR
    subgraph DS["domain-simulation — Simulation BC"]
      SIM["Simulation · Scenario · ScenarioRules<br/>SimulationEngine · DailySnapshot · Movement<br/>Decision · DomainEvent · SimulationError<br/>ids: SimulationId · ScenarioId"]
    end
    subgraph DK["domain-kanban — Kanban Management BC"]
      KAN["Board · Card · Step · Worker · Ability<br/>Organization · Tribe · Squad · PolicySet<br/>KanbanError · ids: BoardId · StepId · CardId"]
    end
    subgraph DC["domain-common — base kernel"]
      COM["Domain&lt;ID&gt; · Audit<br/>DomainError (interface) · CommonError"]
    end
    DS --> DK --> DC
    DS --> DC
```

---

## Base contracts (`domain-common`)

- `interface Domain<ID> { val id: ID; val audit: Audit }` — every entity implements it; `ID` is a per-context value class (ADR-0034) or `String`.
- `Audit(createdAt, updatedAt, deletedAt?)` — `updatedAt`/`deletedAt` never precede `createdAt`.
- `interface DomainError` (open) + `sealed interface CommonError : DomainError` (generic errors).
- **Opaque value-class IDs** (ADR-0034), split by context in `Refs.kt`: `BoardId`/`StepId`/`CardId` in `domain-kanban`, `SimulationId`/`ScenarioId` in `domain-simulation` — `@JvmInline value class`, framework-free, serialized as `String` at the boundary (`Step.board: BoardId`, `Card.step: StepId`).

---

## Aggregates

### `Board` — Kanban board aggregate root

```kotlin
Board.create(name): Board
Board.addStep(name, requiredAbility): Board   // unique step name per board; position = steps.size
Board.addCard(step: StepRef, title, description = ""): Board   // step must belong to the board
```

> **Note:** `Board` is a fully modeled aggregate, but after GAP-BF it has **no repository or use case** wired — there is no `Board` persistence today (see [SQL Persistence](Architecture-SQL-Persistence)). The `create`/`addStep`/`addCard` invariants are exercised by domain tests. When Board management is wired, load steps/cards and hydrate (`board.copy(steps = …)`) before calling the aggregate methods.

### `Simulation` — simulation aggregate root

```kotlin
Simulation.create(name, organization, scenario, status = DRAFT): Simulation  // currentDay = 1
Simulation.withStatus(status) · advanceDay() · appendDecision(d) · appendSnapshot(s)
```

Fields: `name`, `currentDay: SimulationDay`, `status`, `organization`, `scenario`, `decisions: List<Decision>`, `history: List<DailySnapshot>`. Day execution is **not** an aggregate method — it's the `SimulationEngine` domain service (below).

---

## Domain model

```mermaid
classDiagram
direction LR

class Domain~ID~ { <<interface>> +id: ID +audit: Audit }
class Audit { +createdAt: Instant +updatedAt: Instant +deletedAt: Instant? }

class Organization { +name: String +tribes: List~Tribe~ }
class Tribe { +name: String +squads: List~Squad~ }
class Squad { +name: String +workers: List~Worker~ }
class Worker { +name: String +abilities: Set~Ability~ +generateDailyCapacities(rng) Map +canExecute(step) Bool }
class Ability { +name: AbilityName +seniority: Seniority }

class Board { +name: String +steps: List~Step~ +create(name) +addStep(name, ability) +addCard(step, title, desc) }
class Step { +board: BoardId +name: String +position: Int +requiredAbility: AbilityName +cards: List~Card~ +workers: List~Worker~ +assignWorker(w) +executeCard(w, card, caps) ExecutionResult }
class Card { +step: StepId +title +position: Int +serviceClass: ServiceClass +state: CardState +agingDays: Int +analysisEffort +developmentEffort +testEffort +deployEffort +advance() +block() +moveTo(step,pos) +consumeEffort(ab,pts,now) +incrementAge() }

class Simulation { +name: String +currentDay: SimulationDay +status: SimulationStatus +decisions: List~Decision~ +history: List~DailySnapshot~ }
class Scenario { +name: String +rules: ScenarioRules +board: Board }
class ScenarioRules { +policySet: PolicySet +wipLimit: Int +teamSize: Int +seedValue: Long }
class PolicySet { +wipLimit: Int }

class DailySnapshot { +simulation: SimulationId +scenario: ScenarioId +day: SimulationDay +metrics: FlowMetrics +movements: List~Movement~ }
class FlowMetrics { +throughput: Int +wipCount: Int +blockedCount: Int +avgAgingDays: Double }
class Movement { +type: MovementType +cardId: CardId +day: SimulationDay +reason: String }

class AbilityName { <<enum>> PRODUCT_MANAGER DEVELOPER TESTER DEPLOYER }
class Seniority { <<enum>> JR PL SR }
class CardState { <<enum>> TODO IN_PROGRESS BLOCKED DONE }
class ServiceClass { <<enum>> STANDARD EXPEDITE FIXED_DATE INTANGIBLE }
class MovementType { <<enum>> MOVED BLOCKED UNBLOCKED COMPLETED }
class SimulationStatus { <<enum>> DRAFT RUNNING PAUSED FINISHED }

class Decision { <<sealed>> }
class MoveItem { +cardId }
class BlockItem { +cardId +reason }
class UnblockItem { +cardId }
class AddItem { +title +serviceClass }

Organization "1" --> "*" Tribe
Tribe "1" --> "*" Squad
Squad "1" --> "*" Worker
Worker "1" --> "*" Ability
Simulation "1" --> "1" Organization
Simulation "1" --> "1" Scenario
Simulation "1" --> "*" DailySnapshot
Scenario "1" --> "1" ScenarioRules
Scenario "1" --> "1" Board
ScenarioRules "1" --> "1" PolicySet
Board "1" --> "*" Step
Step "1" --> "*" Card
Step "1" --> "*" Worker
DailySnapshot "1" --> "1" FlowMetrics
DailySnapshot "1" --> "*" Movement
MoveItem ..|> Decision
BlockItem ..|> Decision
UnblockItem ..|> Decision
AddItem ..|> Decision
```

---

## Card state machine

```mermaid
stateDiagram-v2
    [*] --> TODO : created
    TODO --> IN_PROGRESS : advance() — WIP ok
    IN_PROGRESS --> BLOCKED : block()
    BLOCKED --> IN_PROGRESS : advance()
    IN_PROGRESS --> DONE : advance() [effort complete]
    DONE --> [*]
```

---

## `SimulationEngine` — deterministic domain service

A pure `object` (no state, no side effects), surfaced to use cases via `SimulationEnginePort`/`DefaultSimulationEngine`:

```
SimulationEngine.runDay(simulation, decisions, seed) → SimulationResult
```

Per-day pipeline (immutable; each phase returns its cards + movements, concatenated with `+`):

1. **`applyDecisions`** — `MoveItem` / `BlockItem` / `UnblockItem` / `AddItem`.
2. **`autoAdvance`** — advances `TODO` cards respecting `wipLimit`, ordered by `orderTodoByPriority`.
3. **worker execution** — per step (by position) then per worker (by id), seeded via a stable seed (`simulationSeed + day + workerId + stepId`); `Card.consumeEffort(ability, pts, now)` takes `now` explicitly.
4. **aging** — `incrementAge()` for non-DONE cards.
5. **metrics** — `FlowMetrics` (throughput, WIP, blocked, aging).
6. **snapshot** — `DailySnapshot` with movements + metrics; advance `currentDay`; append.

`Decision` is a sealed interface, so the engine has no `payload["cardId"] ?: return` null-guards (ADR-0018).

---

## Business rules

**Org structure** — `Organization → tribes → squads → workers`; every worker has ≥ 1 `Ability` with a `Seniority`; a worker with `TESTER` must also have `DEPLOYER`. `Worker.generateDailyCapacities` gives `DEPLOYER` unlimited capacity (`Int.MAX_VALUE`) and 0 for unheld abilities.

**Board & flow** — unique step name per board; `addCard` validates the step belongs to the board; `Step.assignWorker` requires the step's `requiredAbility`; cards advance only after the current step's remaining effort is consumed.

**Service classes (Burrows)** — scheduling via `orderTodoByPriority`:

| Class | Priority | Behaviour |
|---|---|---|
| `EXPEDITE` | Highest | Bypasses WIP limit; front of the queue |
| `FIXED_DATE` | High | Deadline-driven urgency |
| `STANDARD` | Normal | Shuffled within the class |
| `INTANGIBLE` | Lowest | Yields to all others (tech debt / DX) |

**Errors & events** — `DomainError` is an **open interface** (`domain-common`) with per-context `sealed` groups so each group can live in its own module (ADR-0038): `CommonError` (`ValidationError`, `PersistenceError`, `ServiceUnavailable`, `Forbidden`) in `domain-common`; `KanbanError` (`BoardNotFound`, `CardNotFound`, `StepNotFound`, `OrganizationNotFound`) in `domain-kanban`; `SimulationError` (`SimulationNotFound`, `InvalidDecision`, `DayAlreadyExecuted`) in `domain-simulation`. The top-level `when` loses exhaustiveness → the HTTP mapper is total with a fail-closed `else`. `DomainEvent` (sealed, `domain-simulation`): `SimulationCreated`, `SimulationDayExecuted`, `CardMoved/Blocked/Unblocked/Completed` (ADR-0010).

## References

[Architecture](Architecture) · [Architecture Usecases](Architecture-Usecases) · ADR-0010 · ADR-0018 · `/ddd` skill
