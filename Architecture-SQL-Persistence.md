# Architecture SQL Persistence

## Responsabilidade

O módulo `sql_persistence` implementa os contratos de repositório usando JDBC + PostgreSQL.

- Mapeia linhas SQL para objetos de domínio.
- Persiste/recupera `SimulationState` e `DailySnapshot` com serialização JSON.
- Converte erros de infraestrutura para `DomainError.PersistenceError`.

## Principais Componentes

- `DatabaseFactory`
- `JdbcBoardRepository`
- `JdbcStepRepository`
- `JdbcCardRepository`
- `JdbcOrganizationRepository`
- `JdbcScenarioRepository`
- `JdbcSnapshotRepository`
- serializers: `SimulationStateSerializer`, `DailySnapshotSerializer`

## Diagrama de Componentes

```mermaid
flowchart LR
    UCs[usecases] --> RepoContracts[Repository interfaces]
    RepoContracts --> JdbcRepos[Jdbc*Repository]
    JdbcRepos --> DBF[DatabaseFactory]
    JdbcRepos --> Ser[Serializers]
    DBF --> PG[(PostgreSQL)]
```

## Diagrama de Sequência (save/find Scenario State)

```mermaid
sequenceDiagram
    autonumber
    participant UC as Scenario UseCase
    participant Repo as JdbcScenarioRepository
    participant Ser as SimulationStateSerializer
    participant DB as PostgreSQL

    UC->>Repo: saveState(state)
    Repo->>Ser: encode(state)
    Ser-->>Repo: json
    Repo->>DB: UPSERT scenario_states

    UC->>Repo: findState(scenarioId)
    Repo->>DB: SELECT state_json
    DB-->>Repo: json
    Repo->>Ser: decode(json)
    Ser-->>Repo: SimulationState
    Repo-->>UC: Either<DomainError, SimulationState>
```

## Regras de Persistência

- Repositórios retornam entidades de domínio, não DTOs de banco.
- Migrations Flyway são a fonte da evolução de schema.
- Garantias de ordenação (ex.: `findByStepId`, `findByBoardId`) são feitas em SQL.
