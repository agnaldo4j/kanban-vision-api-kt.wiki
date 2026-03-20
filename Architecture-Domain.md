# Architecture Domain

## Responsabilidade

O módulo `domain` concentra regras de negócio puras e invariantes do simulador Kanban.

Este documento é a base de evolução do domínio e define a linguagem ubíqua oficial:

- `Organization` possui várias `Simulation`.
- `Simulation` é a "capa" da execução (nome, status, dia corrente) e orquestra a simulação.
- `Scenario` define o contexto de negócio da simulação (regras, board, decisões e histórico diário).
- `Scenario` contém `ScenarioRules`.
- `Scenario` contém um `Board`.
- `Step` contém os `Worker` que estão trabalhando naquele step.

## Modelo de Domínio (Completo)

```mermaid
classDiagram
direction LR

class Audit {
  +createdAt: Instant
  +updatedAt: Instant?
  +deletedAt: Instant?
}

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
  +abilities: Set~Ability~
  +audit: Audit
  +generateDailyCapacities(seed): Map~AbilityName,Int~
  +hasAbility(ability): Boolean
}

class Ability {
  +id: String
  +name: AbilityName
  +seniority: Seniority
  +audit: Audit
}

class Board {
  +id: String
  +name: String
  +steps: List~Step~
  +audit: Audit
}

class Step {
  +id: String
  +boardId: String
  +name: String
  +position: Int
  +requiredAbility: AbilityName
  +workers: List~Worker~
  +audit: Audit
}

class Card {
  +id: String
  +stepId: String
  +title: String
  +description: String
  +position: Int
  +serviceClass: ServiceClass
  +state: CardState
  +analysisEffort: Int
  +developmentEffort: Int
  +testEffort: Int
  +deployEffort: Int
  +remainingAnalysisEffort: Int
  +remainingDevelopmentEffort: Int
  +remainingTestEffort: Int
  +remainingDeployEffort: Int
  +agingDays: Int
  +audit: Audit
}

class Simulation {
  +id: String
  +name: String
  +currentDay: SimulationDay
  +status: SimulationStatus
  +organization: Organization
  +scenario: Scenario
  +audit: Audit
  +runDay(decisions, seed): DailySnapshot
}

class Scenario {
  +id: String
  +name: String
  +rules: ScenarioRules
  +board: Board
  +decisions: List~Decision~
  +history: List~DailySnapshot~
  +audit: Audit
}

class ScenarioRules {
  +id: String
  +policySet: PolicySet
  +wipLimit: Int
  +teamSize: Int
  +seedValue: Long
  +audit: Audit
}

class PolicySet {
  +wipLimit: Int
  +audit: Audit
}

class SimulationDay {
  +value: Int
}

class Decision {
  +id: String
  +type: DecisionType
  +payload: Map~String,String~
  +audit: Audit
}

class DailySnapshot {
  +id: String
  +simulationId: String
  +scenarioId: String
  +day: SimulationDay
  +metrics: FlowMetrics
  +movements: List~Movement~
  +audit: Audit
}

class FlowMetrics {
  +throughput: Int
  +wipCount: Int
  +blockedCount: Int
  +avgAgingDays: Double
  +audit: Audit
}

class Movement {
  +id: String
  +type: MovementType
  +cardId: String
  +day: SimulationDay
  +reason: String
  +audit: Audit
}

class AbilityName {
  <<enumeration>>
  PRODUCT_MANAGER
  DEVELOPER
  TESTER
  DEPLOYER
}

class Seniority {
  <<enumeration>>
  JR
  PL
  SR
}

class CardState {
  <<enumeration>>
  TODO
  IN_PROGRESS
  BLOCKED
  DONE
}

class ServiceClass {
  <<enumeration>>
  STANDARD
  FIXED_DATE
  EXPEDITE
}

class DecisionType {
  <<enumeration>>
  MOVE_ITEM
  BLOCK_ITEM
  UNBLOCK_ITEM
  ADD_ITEM
}

class MovementType {
  <<enumeration>>
  MOVED
  BLOCKED
  UNBLOCKED
  COMPLETED
}

class SimulationStatus {
  <<enumeration>>
  DRAFT
  RUNNING
  PAUSED
  FINISHED
}

Organization "1" --> "many" Tribe
Tribe "1" --> "many" Squad
Squad "1" --> "many" Worker
Worker "1" --> "many" Ability

Organization "1" --> "many" Simulation
Simulation "1" --> "1" Scenario
Scenario "1" --> "1" ScenarioRules
Scenario "1" --> "1" Board
Scenario "1" --> "many" Decision
Board "1" --> "many" Step
Step "1" --> "many" Card
Step "1" --> "many" Worker

Simulation "1" --> "many" DailySnapshot
Scenario "1" --> "many" DailySnapshot
DailySnapshot "1" --> "many" Movement
DailySnapshot "1" --> "1" FlowMetrics

ScenarioRules "1" --> "1" PolicySet
Simulation --> SimulationDay
Simulation --> SimulationStatus
DailySnapshot --> SimulationDay
Decision --> DecisionType
Movement --> MovementType
Card --> CardState
Card --> ServiceClass
Ability --> AbilityName
Ability --> Seniority
```

## Regras de Negócio (Amarradas)

1. Um `Worker` só pode trabalhar em um `Step` por vez.
2. Um `Worker` só pode ser alocado em um `Step` se possuir a `requiredAbility` do step.
3. Um `Step` não deve aceitar alocação de worker com ability incompatível.
4. `Step.requiredAbility` é definida na criação do step e guia a execução dos cards naquele ponto do fluxo.
5. `Simulation` obrigatoriamente possui `SimulationStatus`.
6. `Scenario` é parte da simulação e contém:
   - `ScenarioRules` (regras parametrizáveis)
   - `Board` (fluxo de trabalho)
   - `decisions` (decisões aplicáveis)
   - `history` (snapshots diários)
7. `Card` só avança quando o esforço remanescente da etapa atual é concluído conforme as regras de execução.
8. Todos os objetos de domínio carregam `id: String` (UUID) e `audit`.

## Observação de Evolução

A estrutura acima é a referência para as próximas iterações.

Evoluções futuras (como múltiplos boards por simulação: upstream/downstream) devem estender este modelo sem quebrar a linguagem ubíqua definida neste documento.
