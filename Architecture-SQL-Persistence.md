# Architecture — SQL Persistence

`sql_persistence` implements the repository ports (from `usecases/repositories/`) against PostgreSQL, with HikariCP pooling and Flyway migrations.

## Responsibilities

- Implement every repository port; return **domain entities**, never DB DTOs.
- Persist/read `Simulation` and `DailySnapshot` as JSON blobs (`kotlinx.serialization` surrogates).
- Convert infrastructure failures to `DomainError.PersistenceError` after logging the original stack trace.
- Own migrations via Flyway (the schema's single source of truth).

> **Persistence stack (ADR-0014):** Exposed **DSL** is the approved layer for new persistence code (functional, composable, immutable — DSL only, never DAO), alongside raw JDBC where it predates it. Both share one HikariCP `DataSource`. `SchemaUtils.create()` is never called — Flyway owns the schema.

---

## Components

| Class | Responsibility |
|---|---|
| `DatabaseFactory` | HikariCP pool + `isReady()` for readiness; runs `Flyway.migrate()` at `init` unless `FLYWAY_ENABLED=false` |
| `Jdbc*Repository` | `Board`, `Step`, `Card`, `Organization`, `Simulation`, `Snapshot` adapters |
| `SimulationStateSerializer` / `DailySnapshotSerializer` | Encode/decode the JSON blobs |
| `SimulationSerializer*Mappings` | `Organization` / `Scenario` / `DailySnapshot` ↔ JSON surrogate mappings |

Every repository method is `suspend` and returns `Either<DomainError, _>`, wrapping `catch {}` around the DB call so exceptions never leak to `usecases`.

---

## Migrations (Flyway)

Forward-only; naming `V<n>__desc.sql` in `sql_persistence/src/main/resources/db/migration/`.

| Migration | Content |
|---|---|
| `V1__initial_schema.sql` | `boards`, `steps`, `cards`, `organizations`, `simulations`, `simulation_states`, `daily_snapshots` |
| `V2__add_indexes_and_constraints.sql` | Foreign-key indexes |
| `V3__unique_column_name_per_board.sql` | `UNIQUE(steps.board_id, steps.name)` |

> **Native image note:** Flyway's `ClassPathScanner` cannot read the `resource:` protocol from a native binary. In the container, migrations are copied as files and read via `FLYWAY_LOCATIONS=filesystem:/app/db/migration`. In production, migrations run through the dedicated `kanban-vision-migrate` binary (k8s Job, ADR-0013), not the app pods (`FLYWAY_ENABLED=false`). See [Operations](Operations).

---

## Component diagram

```mermaid
flowchart LR
    Ports[usecases\nrepository ports] --> Repos[Jdbc*Repository]
    Repos --> DBF[DatabaseFactory\nHikariCP]
    Repos --> Ser[Serializers\nSimulationState / DailySnapshot]
    DBF --> PG[(PostgreSQL)]
    AppModule[di/AppModule.kt] -->|wires concrete repos| Repos
    Konsist[ConventionsTest] -.->|Jdbc* import allowed only here| AppModule
```

## RunDay persistence sequence

```mermaid
sequenceDiagram
    autonumber
    participant UC as RunDayUseCase
    participant SimR as JdbcSimulationRepository
    participant SnR as JdbcSnapshotRepository
    participant Ser as SimulationStateSerializer
    participant DB as PostgreSQL

    UC->>SimR: findById(simulationId)
    SimR->>DB: SELECT state_json …
    SimR->>Ser: decode(state_json)
    Ser-->>SimR: Simulation
    SimR-->>UC: Right(simulation)
    UC->>SimR: save(updatedSimulation)
    SimR->>Ser: encode(simulation)
    SimR->>DB: UPSERT simulation_states
    UC->>SnR: save(snapshot)
    SnR->>DB: INSERT daily_snapshots
    SnR-->>UC: Right(snapshot)
```

---

## Rules

- Boundary enforcement: concrete `Jdbc*`/`Exposed*` repos may be imported only in `AppModule` (Konsist `ConventionsTest`, ADR-0028) — see [Architecture Fitness Functions](Architecture-Fitness-Functions).
- Ordering (`findByStepId`, `findByBoardId`, …) is guaranteed in SQL (`ORDER BY position`).
- `log.error("Persistence error", e)` before mapping to `PersistenceError`.
- **Board hydration:** `JdbcBoardRepository.findById()` returns a board with no steps/cards. Use cases must hydrate (`board.copy(steps = …)`) before calling aggregate invariants.
- Integration tests use embedded PostgreSQL (zonky) — never mock the DB ([Development Guide](Development-Guide)).

## References

[Architecture](Architecture) · [Architecture Usecases](Architecture-Usecases) · [Operations](Operations) · ADR-0003 · ADR-0013 · ADR-0014
