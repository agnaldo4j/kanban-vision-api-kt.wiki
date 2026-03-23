# Architecture HTTP API

## Responsabilidade

O módulo `http_api` expõe o domínio de simulação via REST com Ktor.

- Rotas HTTP: `/simulations`, `/health`, `/auth` (dev).
- Serialização JSON e contratos OpenAPI/Swagger.
- Plugins transversais: JWT Bearer, rate limit, status pages, métricas Micrometer, OTel tracing.

---

## Estrutura

| Artefato | Responsabilidade |
|---|---|
| `Main.kt` | Bootstrap e composição de plugins |
| `plugins/Routing.kt` | Montagem das rotas (`healthRoutes`, `simulationRoutes`) |
| `plugins/Authentication.kt` | JWT Bearer via `ktor-server-auth-jwt` |
| `plugins/RateLimit.kt` | 100 req/min por IP |
| `plugins/Metrics.kt` | Micrometer + Prometheus (`/metrics`) |
| `plugins/Observability.kt` | `RequestIdPlugin` + MDC (`requestId`, `simulationId`, `day`) |
| `plugins/SpanHelper.kt` | `withSpan()` para spans manuais OTel (ex.: `simulation.run_day`) |
| `plugins/StatusPages.kt` | Handler global de exceções não tratadas |
| `plugins/OpenApi.kt` | Configuração ktor-openapi + Swagger UI |
| `plugins/Serialization.kt` | kotlinx.serialization JSON |
| `routes/SimulationRoutes.kt` | Handlers + specs OpenAPI de `/simulations` |
| `routes/HealthRoutes.kt` | `/health`, `/health/live`, `/health/ready` |
| `routes/AuthRoutes.kt` | `POST /auth/token` (dev mode) |
| `routes/SimulationDtos.kt` | DTOs de request/response de simulação |
| `adapters/EitherRespond.kt` | `respondWithDomainError()` — mapeia `DomainError → HTTP` |
| `metrics/DomainMetrics.kt` | `kanban_simulation_days_executed_total` |
| `di/AppModule.kt` | Koin — wiring de use cases e repositórios |

---

## Diagrama de Componentes

```mermaid
flowchart LR
    Client[Cliente] -->|JWT Bearer| Routing[Ktor Routing]

    subgraph Plugins Cross-Cutting
      Auth[Authentication\nJWT Bearer]
      Rate[RateLimit\n100 req/min]
      Obs[Observability\nrequestId MDC]
      Met[Metrics\nMicrometer]
      OTel[SpanHelper\nOTel spans]
      SP[StatusPages]
      OpenAPI[OpenApi/Swagger]
    end

    Routing --> Auth
    Routing --> Rate
    Routing --> Obs
    Routing --> Met
    Routing --> SP
    Routing --> OpenAPI

    Routing -->|/health/*| HealthRoutes
    Routing -->|/auth/token| AuthRoutes[AuthRoutes\ndev mode only]
    Routing -->|/api/v1/simulations| SimRoutes[SimulationRoutes]

    SimRoutes --> OTel
    SimRoutes --> UCs[Use Cases\nusecases module]
    SimRoutes --> Either[EitherRespond\nDomainError → HTTP]
    SimRoutes --> DomainMetrics
```

---

## Rotas Disponíveis

| Método | Path | Auth | Descrição |
|---|---|---|---|
| `GET` | `/health` | Não | Health geral |
| `GET` | `/health/live` | Não | Liveness probe |
| `GET` | `/health/ready` | Não | Readiness probe (verifica DB) |
| `POST` | `/auth/token` | Não | Token JWT de dev (`JWT_DEV_MODE=true`) |
| `POST` | `/api/v1/simulations` | Sim | Criar simulação |
| `GET` | `/api/v1/simulations/{simulationId}` | Sim | Obter simulação |
| `POST` | `/api/v1/simulations/{simulationId}/run` | Sim | Executar dia de simulação |
| `GET` | `/api/v1/simulations/{simulationId}/days/{day}/snapshot` | Sim | Obter snapshot de um dia |

---

## Diagrama de Sequência — POST /api/v1/simulations/{id}/run

```mermaid
sequenceDiagram
    autonumber
    participant C as Cliente
    participant R as SimulationRoutes
    participant Obs as Observability
    participant Span as SpanHelper
    participant UC as RunDayUseCase
    participant Met as DomainMetrics

    C->>R: POST /api/v1/simulations/{id}/run\nAuthorization: Bearer <token>
    R->>Obs: MDC.put("simulationId", id)
    R->>R: parse decisions from body
    R->>Span: withSpan("simulation.run_day")
    Span->>UC: execute(RunDayCommand)
    UC-->>Span: Either<DomainError, DailySnapshot>
    alt success
        Span-->>R: Right(snapshot)
        R->>Met: recordSimulationDayExecuted()
        R->>Obs: MDC.put("day", snapshot.day)
        R-->>C: 200 OK + DailySnapshotResponse
    else error
        Span-->>R: Left(domainError)
        R-->>C: mapped HTTP status + error body
    end
```

---

## Diagrama de Sequência — POST /api/v1/simulations

```mermaid
sequenceDiagram
    autonumber
    participant C as Cliente
    participant R as SimulationRoutes
    participant UC as CreateSimulationUseCase

    C->>R: POST /api/v1/simulations\n{organizationId, wipLimit, teamSize, seedValue}
    R->>UC: execute(CreateSimulationCommand)
    UC-->>R: Either<DomainError, simulationId>
    alt success
        R-->>C: 201 Created + SimulationCreatedResponse
    else error
        R-->>C: 400/404/500 + error body
    end
```

---

## Padrões de API

- Todos os erros retornam `requestId` para correlação de logs.
- Endpoints documentados em OpenAPI (`/api.json`) e Swagger UI (`/swagger`).
- Rotas `/api/v1/*` protegidas por JWT Bearer; health e auth dev são públicas.
- OTel Java Agent instrumenta automaticamente Ktor (Netty) e JDBC — spans visíveis no Grafana Tempo.