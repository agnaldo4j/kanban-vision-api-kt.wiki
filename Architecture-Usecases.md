# Architecture — Usecases

The application layer. It orchestrates domain rules and coordinates repositories/ports. No infrastructure logic; all flows return `Either<DomainError, T>` (Arrow).

## CQS

Input is one `Command` (mutation) or `Query` (read), each with `validate(): Either<DomainError.ValidationError, Unit>`. Every use case exposes `suspend fun execute(...): Either<DomainError, T>`.

| Command → Use case | Returns | Notes |
|---|---|---|
| `CreateSimulationCommand(organizationId, wipLimit, teamSize, seedValue)` → `CreateSimulationUseCase` | `String` (new id) | Multi-field validation via `zipOrAccumulate`; emits `SimulationCreated` |
| `RunDayCommand(simulationId, decisions)` → `RunDayUseCase` | `DailySnapshot` | Guards `DayAlreadyExecuted`; emits per-movement + `SimulationDayExecuted` events |

| Query → Use case | Returns |
|---|---|
| `GetSimulationQuery(simulationId)` → `GetSimulationUseCase` | `Simulation` |
| `ListSimulationsQuery(organizationId, page=1, size=20)` → `ListSimulationsUseCase` | `Page<Simulation>` (size 1..100) |
| `GetSimulationDaysQuery(simulationId)` → `GetSimulationDaysUseCase` | `List<DailySnapshot>` (sorted by day) |
| `GetDailySnapshotQuery(simulationId, day)` → `GetDailySnapshotUseCase` | `DailySnapshot` |
| `GetSimulationCfdQuery(simulationId)` → `GetSimulationCfdUseCase` | `CfdResult` (cumulative flow) |

The analytics queries (list / days / cfd) are ADR-0015.

## Ports

- **Repository ports** (`repositories/`, all `suspend` → `Either`) — **three**, after GAP-BF removed the unused Board/Step/Card ports: `OrganizationRepository`, `SimulationRepository` (`findAll(orgId, page, size)`, `countByOrganization`), `SnapshotRepository` (`findByDay`, `findAllBySimulation`).
- **`SimulationEnginePort`** + `DefaultSimulationEngine` — delegates day execution to the domain `SimulationEngine.runDay`; lets use-case tests mock the engine and lets the route wrap it in an OTel span.
- **`EventPublisherPort`** — publishes `DomainEvent`s (implemented by a Micrometer publisher — ADR-0010).

Support types: `Page<T>`, `CfdResult`/`CfdDataPoint`, `Timed` (execution timing).

---

## Component view

```mermaid
flowchart LR
    HTTP[http_api\nroute handlers] -->|Command / Query| UCs[Use cases\nsimulation/]
    UCs --> Repos[Repository ports\nrepositories/]
    UCs --> EPort[SimulationEnginePort]
    UCs --> Events[EventPublisherPort]
    Repos -->|implemented by| Infra[sql_persistence\nJdbc*Repository]
    EPort -->|DefaultSimulationEngine| Engine[domain\nSimulationEngine]
```

## RunDay sequence

```mermaid
sequenceDiagram
    autonumber
    participant HTTP as http_api
    participant UC as RunDayUseCase
    participant SimR as SimulationRepository
    participant SnR as SnapshotRepository
    participant Port as SimulationEnginePort
    participant Ev as EventPublisherPort

    HTTP->>UC: execute(RunDayCommand{simulationId, decisions})
    UC->>SimR: findById(simulationId)
    alt not found
        SimR-->>UC: Left(SimulationNotFound)
        UC-->>HTTP: Left(...)
    else found
        SimR-->>UC: Right(simulation)
        UC->>SnR: findByDay(simulationId, currentDay)
        alt day already executed
            SnR-->>UC: Right(existing)
            UC-->>HTTP: Left(DayAlreadyExecuted)
        else
            UC->>Port: runDay(simulation, decisions, seed)
            Port-->>UC: SimulationResult(updated, snapshot)
            UC->>SimR: save(updated)
            UC->>SnR: save(snapshot)
            UC->>Ev: publish(movement events + SimulationDayExecuted)
            UC-->>HTTP: Right(snapshot)
        end
    end
```

---

## Design rules

- Validate input before touching a repository.
- Domain errors are propagated via `Either`, never swallowed in the use case.
- Dependencies always point inward (`domain`), never to `http_api` (enforced by Konsist).
- Ports live here (interfaces); implementations live in `sql_persistence`.

## References

[Architecture](Architecture) · [Architecture Domain](Architecture-Domain) · [Architecture SQL Persistence](Architecture-SQL-Persistence) · ADR-0010 · ADR-0015 · ADR-0018
