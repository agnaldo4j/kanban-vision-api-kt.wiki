# Architecture

Esta página é o índice da arquitetura por módulo.

## Módulos

- [Domain Module](https://github.com/agnaldo4j/kanban-vision-api-kt/wiki/Architecture-Domain)
- [Usecases Module](https://github.com/agnaldo4j/kanban-vision-api-kt/wiki/Architecture-Usecases)
- [SQL Persistence Module](https://github.com/agnaldo4j/kanban-vision-api-kt/wiki/Architecture-SQL-Persistence)
- [HTTP API Module](https://github.com/agnaldo4j/kanban-vision-api-kt/wiki/Architecture-HTTP-API)

## Visão Geral (C4 - Containers)

```mermaid
flowchart LR
    Client[Client / Player] --> API[http_api\nKtor REST + OpenAPI + Auth]
    API --> UC[usecases\nApplication Services]
    UC --> D[domain\nEntities + Rules + Simulation]
    UC --> SP[sql_persistence\nJDBC Repositories]
    SP --> PG[(PostgreSQL)]
```

## Fluxo Macro

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant A as http_api
    participant U as usecases
    participant D as domain
    participant P as sql_persistence
    participant DB as PostgreSQL

    C->>A: HTTP request
    A->>U: Use case command/query
    U->>D: Apply domain rules
    U->>P: Repository operation
    P->>DB: SQL
    DB-->>P: Row(s)
    P-->>U: Domain model
    U-->>A: Either<DomainError, Result>
    A-->>C: HTTP response
```

## Regras de Navegação

- O detalhamento técnico e diagramas de cada módulo ficam nas páginas de módulo.
- Esta página deve permanecer enxuta como índice e visão arquitetural transversal.
