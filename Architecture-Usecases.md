# Architecture Usecases

## Responsabilidade

O módulo `usecases` orquestra as regras de aplicação e coordena repositórios/portas.

- Não contém lógica de infraestrutura.
- Usa `Either<DomainError, T>` para fluxos de sucesso/erro.
- Encapsula entrada por `Command`/`Query` + validação.

## Estrutura

- `board`: `CreateBoardUseCase`, `GetBoardUseCase`
- `step`: `CreateStepUseCase`, `GetStepUseCase`, `ListStepsByBoardUseCase`
- `card`: `CreateCardUseCase`, `GetCardUseCase`, `MoveCardUseCase`
- `scenario`: `CreateScenarioUseCase`, `GetScenarioUseCase`, `RunDayUseCase`, analytics
- `repositories`: contratos (`BoardRepository`, `StepRepository`, ...)
- `ports`: `SimulationEnginePort`

## Diagrama de Componentes

```mermaid
flowchart LR
    Commands[Commands / Queries] --> UCs[Use Cases]
    UCs --> Repos[Repository Interfaces]
    UCs --> Port[SimulationEnginePort]
    Repos -->|implemented by| Infra[sql_persistence]
    Port -->|default impl| DomainEngine[domain SimulationEngine]
```

## Diagrama de Sequência (Create Card)

```mermaid
sequenceDiagram
    autonumber
    participant Caller as HTTP/API
    participant UC as CreateCardUseCase
    participant BR as BoardRepository
    participant SR as StepRepository
    participant CR as CardRepository

    Caller->>UC: execute(CreateCardCommand)
    UC->>UC: validate command
    UC->>SR: findById(stepId)
    UC->>BR: findById(boardId)
    UC->>CR: findByStepId(stepId)
    UC->>CR: save(new card with position)
    UC-->>Caller: Either<DomainError, cardId>
```

## Diagrama de Sequência (Run Day)

```mermaid
sequenceDiagram
    autonumber
    participant Caller as HTTP/API
    participant UC as RunDayUseCase
    participant ScR as ScenarioRepository
    participant SnR as SnapshotRepository
    participant Port as SimulationEnginePort

    Caller->>UC: execute(RunDayCommand)
    UC->>ScR: findById(scenarioId)
    UC->>ScR: findState(scenarioId)
    UC->>Port: runDay(state, decisions)
    Port-->>UC: SimulationResult
    UC->>ScR: saveState(result.nextState)
    UC->>SnR: save(result.snapshot)
    UC-->>Caller: Either<DomainError, DailySnapshot>
```

## Regras de Design

- Use case deve validar entrada antes de tocar repositório.
- Erros de domínio não são convertidos no use case; apenas propagados.
- Dependências sempre apontam para dentro (`domain`), nunca para `http_api`.
