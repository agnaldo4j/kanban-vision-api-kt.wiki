# Architecture

## Overview

Kanban Vision API follows **Hexagonal (Ports & Adapters) / Clean Architecture** with a strict dependency rule:

```
http_api → usecases → domain
sql_persistence → domain
sql_persistence → usecases
http_api → sql_persistence   (wiring only, via Koin DI)
```

Domain stays pure — zero framework imports in `domain/`.

---

## C4 Model

### Level 1 — System Context

```
┌──────────────────────────────────────────────────────┐
│                   Kanban Vision API                  │
│                                                      │
│  ┌────────────┐   REST/JWT   ┌────────────────────┐  │
│  │  External  │ ──────────▶ │  Kanban Vision API  │  │
│  │   Client   │             │  (Ktor / Kotlin)    │  │
│  └────────────┘             └────────┬───────────┘  │
│                                      │               │
│                                      ▼               │
│                             ┌────────────────┐       │
│                             │  PostgreSQL DB │       │
│                             └────────────────┘       │
└──────────────────────────────────────────────────────┘
```

### Level 2 — Containers

```
┌──────────────────────────────────────────────────────────────────┐
│                        Kanban Vision API                         │
│                                                                  │
│  ┌─────────────┐   ┌──────────────┐   ┌──────────────────────┐  │
│  │  http_api   │──▶│   usecases   │──▶│       domain         │  │
│  │  (Ktor)     │   │  (App Layer) │   │  (Pure Kotlin)       │  │
│  └──────┬──────┘   └──────────────┘   └──────────────────────┘  │
│         │                                         ▲              │
│         │          ┌──────────────────────────────┘              │
│         └─────────▶│       sql_persistence                       │
│                    │  (JDBC + HikariCP + Flyway)                 │
│                    └──────────────────┬─────────────────────────┘│
│                                       │                          │
└───────────────────────────────────────┼──────────────────────────┘
                                        ▼
                              ┌──────────────────┐
                              │   PostgreSQL      │
                              └──────────────────┘
```

### Level 3 — Components (http_api)

```
Main.kt
├── Plugins
│   ├── ObservabilityPlugin   (MDC, structured logs)
│   ├── AuthPlugin            (JWT Bearer)
│   ├── MetricsPlugin         (Micrometer / Prometheus)
│   ├── RateLimitPlugin       (100 req/min per IP)
│   ├── SerializationPlugin   (kotlinx.serialization)
│   └── StatusPagesPlugin     (DomainError → HTTP status)
├── Routes
│   ├── BoardRoutes
│   ├── ColumnRoutes
│   ├── CardRoutes
│   ├── ScenarioRoutes
│   └── AuthRoutes            (only when JWT_DEV_MODE=true)
└── AppModule (Koin)          (binds Jdbc*Repository to ports)
```

---

## Modules

| Module | Responsibility | Dependencies |
|---|---|---|
| `domain` | Entities, value objects, aggregate roots | None (pure Kotlin) |
| `usecases` | Application logic, CQS commands/queries, port interfaces | `domain` |
| `sql_persistence` | JDBC adapters, Flyway, HikariCP | `domain`, `usecases` |
| `http_api` | Ktor server, routes, plugins, Koin wiring | All modules |

---

## Board Aggregate

`Board` is the Aggregate Root for Board Management.

**Invariants enforced at domain level:**
- Column names are unique per board (`board.addColumn(name)` raises `DuplicateColumnName`)
- A card's column must belong to the board (`board.addCard(column, title, description)` raises `ColumnNotFound`)

**Hydration pattern** (critical — JDBC returns empty collections):

```kotlin
// in use case — ALWAYS hydrate before calling aggregate methods
val board = boardRepository.findById(boardId)        // columns = emptyList()
val columns = columnRepository.findByBoardId(boardId)
val hydratedBoard = board.copy(columns = columns)    // hydrated
hydratedBoard.addColumn(name)                        // safe to call
```

---

## CQS — Command Query Separation

Every use case accepts exactly one `Command` (mutates state) or `Query` (reads state):

```kotlin
// Command — mutates
data class CreateBoardCommand(val name: String, val tenantId: TenantId)
class CreateBoardUseCase(private val boardRepository: BoardRepository) {
    suspend fun execute(command: CreateBoardCommand): Either<DomainError, BoardId>
}

// Query — reads
data class GetBoardQuery(val boardId: BoardId)
class GetBoardUseCase(private val boardRepository: BoardRepository) {
    suspend fun execute(query: GetBoardQuery): Either<DomainError, Board>
}
```

---

## Error Handling — Either

Domain errors are modeled as `Either<DomainError, T>` via Arrow-kt. Routes fold the result:

```kotlin
useCase.execute(command).fold(
    ifLeft  = { call.respondWithDomainError(it) },
    ifRight = { call.respond(HttpStatusCode.Created, it) }
)
```

`DomainError` is a sealed hierarchy — each error maps to a specific HTTP status in `StatusPagesPlugin`.

---

## Package Structure

```
com.kanbanvision
├── domain/
│   ├── board/          Board, Column, Card, BoardId, ColumnId, CardId
│   ├── simulation/     Scenario, SimulationEngine, DailySnapshot
│   └── shared/         TenantId, DomainError (sealed)
├── usecases/
│   ├── board/          CreateBoardUseCase, GetBoardUseCase, ...
│   ├── simulation/     CreateScenarioUseCase, RunDayUseCase, ...
│   └── repositories/   BoardRepository, ScenarioRepository, ... (ports)
├── sql_persistence/
│   ├── repositories/   JdbcBoardRepository, JdbcScenarioRepository, ...
│   ├── serializers/    kotlinx.serialization surrogates for JSON columns
│   └── db/migration/   V1__initial_schema.sql … V3__unique_column_name_per_board.sql
└── http_api/
    ├── plugins/        Auth, Metrics, RateLimit, Serialization, StatusPages, ...
    ├── routes/         BoardRoutes, ColumnRoutes, CardRoutes, ScenarioRoutes, ...
    └── Main.kt
```

---

## Database Schema

Managed by Flyway — migrations in `sql_persistence/src/main/resources/db/migration/`.

| Migration | Purpose |
|---|---|
| `V1__initial_schema.sql` | Core tables: `boards`, `columns`, `cards`, `tenants`, `scenarios`, `scenario_states`, `daily_snapshots` |
| `V2__add_indexes_and_constraints.sql` | Performance indexes + FK constraints |
| `V3__unique_column_name_per_board.sql` | `UNIQUE(board_id, name)` on `columns` — enforces Board aggregate invariant at DB level |

**Next available migration:** `V4`
