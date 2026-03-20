# Architecture Domain

## Responsabilidade

O módulo `domain` concentra regras de negócio puras e invariantes do simulador Kanban.

- Entidades principais: `Organization`, `Tribe`, `Squad`, `Worker`, `Board`, `Step`, `Card`, `Scenario`.
- Objetos de valor e suporte: `Audit`, `PolicySet`, `SimulationDay`, `FlowMetrics`.
- Motor de simulação: `SimulationEngine`.

## Diagrama de Classe (Domínio)

```mermaid
classDiagram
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
      +abilities: Set~AbilityName~
      +seniority: Seniority
      +audit: Audit
    }
    class Board {
      +id: String
      +name: String
      +steps: List~Step~
      +cards: List~Card~
      +audit: Audit
    }
    class Step {
      +id: String
      +boardId: String
      +name: String
      +position: Int
      +requiredAbility: AbilityName
      +audit: Audit
    }
    class Card {
      +id: String
      +stepId: String
      +title: String
      +state: CardState
      +position: Int
      +analysisEffort: Int
      +developmentEffort: Int
      +testEffort: Int
      +deployEffort: Int
      +audit: Audit
    }
    class Scenario {
      +id: String
      +organizationId: String
      +config: ScenarioConfig
      +audit: Audit
    }
    class SimulationState {
      +scenarioId: String
      +currentDay: SimulationDay
      +items: List~Card~
      +policySet: PolicySet
      +context: SimulationContext?
      +audit: Audit
    }

    Organization "1" --> "*" Tribe
    Tribe "1" --> "*" Squad
    Squad "1" --> "*" Worker
    Board "1" --> "*" Step
    Board "1" --> "*" Card
    Card "*" --> "1" Step
    Scenario "1" --> "1" SimulationState
```

## Diagrama de Sequência (Execução do Dia)

```mermaid
sequenceDiagram
    autonumber
    participant Engine as SimulationEngine
    participant State as SimulationState
    participant Ctx as SimulationContext
    participant Worker as Worker
    participant Card as Card

    Engine->>State: runDay(state, decisions)
    Engine->>State: apply player decisions
    Engine->>Ctx: resolve assignments worker->step
    loop for each assignment
      Engine->>Worker: canExecute(step.requiredAbility)
      Worker-->>Engine: true/false
      alt can execute
        Engine->>Card: consumeEffort(ability, points)
        Card-->>Engine: updated card
      end
    end
    Engine->>State: compute FlowMetrics + Movement list
    Engine-->>State: next day state
```

## Invariantes-Chave

- `Worker` não executa em `Step` de ability diferente.
- `Worker` não pode estar atribuído simultaneamente a mais de um `Step`.
- `Card` só avança quando esforço remanescente da etapa atual chega a zero.
- IDs são `String` (UUID) e entidades carregam `Audit`.
