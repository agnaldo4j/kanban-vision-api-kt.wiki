# Architecture

Esta página é o índice da arquitetura por módulo.

## Módulos

- [Domain Module](Architecture-Domain) — entidades puras, regras de negócio, SimulationEngine
- [Usecases Module](Architecture-Usecases) — use cases de simulação, CQS, portas
- [SQL Persistence Module](Architecture-SQL-Persistence) — repositórios JDBC, serializadores, Flyway
- [HTTP API Module](Architecture-HTTP-API) — rotas Ktor, plugins, DTOs, OpenAPI

---

## Regra de Dependência

```
http_api → usecases → domain
sql_persistence → domain
sql_persistence → usecases   (implementa portas)
http_api → sql_persistence   (apenas wiring via Koin AppModule)
```

Nunca: `domain → usecases`, `domain → http_api`, `usecases → http_api`.

> **Enforçada por fitness functions** (ADR-0026): a Regra de Dependência, a pureza do `domain`
> e o placement dos ports são testes Konsist no módulo `architecture/` — rodam no `testAll` e
> falham o CI. Detalhes: [Architecture Fitness Functions](Architecture-Fitness-Functions).

---

## Visão C4 — Containers

```mermaid
flowchart LR
    Player([Cliente / Player]) -->|HTTP REST + JWT| API

    subgraph kanban-vision-api-kt
      API[http_api\nKtor 3.5 · Netty\nOpenAPI · JWT · Rate Limit]
      UC[usecases\nCQS · SimulationEnginePort]
      DOM[domain\nBoard · Step · Card\nSimulation · SimulationEngine]
      PER[sql_persistence\nJDBC · HikariCP\nFlyway migrations]
    end

    DB[(PostgreSQL)]

    subgraph Observability Stack
      P[Prometheus]
      G[Grafana\n+ Alertmanager]
      T[Grafana Tempo]
    end

    API --> UC
    UC --> DOM
    UC --> PER
    PER --> DB

    API -->|/metrics OTLP| P
    API -->|OTLP traces| T
    P --> G
    T --> G
```

---

## Fluxo Macro de Requisição

```mermaid
sequenceDiagram
    autonumber
    participant C as Cliente
    participant A as http_api
    participant U as usecases
    participant D as domain
    participant P as sql_persistence
    participant DB as PostgreSQL

    C->>A: HTTP request + JWT Bearer
    A->>A: JWT validation + rate limit + MDC(requestId)
    A->>U: Command / Query
    U->>D: apply domain rules (Either<DomainError, T>)
    U->>P: Repository operation
    P->>DB: SQL query / UPSERT
    DB-->>P: rows
    P-->>U: domain entity
    U-->>A: Either<DomainError, Result>
    A-->>C: HTTP response + X-Request-ID header
```

---

## Regras de Navegação

- O detalhamento técnico e diagramas de cada módulo ficam nas páginas de módulo.
- Esta página permanece como índice e visão arquitetural transversal.
- Qualquer mudança de boundary ou camada deve ser precedida de ADR (`/adr` skill).