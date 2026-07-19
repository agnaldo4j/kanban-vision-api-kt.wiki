# Architecture

Hexagonal / Clean Architecture. This page is the cross-cutting index; each module has its own deep-dive.

## Modules

Seven Gradle modules (`settings.gradle.kts`). Since ADR-0038 the domain is split by bounded context into three pure-Kotlin modules with the graph `domain-simulation → domain-kanban → domain-common`:

- [Domain](Architecture-Domain) — three modules, zero frameworks:
  - **`domain-common`** — base kernel: `Domain`/`Audit`, `DomainError`/`CommonError`
  - **`domain-kanban`** — Kanban Management BC: `Board`/`Card`/`Step`/`Worker`/`Ability`, `Organization`/`Tribe`/`Squad`/`PolicySet`, `KanbanError`
  - **`domain-simulation`** — Simulation BC: `Simulation`/`Scenario`/`SimulationEngine`/`DailySnapshot`, `DomainEvent`, `SimulationError`
- [Usecases](Architecture-Usecases) — CQS application layer, ports (repository interfaces)
- [SQL Persistence](Architecture-SQL-Persistence) — Exposed DSL + HikariCP, Flyway, JSONB
- [HTTP API](Architecture-HTTP-API) — Ktor (Netty), plugins, DTOs, OpenAPI
- [Architecture Fitness Functions](Architecture-Fitness-Functions) — test-only `architecture/` module (Konsist + JUnit)

---

## The Dependency Rule

```
http_api → usecases → domain-simulation → domain-kanban → domain-common
sql_persistence → (domain-simulation · domain-kanban · domain-common) + usecases
http_api → sql_persistence   (wiring only, via Koin AppModule)
```

Never: `domain-* → usecases`, `domain-* → http_api`, `usecases → http_api`, or an inverted domain edge (`domain-common → domain-kanban`, `domain-kanban → domain-simulation`).

> **Enforced by fitness functions** (ADR-0026): the Dependency Rule, domain purity, port placement, the bounded-context boundary, whole-graph package acyclicity, and the **`project`-dependency graph** `simulation → kanban → common` (`ProjectDependencyGraphTest`, ADR-0038) are Konsist + JUnit tests in the `architecture/` module — they run in `testAll` and fail CI. See [Architecture Fitness Functions](Architecture-Fitness-Functions).

Package roots: `com.kanbanvision.domain`, `.usecases`, `.persistence`, `.httpapi`.

### Module dependency map

```mermaid
flowchart LR
    http["http_api<br/>Ktor · Netty"] --> uc["usecases<br/>CQS · ports"]
    uc --> ds["domain-simulation<br/>Simulation BC"]
    ds --> dk["domain-kanban<br/>Kanban Mgmt BC"]
    dk --> dc["domain-common<br/>base kernel"]
    ds --> dc
    per["sql_persistence<br/>Exposed · HikariCP"] --> ds
    per --> uc
    http -.->|"Koin wiring only"| per
    arch["architecture<br/>test-only · Konsist + JUnit"] -.->|"enforces the arrows"| http
    classDef d fill:#dcfce7,stroke:#16a34a
    classDef t fill:#fef9c3,stroke:#ca8a04
    class ds,dk,dc d
    class arch t
```

---

## C4 — system context

The big picture: who uses the system and what it talks to.

```mermaid
flowchart TB
    dev([Developer / API client]):::actor
    sys["Kanban Vision API<br/>Kanban flow simulator (REST)"]:::sys
    pg[("PostgreSQL")]:::ext
    obs["Prometheus · Grafana · Tempo<br/>(observability)"]:::ext
    dev -->|"REST + JWT Bearer"| sys
    sys -->|"reads / writes"| pg
    sys -->|"metrics · traces"| obs
    classDef actor fill:#dbeafe,stroke:#2563eb
    classDef sys fill:#dcfce7,stroke:#16a34a
    classDef ext fill:#f3f4f6,stroke:#6b7280
```

---

## C4 — container view

```mermaid
flowchart LR
    Player([Client / Player]) -->|HTTP REST + JWT| API

    subgraph kanban-vision-api-kt [GraalVM Native Image · Oracle Linux 9 slim]
      API[http_api\nKtor 3.5 · Netty\nOpenAPI · JWT · Rate Limit]
      UC[usecases\nCQS · SimulationEnginePort]
      DS[domain-simulation\nSimulation · Scenario\nSimulationEngine]
      DK[domain-kanban\nBoard · Card · Step\nOrganization]
      DC[domain-common\nDomain · Audit · DomainError]
      PER[sql_persistence\nExposed DSL · HikariCP\nFlyway]
    end

    DB[(PostgreSQL)]
    MIG[[kanban-vision-migrate\nnative migration binary]]

    subgraph Observability
      P[Prometheus]
      G[Grafana]
      T[Grafana Tempo]
    end

    API --> UC
    UC --> DS
    DS --> DK
    DK --> DC
    UC --> PER
    PER --> DB
    MIG -->|Flyway| DB

    API -->|/metrics| P
    API -->|OTLP · OTel SDK| T
    P --> G
    T --> G
```

Production is packaged as two native binaries (app + migration Job) — see [Operations](Operations) and [GraalVM](GraalVM). Tracing uses the OTel SDK, no javaagent ([Observability](Observability), ADR-0031).

---

## Request flow

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant A as http_api
    participant U as usecases
    participant D as domain
    participant P as sql_persistence
    participant DB as PostgreSQL

    C->>A: HTTP request + JWT Bearer
    A->>A: JWT validation + rate limit + MDC(requestId)
    A->>U: Command / Query
    U->>D: apply domain rules (Either<DomainError, T>)
    U->>P: repository operation
    P->>DB: SQL query / UPSERT
    DB-->>P: rows
    P-->>U: domain entity
    U-->>A: Either<DomainError, Result>
    A-->>C: HTTP response + X-Request-ID
```

---

## Conventions

- Ports (repository interfaces) live in `usecases/repositories/`, **not** in `domain/`; implementations in `sql_persistence/repositories/`.
- CQS: each use case takes one `Command` (mutates) or `Query` (reads) and exposes `execute(...): Either<DomainError, T>`.
- Errors are typed (`Either<DomainError, T>` via Arrow); routes `.fold(...)` to HTTP.
- Any boundary/layer change requires an ADR first (`/adr` skill; ADRs are immutable — ADR-0023).

---

## References

[Architecture Domain](Architecture-Domain) · [Architecture Usecases](Architecture-Usecases) · [Architecture HTTP API](Architecture-HTTP-API) · [Architecture SQL Persistence](Architecture-SQL-Persistence) · [Architecture Fitness Functions](Architecture-Fitness-Functions)
