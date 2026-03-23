# Architecture SQL Persistence

## Responsabilidade

O módulo `sql_persistence` implementa os contratos de repositório usando JDBC + PostgreSQL.

- Mapeia linhas SQL para objetos de domínio (sem ORM).
- Persiste/recupera `Simulation` e `DailySnapshot` com serialização JSON (blobs).
- Converte erros de infraestrutura para `DomainError.PersistenceError` + loga stack trace original.
- Boundary enforcement: importação direta de `Jdbc*Repository` fora do `AppModule` é bloqueada por Detekt (`ForbiddenImport` — GAP-S).

---

## Componentes

| Classe | Responsabilidade |
|---|---|
| `DatabaseFactory` | HikariCP pool + `isReady()` para health check |
| `JdbcBoardRepository` | CRUD de `Board` |
| `JdbcStepRepository` | CRUD de `Step` (renomeado de Column — PR #87) |
| `JdbcCardRepository` | CRUD de `Card` |
| `JdbcOrganizationRepository` | CRUD de `Organization` |
| `JdbcSimulationRepository` | Save/find de `Simulation` com state blob |
| `JdbcSnapshotRepository` | Save/find de `DailySnapshot` por simulação e dia |
| `SimulationStateSerializer` | Encode/decode do state blob JSON (`simulation_states`) |
| `SimulationSerializerOrganizationMappings` | Mapeamentos de `Organization` para JSON |
| `SimulationSerializerScenarioMappings` | Mapeamentos de `Scenario` para JSON |
| `SimulationSerializerSnapshotMappings` | Mapeamentos de `DailySnapshot` para JSON |
| `DailySnapshotSerializer` | Encode/decode de `DailySnapshot` blob |

---

## Schema Flyway

| Migration | Conteúdo |
|---|---|
| `V1__initial_schema.sql` | `boards`, `steps`, `cards`, `organizations`, `simulations`, `simulation_states`, `daily_snapshots` |
| `V2__add_indexes_and_constraints.sql` | Índices em chaves estrangeiras |
| `V3__unique_column_name_per_board.sql` | `UNIQUE(steps.board_id, steps.name)` |

> **GAP-M (pendente):** `simulation_states` e `daily_snapshots` usam blob JSON. Migration para extrair campos críticos para colunas nativas (PRs #87–#91 alteraram o schema serializado — `Column → Step`).

---

## Diagrama de Componentes

```mermaid
flowchart LR
    UCs[usecases\nRepositório interfaces] --> JdbcRepos[Jdbc*Repository]
    JdbcRepos --> DBF[DatabaseFactory\nHikariCP]
    JdbcRepos --> Ser[Serializers\nSimulationStateSerializer\nDailySnapshotSerializer]
    DBF --> PG[(PostgreSQL)]

    AppModule[di/AppModule.kt] -->|wires| JdbcRepos
    Detekt[ForbiddenImport\nDetekt rule] -.->|blocks direct import| JdbcRepos
```

---

## Diagrama de Sequência — RunDay Persistence

```mermaid
sequenceDiagram
    autonumber
    participant UC as RunDayUseCase
    participant SimR as JdbcSimulationRepository
    participant SnR as JdbcSnapshotRepository
    participant Ser as SimulationStateSerializer
    participant DB as PostgreSQL

    UC->>SimR: findById(simulationId)
    SimR->>DB: SELECT * FROM simulations WHERE id = ?
    DB-->>SimR: row
    SimR->>Ser: decode(state_json)
    Ser-->>SimR: Simulation
    SimR-->>UC: Right(simulation)

    UC->>SimR: save(updatedSimulation)
    SimR->>Ser: encode(simulation)
    Ser-->>SimR: json
    SimR->>DB: UPSERT simulation_states SET state_json = ?

    UC->>SnR: save(snapshot)
    SnR->>DB: INSERT INTO daily_snapshots (simulation_id, day, snapshot_json)
    DB-->>SnR: ok
    SnR-->>UC: Right(snapshot)
```

---

## Regras de Persistência

- Repositórios retornam entidades de domínio, nunca DTOs de banco.
- Migrations Flyway são a única fonte de verdade do schema — nunca alterar schema manualmente.
- Ordering de `findByStepId`, `findByBoardId` etc. é garantido em SQL (`ORDER BY position`).
- `log.error("Persistence error", e)` antes de mapear para `PersistenceError` (GAP-Q — PR #71).
- Board hydration: `JdbcBoardRepository.findById()` retorna board sem steps/cards. Use cases devem hidratar antes de chamar invariantes do Aggregate Root.