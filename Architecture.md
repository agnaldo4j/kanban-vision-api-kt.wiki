# Architecture

## Overview

The project follows **Clean Architecture / Hexagonal Architecture** with four main modules:

- `domain`: pure business model and simulation rules.
- `usecases`: application services (commands/queries), orchestration, repository ports.
- `sql_persistence`: PostgreSQL adapters, JDBC repositories, Flyway migrations, JSON serializers.
- `http_api`: Ktor routes, DTOs, DI wiring, auth, observability endpoints.

Compatibility note:

- The API and persistence are moving from legacy naming (`Column`) to domain naming (`Step`).
- Current contracts still expose `columnId` and `ColumnRepository` for compatibility while `Step` and `StepRepository` are preferred in new domain-facing flows.

---

## C4 - Context

```mermaid
flowchart LR
    user["Product Owner / Player"]
    api["Kanban Vision API (Ktor)"]
    db["PostgreSQL"]
    obs["Prometheus + Grafana + OTel"]

    user -->|"REST/JSON"| api
    api -->|"read/write"| db
    api -->|"metrics/traces/logs"| obs
```

## C4 - Containers

```mermaid
flowchart TB
    subgraph app["Kanban Vision API"]
      http["http_api\nKtor routes + DTO + DI"]
      usecases["usecases\nApplication services + ports"]
      domain["domain\nEntities + Value Objects + SimulationEngine"]
      persistence["sql_persistence\nJDBC adapters + Flyway + serializers"]
    end

    db["PostgreSQL"]
    monitor["Prometheus/Grafana"]

    http --> usecases
    usecases --> domain
    usecases --> persistence
    persistence --> db
    http --> monitor
```

## C4 - Components (Application Core)

```mermaid
flowchart LR
    routes["Routes\n(Board/Card/Step/Scenario)"]
    uc["Use Cases\nCreate/Get/RunDay/..."]
    ports["Ports\nBoardRepository, CardRepository,\nStepRepository, ScenarioRepository,..."]
    sim["SimulationEnginePort\n(DefaultSimulationEngine)"]
    domain["Domain\nScenario, SimulationState, SimulationContext,\nCard, Step, Worker, ..."]
    adapters["JDBC Adapters\nJdbc*Repository"]

    routes --> uc
    uc --> ports
    uc --> sim
    sim --> domain
    adapters --> ports
```

---

## Class Diagram - Domain (Main)

```mermaid
classDiagram
    class Organization {
      +String id
      +String name
      +List~Tribe~ tribes
      +Audit audit
    }

    class Tribe {
      +String id
      +String name
      +List~Squad~ squads
      +Audit audit
    }

    class Squad {
      +String id
      +String name
      +List~Worker~ workers
      +Audit audit
    }

    class Worker {
      +String id
      +String name
      +Set~Ability~ abilities
      +hasAbility(AbilityName) Boolean
      +generateDailyCapacities(Random, Int, Int) Map~AbilityName,Int~
    }

    class Ability {
      +String id
      +AbilityName name
      +Seniority seniority
      +Audit audit
    }

    class Board {
      +String id
      +String name
      +List~Step~ columns
      +addColumn(String, AbilityName) Step
      +addCard(Step, String, String) Card
    }

    class Step {
      +String id
      +String boardId
      +String name
      +Int position
      +AbilityName requiredAbility
      +List~Card~ cards
      +canAssign(Worker) Boolean
      +assignWorker(Worker, Map~Worker,String~) Map~Worker,String~
      +assignWorkerByWorkerId(Worker, Map~String,String~) Map~String,String~
      +executeCard(Worker, Card, Map~AbilityName,Int~) ExecutionResult
    }

    class Card {
      +String id
      +String columnId
      +String title
      +String description
      +Int position
      +ServiceClass serviceClass
      +CardState state
      +Int agingDays
      +Int analysisEffort
      +Int developmentEffort
      +Int testEffort
      +Int deployEffort
      +Int remainingAnalysisEffort
      +Int remainingDevelopmentEffort
      +Int remainingTestEffort
      +Int remainingDeployEffort
      +moveTo(String, Int) Card
      +advance() Card
      +block() Card
      +incrementAge() Card
      +consumeEffort(AbilityName, Int) Card
      +remainingEffortFor(AbilityName) Int
    }

    class Scenario {
      +String id
      +String organizationId
      +ScenarioConfig config
      +String boardId
    }

    class SimulationState {
      +SimulationDay currentDay
      +List~Card~ cards
      +PolicySet policySet
      +SimulationContext? context
    }

    class SimulationContext {
      +String organizationId
      +String boardId
      +List~Step~ steps
      +List~Tribe~ tribes
      +Map~String,String~ workerAssignments
    }

    class DailySnapshot {
      +String scenarioId
      +SimulationDay day
      +FlowMetrics metrics
      +List~Movement~ movements
    }

    Organization "1" o-- "*" Tribe
    Tribe "1" o-- "*" Squad
    Squad "1" o-- "*" Worker
    Worker "1" o-- "*" Ability
    Board "1" o-- "*" Step
    Step "1" o-- "*" Card
    Scenario --> SimulationState
    SimulationState --> Card
    SimulationState --> SimulationContext
    SimulationContext --> Step
    SimulationContext --> Tribe
    Scenario --> DailySnapshot
```

