# Architecture Usecases

## Responsabilidade

O módulo `usecases` orquestra as regras de aplicação e coordena repositórios/portas.

- Não contém lógica de infraestrutura.
- Usa `Either<DomainError, T>` para fluxos de sucesso/erro.
- Encapsula entrada via `Command` (mutação) ou `Query` (leitura) + validação.
- Interfaces de repositório (portas) vivem aqui — nunca em `domain`.

---

## Estrutura

```
usecases/
├── cqs/
│   ├── Command.kt          # marker interface para commands
│   └── Query.kt            # marker interface para queries
├── ports/
│   ├── SimulationEnginePort.kt     # interface para o motor de simulação
│   └── DefaultSimulationEngine.kt  # adapter → domain SimulationEngine
├── repositories/           # portas de repositório (interfaces)
│   ├── BoardRepository.kt
│   ├── StepRepository.kt
│   ├── CardRepository.kt
│   ├── OrganizationRepository.kt
│   ├── SimulationRepository.kt
│   └── SnapshotRepository.kt
├── simulation/
│   ├── CreateSimulationUseCase.kt
│   ├── GetSimulationUseCase.kt
│   ├── RunDayUseCase.kt
│   ├── GetDailySnapshotUseCase.kt
│   ├── commands/
│   │   ├── CreateSimulationCommand.kt
│   │   └── RunDayCommand.kt
│   └── queries/
│       ├── GetSimulationQuery.kt
│       └── GetDailySnapshotQuery.kt
└── Timed.kt                # utilitário para timing de execução
```

---

## Diagrama de Componentes

```mermaid
flowchart LR
    HTTP[http_api\nRoute Handlers] -->|Command/Query| UCs[Use Cases\nsimulation/]
    UCs --> Repos[Repository Interfaces\nrepositories/]
    UCs --> Port[SimulationEnginePort\nports/]

    Repos -->|implemented by| Infra[sql_persistence\nJdbc*Repository]
    Port -->|DefaultSimulationEngine| DomainEngine[domain\nSimulationEngine object]

    subgraph usecases module
      UCs
      Repos
      Port
    end
```

---

## Diagrama de Sequência — CreateSimulation

```mermaid
sequenceDiagram
    autonumber
    participant HTTP as http_api
    participant UC as CreateSimulationUseCase
    participant OrgR as OrganizationRepository
    participant SimR as SimulationRepository

    HTTP->>UC: execute(CreateSimulationCommand)
    UC->>UC: validate command (wipLimit > 0, teamSize > 0)
    UC->>OrgR: findById(organizationId)
    alt org not found
        OrgR-->>UC: Left(NotFound)
        UC-->>HTTP: Left(DomainError.NotFound)
    else org found
        OrgR-->>UC: Right(organization)
        UC->>UC: build Simulation + Scenario + Board
        UC->>SimR: save(simulation)
        SimR-->>UC: Right(simulationId)
        UC-->>HTTP: Right(simulationId)
    end
```

---

## Diagrama de Sequência — RunDay

```mermaid
sequenceDiagram
    autonumber
    participant HTTP as http_api
    participant UC as RunDayUseCase
    participant SimR as SimulationRepository
    participant SnR as SnapshotRepository
    participant Port as SimulationEnginePort

    HTTP->>UC: execute(RunDayCommand{simulationId, decisions})
    UC->>SimR: findById(simulationId)
    alt not found
        SimR-->>UC: Left(NotFound)
        UC-->>HTTP: Left(DomainError.NotFound)
    else found
        SimR-->>UC: Right(simulation)
        UC->>SnR: findByDay(simulationId, currentDay)
        alt day already executed
            SnR-->>UC: Right(existingSnapshot)
            UC-->>HTTP: Left(DomainError.DayAlreadyExecuted)
        else day not executed
            UC->>Port: runDay(simulation, decisions, seed)
            Port-->>UC: SimulationResult(updatedSimulation, snapshot)
            UC->>SimR: save(updatedSimulation)
            UC->>SnR: save(snapshot)
            UC-->>HTTP: Right(snapshot)
        end
    end
```

---

## Diagrama de Sequência — GetDailySnapshot

```mermaid
sequenceDiagram
    autonumber
    participant HTTP as http_api
    participant UC as GetDailySnapshotUseCase
    participant SnR as SnapshotRepository

    HTTP->>UC: execute(GetDailySnapshotQuery{simulationId, day})
    UC->>SnR: findByDay(simulationId, day)
    alt found
        SnR-->>UC: Right(snapshot)
        UC-->>HTTP: Right(snapshot)
    else not found
        SnR-->>UC: Left(NotFound)
        UC-->>HTTP: Left(DomainError.NotFound)
    end
```

---

## Regras de Design

- Use case valida entrada antes de tocar repositório.
- Erros de domínio não são convertidos no use case — apenas propagados via `Either`.
- Dependências sempre apontam para dentro (`domain`), nunca para `http_api`.
- `SimulationEnginePort` permite mock em testes unitários de use case e span manual OTel.
- Repositórios em `repositories/` são portas (interfaces) — implementações ficam em `sql_persistence`.