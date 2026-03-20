# Architecture Domain

## Responsabilidade

O módulo `domain` concentra regras de negócio puras e invariantes do simulador Kanban.

Este documento é a base oficial para evolução do modelo e da linguagem ubíqua do projeto.

## Modelo de Domínio (Completo)

```mermaid
classDiagram
direction LR

class Domain {
  <<interface>>
  +id: String
  +audit: Audit
}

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
  +id: String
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
  +id: String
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

Organization ..|> Domain
Tribe ..|> Domain
Squad ..|> Domain
Worker ..|> Domain
Ability ..|> Domain
Board ..|> Domain
Step ..|> Domain
Card ..|> Domain
Simulation ..|> Domain
Scenario ..|> Domain
ScenarioRules ..|> Domain
PolicySet ..|> Domain
Decision ..|> Domain
DailySnapshot ..|> Domain
FlowMetrics ..|> Domain
Movement ..|> Domain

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

## Regras de Negócio

### 1) Estrutura organizacional

1. `Organization` é a raiz do contexto organizacional e pode possuir várias `Simulation`.
2. `Organization` contém `tribes`.
3. Cada `Tribe` contém `squads`.
4. Cada `Squad` contém `workers`.

### 2) Modelo de simulação

1. `Simulation` é a entidade que representa a execução de uma simulação no tempo.
2. `Simulation` deve possuir `SimulationStatus` obrigatório.
3. `Simulation` deve possuir `currentDay` obrigatório.
4. `Simulation` referencia exatamente um `Scenario`.
5. `Scenario` representa o contexto de regras e configuração da simulação.
6. `Scenario` contém `ScenarioRules`.
7. `Scenario` contém exatamente um `Board`.
8. `Scenario` contém `decisions` (decisões de simulação).
9. `Scenario` mantém `history` com snapshots diários executados.

### 3) Regras do board e fluxo

1. `Board` é composto por `Step`.
2. Cada `Step` possui `requiredAbility` definida no momento de criação.
3. Cada `Card` pertence a um `Step` (`stepId`).
4. Cada `Step` contém os `workers` atualmente alocados para executar naquele passo.

### 4) Alocação de workers em step

1. Um `Worker` só pode ser alocado em `Step` cuja `requiredAbility` esteja presente nas `abilities` do worker.
2. Um `Step` não pode aceitar alocação de worker com ability incompatível.
3. Um `Worker` só pode trabalhar em um `Step` por vez durante a rodada (dia) de simulação.
4. O sistema deve impedir estado inválido na origem, não apenas detectar depois.

### 5) Habilidades e senioridade

1. `AbilityName` oficiais: `PRODUCT_MANAGER`, `DEVELOPER`, `TESTER`, `DEPLOYER`.
2. `Seniority` oficiais: `JR`, `PL`, `SR`.
3. Worker com ability `TESTER` deve também possuir ability `DEPLOYER` por regra de domínio.
4. Evoluções futuras de treinamento/contratação devem respeitar invariantes já existentes.

### 6) Regras de execução de card

1. `Card` deve ser criado com esforço por habilidade (`analysis`, `development`, `test`, `deploy`).
2. `Card` possui esforço remanescente para cada habilidade.
3. Um card só pode avançar de step quando o esforço remanescente exigido para o step atual for concluído.
4. `DEPLOYER` exige ability para executar, mas capacidade operacional é tratada como execução máxima no passo de deploy, conforme regra já acordada.
5. Workers recebem capacidade diária variável por rodada; isso pode impedir conclusão total do card no mesmo dia.

### 7) Rastreabilidade temporal e histórico

1. Cada execução diária gera `DailySnapshot` com métricas e movimentos.
2. `DailySnapshot` deve referenciar `simulationId`, `scenarioId` e `day`.
3. `Scenario.history` representa histórico passo a passo dos dias simulados.
4. Histórico é parte do domínio (não apenas concern técnico de persistência).

### 8) Identidade e auditabilidade

1. Todo objeto de domínio deve implementar `Domain`.
2. Todo objeto de domínio deve ter `id: String` (UUID).
3. Todo objeto de domínio deve ter `audit: Audit`.
4. `Audit` deve permitir rastrear criação, atualização e exclusão lógica quando aplicável.

### 9) Princípios de modelagem adotados

1. O domínio deve refletir linguagem de negócio, não modelo relacional.
2. Referências entre agregados devem priorizar objeto de domínio no core model.
3. Persistência é detalhe de infraestrutura e não deve ditar o desenho das entidades de domínio.
4. O modelo acima é a baseline obrigatória para próximas iterações.

## Observação de Evolução

A evolução para múltiplos boards por simulação (por exemplo, upstream/downstream) é permitida no futuro, desde que mantenha coerência com este documento e sem quebrar a linguagem ubíqua definida.