## Class Diagram - Modules and Ports

```mermaid
classDiagram
    class HttpApiModule
    class UseCasesModule
    class DomainModule
    class SqlPersistenceModule

    class BoardRepository
    class CardRepository
    class ColumnRepository
    class StepRepository
    class OrganizationRepository
    class ScenarioRepository
    class SnapshotRepository
    class SimulationEnginePort

    class JdbcBoardRepository
    class JdbcCardRepository
    class JdbcStepRepository
    class JdbcStepDomainRepository
    class JdbcOrganizationRepository
    class JdbcScenarioRepository
    class JdbcSnapshotRepository
    class DefaultSimulationEngine

    HttpApiModule --> UseCasesModule
    UseCasesModule --> DomainModule
    UseCasesModule ..> BoardRepository
    UseCasesModule ..> CardRepository
    UseCasesModule ..> ColumnRepository
    UseCasesModule ..> StepRepository
    UseCasesModule ..> OrganizationRepository
    UseCasesModule ..> ScenarioRepository
    UseCasesModule ..> SnapshotRepository
    UseCasesModule ..> SimulationEnginePort

    JdbcBoardRepository ..|> BoardRepository
    JdbcCardRepository ..|> CardRepository
    JdbcStepRepository ..|> ColumnRepository
    JdbcStepDomainRepository ..|> StepRepository
    JdbcOrganizationRepository ..|> OrganizationRepository
    JdbcScenarioRepository ..|> ScenarioRepository
    JdbcSnapshotRepository ..|> SnapshotRepository
    DefaultSimulationEngine ..|> SimulationEnginePort

    SqlPersistenceModule --> JdbcBoardRepository
    SqlPersistenceModule --> JdbcCardRepository
    SqlPersistenceModule --> JdbcStepRepository
    SqlPersistenceModule --> JdbcStepDomainRepository
    SqlPersistenceModule --> JdbcOrganizationRepository
    SqlPersistenceModule --> JdbcScenarioRepository
    SqlPersistenceModule --> JdbcSnapshotRepository
```

---

## Sequence Diagram - Create Scenario

```mermaid
sequenceDiagram
    actor Client
    participant Routes as ScenarioRoutes
    participant UC as CreateScenarioUseCase
    participant OrgRepo as OrganizationRepository
    participant ScRepo as ScenarioRepository

    Client->>Routes: POST /scenarios (organizationId, wipLimit, teamSize, seedValue)
    Routes->>UC: execute(CreateScenarioCommand)
    UC->>OrgRepo: findById(organizationId)
    OrgRepo-->>UC: Organization
    UC->>UC: Scenario.create + SimulationState.initial(scenario, config, organization.tribes)
    UC->>ScRepo: save(scenario)
    UC->>ScRepo: saveState(scenarioId, initialState)
    ScRepo-->>UC: OK
    UC-->>Routes: Right(scenarioId)
    Routes-->>Client: 201 Created
```

