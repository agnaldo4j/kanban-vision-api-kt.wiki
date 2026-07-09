# Architecture — SQL Persistence

`sql_persistence` implements the repository ports (from `usecases/repositories/`) against PostgreSQL, with HikariCP pooling and Flyway migrations.

## Responsibilities

- Implement every repository port; return **domain entities**, never DB DTOs.
- Persist/read `Simulation` and `DailySnapshot` state as **JSONB** blobs (`kotlinx.serialization` surrogates).
- Convert infrastructure failures to `DomainError.PersistenceError` after logging the original stack trace.
- Own migrations via Flyway (the schema's single source of truth).

> **Persistence stack (ADR-0014):** Exposed **DSL** is the approved layer for all persistence code (functional, composable, immutable — DSL only, never DAO). There is no raw JDBC in the codebase. All repositories share one HikariCP `DataSource`. `SchemaUtils.create()` is never called — Flyway owns the schema.

---

## Components

| Class | Responsibility |
|---|---|
| `DatabaseFactory` | HikariCP pool + Exposed `Database.connect`; `isReady()` for the readiness probe |
| `JdbcOrganizationRepository` · `JdbcSimulationRepository` · `JdbcSnapshotRepository` | The **three** repository adapters (Exposed DSL, despite the `Jdbc*` name) |
| `PersistenceSupport` (`dbQuery{}`) | Runs each Exposed `transaction{}` on `Dispatchers.IO` behind the DB circuit breaker |
| `SimulationStateSerializer` / `DailySnapshotSerializer` | Encode/decode the JSONB blobs |
| `SimulationSerializer*Mappings` | `Organization` / `Scenario` / `DailySnapshot` ↔ JSON surrogate mappings |

> The Board/Card/Step ports and their adapters were **removed** (GAP-BF) — they had zero runtime consumers. Only `Organization`, `Simulation`, and `Snapshot` repositories remain.

Every repository method is `suspend` and returns `Either<DomainError, _>`, wrapping `catch {}` around the DB call so exceptions never leak to `usecases`.

---

## Migrations (Flyway)

Forward-only; naming `V<n>__desc.sql` in `sql_persistence/src/main/resources/db/migration/`.

| Migration | Content |
|---|---|
| `V1__initial_schema.sql` | All tables (`organizations`, `simulations`, `simulation_states`, `daily_snapshots`, plus legacy `boards`, `steps`, `cards`), FK indexes, CHECK constraints, and `UNIQUE(steps.board_id, steps.name)` |
| `V2__jsonb_simulation_blobs.sql` | Alters `simulation_states.state_json` and `daily_snapshots.snapshot_json` from `TEXT` to **JSONB** (ADR-0013) |

> There is no `V3`: the unique-step-name-per-board constraint already ships in `V1`.

> **Native image note:** Flyway's `ClassPathScanner` cannot read the `resource:` protocol from a native binary. In the container, migrations are copied as files and read via `FLYWAY_LOCATIONS=filesystem:/app/db/migration`. In production, migrations run through the dedicated `kanban-vision-migrate` binary (k8s Job, ADR-0013), not the app pods (`FLYWAY_ENABLED=false`). See [Operations](Operations).

---

## Schema (ERD)

Runtime today only touches `organizations`, `simulations`, `simulation_states`, and `daily_snapshots`. The `boards`/`steps`/`cards` tables still exist from `V1` but have **no repository or use case** after GAP-BF (kept for history / a future Board-management feature).

```mermaid
erDiagram
    organizations ||--o{ simulations : owns
    simulations ||--|| simulation_states : "state (jsonb)"
    simulations ||--o{ daily_snapshots : "per-day (jsonb)"
    boards ||--o{ steps : "legacy (unused)"
    steps ||--o{ cards : "legacy (unused)"
    organizations {
        varchar id PK
        varchar name
    }
    simulations {
        varchar id PK
        varchar organization_id FK
    }
    simulation_states {
        varchar simulation_id PK "FK to simulations"
        jsonb state_json
    }
    daily_snapshots {
        varchar simulation_id PK "FK to simulations"
        int day PK
        jsonb snapshot_json
    }
    boards {
        varchar id PK
    }
    steps {
        varchar id PK
        varchar board_id FK
    }
    cards {
        varchar id PK
        varchar step_id FK
    }
```

---

## Component diagram

```mermaid
flowchart LR
    Ports["usecases<br/>repository ports<br/>(Organization/Simulation/Snapshot)"] --> Repos["Jdbc*Repository<br/>(Exposed DSL)"]
    Repos --> Support["PersistenceSupport<br/>dbQuery{} + circuit breaker"]
    Support --> DBF["DatabaseFactory<br/>HikariCP"]
    Repos --> Ser["Serializers<br/>SimulationState / DailySnapshot"]
    DBF --> PG[("PostgreSQL")]
    AppModule["di/AppModule.kt"] -->|wires concrete repos| Repos
    Konsist["ConventionsTest"] -.->|Jdbc*/Exposed* import allowed only here| AppModule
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
    SimR->>DB: SELECT state_json (Exposed DSL)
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
- All Exposed operations run inside `dbQuery{}` (`transaction{}` on `Dispatchers.IO` + circuit breaker); `ResultRow` fields are read before the transaction closes.
- `log.error("Persistence error", e)` before mapping to `PersistenceError`.
- Integration tests use embedded PostgreSQL (zonky) — never mock the DB ([Development Guide](Development-Guide)).

## References

[Architecture](Architecture) · [Architecture Usecases](Architecture-Usecases) · [Operations](Operations) · ADR-0003 · ADR-0013 · ADR-0014
