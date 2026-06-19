# Architecture Domain

## Responsabilidade

O módulo `domain` concentra regras de negócio puras e invariantes do simulador Kanban.
**Zero dependências de framework.** Este documento é a base oficial para evolução do modelo e da linguagem ubíqua do projeto.

---

## Object References (OO Refs)

A partir do PR #91, relações entre agregados usam **referências tipadas** em vez de `String` ids soltos. O arquivo `Refs.kt` define:

```kotlin
data class BoardRef(val id: String)
data class StepRef(val id: String)
data class SimulationRef(val id: String)
data class ScenarioRef(val id: String)

// Extension functions
fun Board.toRef() = BoardRef(id)
fun Step.toRef() = StepRef(id)
fun Simulation.toRef() = SimulationRef(id)
fun Scenario.toRef() = ScenarioRef(id)
```

`Step.board: BoardRef` e `Card.step: StepRef` garantem que o compilador detecte referências cruzadas incorretas em tempo de compilação.

---

## Board como Aggregate Root

`Board` é o Aggregate Root do contexto de gestão Kanban (PR #73 — GAP-I):

```kotlin
Board.addStep(name, requiredAbility)   // valida unicidade de nome por board
Board.addCard(step: StepRef, title, description)  // valida que step pertence ao board
```

Use cases devem **hidratar** o board antes de chamar estes métodos:
```kotlin
// Padrão obrigatório em use cases
val steps = stepRepository.findByBoardId(boardId)
val hydratedBoard = board.copy(steps = steps)
hydratedBoard.addStep(name, ability) // invariante verificada
```

---

## Modelo de Domínio

```mermaid
classDiagram
direction LR

class Domain {
  <<interface>>
  +id: String
  +audit: Audit
}

class Audit {
  +createdAt: Instant
  +updatedAt: Instant?
  +deletedAt: Instant?
}

class Organization {
  +id: String
  +name: String
  +tribes: List~Tribe~
  +audit: Audit
}

class Tribe {
  +id: String
  +name: String
  +squads: List~Squad~
  +audit: Audit
}

class Squad {
  +id: String
  +name: String
  +workers: List~Worker~
  +audit: Audit
}

class Worker {
  +id: String
  +name: String
  +abilities: Set~Ability~
  +audit: Audit
  +generateDailyCapacities(random) Map
}

class Ability {
  +id: String
  +name: AbilityName
  +seniority: Seniority
  +audit: Audit
}

class Board {
  +id: String
  +name: String
  +steps: List~Step~
  +audit: Audit
  +addStep(name, ability) Either~DomainError, Board~
  +addCard(step, title, desc) Either~DomainError, Board~
}

class Step {
  +id: String
  +board: BoardRef
  +name: String
  +position: Int
  +requiredAbility: AbilityName
  +cards: List~Card~
  +workers: List~Worker~
  +audit: Audit
  +assignWorker(worker) Step
  +executeCard(worker, card, caps) ExecutionResult
}

class Card {
  +id: String
  +step: StepRef
  +title: String
  +description: String
  +position: Int
  +serviceClass: ServiceClass
  +state: CardState
  +agingDays: Int
  +analysisEffort: Int
  +developmentEffort: Int
  +testEffort: Int
  +deployEffort: Int
  +audit: Audit
  +advance() Card
  +block() Card
  +moveTo(step, pos) Card
  +consumeEffort(ability, pts, now) Card
  +incrementAge() Card
}

class Simulation {
  +id: String
  +organization: Organization
  +scenario: Scenario
  +currentDay: SimulationDay
  +status: SimulationStatus
  +audit: Audit
}

class Scenario {
  +id: String
  +simulation: SimulationRef
  +board: Board
  +rules: ScenarioRules
  +decisions: List~Decision~
  +history: List~DailySnapshot~
  +audit: Audit
}

class ScenarioRules {
  +wipLimit: Int
  +teamSize: Int
  +seedValue: Long
}

class DailySnapshot {
  +id: String
  +day: SimulationDay
  +metrics: FlowMetrics
  +movements: List~Movement~
  +audit: Audit
}

class FlowMetrics {
  +throughput: Int
  +wipCount: Int
  +blockedCount: Int
  +avgAgingDays: Double
}

class Movement {
  +id: String
  +type: MovementType
  +cardId: String
  +day: SimulationDay
  +reason: String
}

class AbilityName {
  <<enumeration>>
  PRODUCT_MANAGER
  DEVELOPER
  TESTER
  DEPLOYER
}

class Seniority {
  <<enumeration>>
  JR
  PL
  SR
}

class CardState {
  <<enumeration>>
  TODO
  IN_PROGRESS
  BLOCKED
  DONE
}

class ServiceClass {
  <<enumeration>>
  EXPEDITE
  STANDARD
  DATE_DRIVEN
  INTANGIBLE
}

class Decision {
  <<interface sealed>>
}

class Decision_MoveItem {
  +cardId: String
}

class Decision_BlockItem {
  +cardId: String
  +reason: String
}

class Decision_UnblockItem {
  +cardId: String
}

class Decision_AddItem {
  +title: String
  +serviceClass: ServiceClass
}

class MovementType {
  <<enumeration>>
  MOVED
  BLOCKED
  UNBLOCKED
  COMPLETED
}

class SimulationStatus {
  <<enumeration>>
  DRAFT
  RUNNING
  PAUSED
  FINISHED
}

Organization ..|> Domain
Tribe ..|> Domain
Squad ..|> Domain
Worker ..|> Domain
Ability ..|> Domain
Board ..|> Domain
Step ..|> Domain
Card ..|> Domain
Simulation ..|> Domain
Scenario ..|> Domain
DailySnapshot ..|> Domain
Movement ..|> Domain

Organization "1" --> "*" Tribe
Tribe "1" --> "*" Squad
Squad "1" --> "*" Worker
Worker "1" --> "*" Ability

Simulation "1" --> "1" Organization
Simulation "1" --> "1" Scenario
Scenario "1" --> "1" ScenarioRules
Scenario "1" --> "1" Board
Board "1" --> "*" Step
Step "1" --> "*" Card
Step "1" --> "*" Worker

Simulation "1" --> "*" DailySnapshot
DailySnapshot "1" --> "1" FlowMetrics
DailySnapshot "1" --> "*" Movement

Simulation --> SimulationStatus
Card --> CardState
Card --> ServiceClass
Ability --> AbilityName
Ability --> Seniority

Decision_MoveItem ..|> Decision
Decision_BlockItem ..|> Decision
Decision_UnblockItem ..|> Decision
Decision_AddItem ..|> Decision
Decision_AddItem --> ServiceClass
```

---

## Máquina de Estados — Card

```mermaid
stateDiagram-v2
    [*] --> TODO : criado
    TODO --> IN_PROGRESS : advance() — WIP limit ok
    IN_PROGRESS --> BLOCKED : block()
    BLOCKED --> IN_PROGRESS : advance()
    IN_PROGRESS --> DONE : advance() [esforço concluído]
    DONE --> [*]
```

---

## SimulationEngine

`SimulationEngine` é um `object` puro e determinístico (sem estado, sem side effects):

```
SimulationEngine.runDay(simulation, decisions, seed) → SimulationResult
```

**Fluxo de execução por dia — pipeline imutável (GAP-AC ✅):**

Cada fase retorna `Pair<List<Card>, List<Movement>>`; `runDay` acumula movimentos com `+` (list concatenation) sem estado partilhado:

1. `applyDecisions(cards, board, decisions, day, rng)` — aplica `Decision.MoveItem`, `BlockItem`, `UnblockItem`, `AddItem`
2. `autoAdvance(cards, wipLimit, day, rng)` — avança cards `TODO` respeitando WIP limit; usa `orderTodoByPriority` (GAP-AA ✅)
3. Executar workers por step (order: posição do step → id do worker); `Card.consumeEffort(ability, pts, now)` recebe `now` explicitamente (GAP-AB ✅)
4. Envelhecer cards não-DONE (`incrementAge`)
5. Calcular `FlowMetrics` (throughput, WIP, blocked, aging)
6. Gerar `DailySnapshot` com movimentos e métricas
7. Retornar `SimulationResult` (simulation atualizada + snapshot)

`Decision` é uma sealed interface com subtipos tipados (GAP-AD ✅) — elimina null-guards `payload["cardId"] ?: return` do engine.

Porta de abstração em `usecases/`: `SimulationEnginePort` — implementada por `DefaultSimulationEngine`.

---

## Regras de Negócio

### Estrutura organizacional
1. `Organization` contém `tribes → squads → workers`.
2. Todo worker tem ao menos uma `Ability` com `Seniority`.
3. Worker com `TESTER` deve também ter `DEPLOYER` (regra de domínio).

### Board e fluxo
1. `Board.addStep()` — valida unicidade de nome por board.
2. `Board.addCard()` — valida que `StepRef` pertence ao board.
3. `Step.assignWorker()` — valida que worker tem `requiredAbility`.
4. Cards avançam somente após completar esforço remanescente do step atual.

### Classes de serviço (Burrows — Kanban From the Inside)

Scheduling implementado via `orderTodoByPriority` — ordem `EXPEDITE > FIXED_DATE > STANDARD > INTANGIBLE` (GAP-AA ✅):

| Classe | Prioridade | Comportamento |
|--------|-----------|---------------|
| `EXPEDITE` | Máxima | Bypassa WIP limit; sempre na frente da fila |
| `DATE_DRIVEN` | Alta | Segunda prioridade — urgência deadline-driven |
| `STANDARD` | Normal | Ordem aleatória (shuffled) dentro da classe |
| `INTANGIBLE` | Baixa | Cede a todas as outras classes; tech debt e melhorias de DX |

### Identidade e auditabilidade
- Todo objeto implementa `Domain`: `id: String` (UUID) + `audit: Audit`.
- Referências entre agregados via **OO Refs** (`BoardRef`, `StepRef`, `SimulationRef`, `ScenarioRef`).

---

## Observação de Evolução

A evolução para múltiplos boards por simulação é permitida no futuro, desde que mantenha coerência com este documento e sem quebrar a linguagem ubíqua definida.