## Sequence Diagram - Run Day

```mermaid
sequenceDiagram
    actor Client
    participant Routes as ScenarioRoutes
    participant UC as RunDayUseCase
    participant ScRepo as ScenarioRepository
    participant SnapRepo as SnapshotRepository
    participant Engine as SimulationEnginePort

    Client->>Routes: POST /scenarios/{id}/run (decisions[])
    Routes->>UC: execute(RunDayCommand)
    UC->>ScRepo: findById(id)
    UC->>ScRepo: findState(id)
    UC->>UC: validate context organizationId/boardId
    UC->>UC: validate assignments (known worker/step, same board, required ability)
    UC->>SnapRepo: findByDay(id, currentDay)
    SnapRepo-->>UC: null (not executed yet)
    UC->>Engine: runDay(id, state, decisions, seed)
    Engine->>Engine: apply decisions + auto-advance
    Engine->>Engine: execute assigned workers on step cards (stable seed per day/worker/step)
    Engine-->>UC: SimulationResult(newState, snapshot)
    UC->>ScRepo: saveState(id, newState)
    UC->>SnapRepo: save(snapshot)
    UC-->>Routes: Right(snapshot)
    Routes-->>Client: 200 OK (DailySnapshotResponse)
```

## Sequence Diagram - Create Step and Create Card

```mermaid
sequenceDiagram
    actor Client
    participant StepRoute as StepRoutes
    participant StepUC as CreateStepUseCase
    participant BoardRepo as BoardRepository
    participant StepRepo as StepRepository

    Client->>StepRoute: POST /steps (boardId, name, requiredAbility)
    StepRoute->>StepUC: execute(CreateStepCommand)
    StepUC->>BoardRepo: findById(boardId)
    StepUC->>StepRepo: findByBoardId(boardId)
    StepUC->>StepUC: Step.create(position = existingSteps.size)
    StepUC->>StepRepo: save(step)
    StepUC-->>StepRoute: Right(stepId)
    StepRoute-->>Client: 201 Created
```

```mermaid
sequenceDiagram
    actor Client
    participant CardRoute as CardRoutes
    participant CardUC as CreateCardUseCase
    participant ColRepo as ColumnRepository
    participant BoardRepo as BoardRepository
    participant CardRepo as CardRepository

    Client->>CardRoute: POST /cards (columnId, title, description)
    CardRoute->>CardUC: execute(CreateCardCommand)
    CardUC->>ColRepo: findById(columnId)
    CardUC->>BoardRepo: findById(boardId)
    CardUC->>CardRepo: findByColumnId(columnId)
    CardUC->>CardUC: board.addCard(step, title, description)
    CardUC->>CardRepo: save(card)
    CardUC-->>CardRoute: Right(cardId)
    CardRoute-->>Client: 201 Created
```

---

## Design Notes

- Domain remains the single source of business invariants.
- `Step` is the flow stage model; legacy `Column` naming remains only where compatibility contracts still require it.
- `Organization` replaced legacy `Tenant` semantics.
- `SimulationState` now carries `SimulationContext`, binding the simulation to `organizationId`, `boardId`, `steps`, team structure (`tribes/squads/workers`) and worker-step assignments.
- `RunDayUseCase` validates `SimulationContext` consistency before execution: scenario/org-board match, assignment references, step board ownership, and worker required ability.
- Worker execution is integrated through `Step.executeCard`, consuming card effort by required ability and daily worker capacities.
- Assigned-worker execution uses a stable seed derived from simulation seed + day + workerId + stepId to keep runs reproducible and robust to internal refactors.
- Persistence serializers keep transitional decode compatibility (`items` and `workItemId`) for old JSON payloads.
