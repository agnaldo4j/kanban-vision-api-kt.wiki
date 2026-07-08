# Architecture — HTTP API

`http_api` exposes the simulation domain over REST with Ktor (Netty). It wires DI, installs the cross-cutting plugins, versions routes under `/api/v1`, and maps `DomainError` to HTTP.

## Bootstrap — `Main.kt`

Entry point is `io.ktor.server.netty.EngineMain.main(args)` (loads `application.conf`). `Application.module()` installs, in order:

| # | Step | Purpose |
|---|---|---|
| 1 | `Koin` | DI (`AppModule.koinModule`) |
| 2 | `configureTelemetry()` | OTel SDK — **before** the DB pool (ADR-0031) |
| 3 | `DatabaseFactory.init(...)` | Flyway migrations (toggled by `FLYWAY_ENABLED`) |
| 4 | `configureMetrics()` | Micrometer + Prometheus, `/metrics` (ADR-0007) |
| 5 | `configureObservability()` | `RequestIdPlugin` (X-Request-ID) + CallLogging MDC |
| 6 | `configureOpenApi()` | ktor-openapi + Swagger UI |
| 7 | `configureSerialization()` | kotlinx JSON (`ignoreUnknownKeys`) |
| 8 | `configureStatusPages()` | exceptions → `DomainErrorResponse` |
| 9 | `configureSecurityHeaders()` | CSP, X-Frame-Options, nosniff, … (ADR-0019) |
| 10 | `configureVersioningHeaders()` | `API-Version: 1.0` (ADR-0022) |
| 11 | `configureRequestLimits()` | max body 1 MB → 413 |
| 12 | `configureRateLimit()` | 100 req/min, keyed by XFF/remote host |
| 13 | `configureCors()` | origins from `CORS_ALLOWED_ORIGINS` |
| 14 | `configureAuthentication()` | JWT HMAC256, realm `jwt-auth` (ADR-0005) |
| 15 | `configureRouting()` | mounts routes |
| 16 | `configureDevAuthRoutes()` | only if `JWT_DEV_MODE=true` |

---

## Routes

Business routes are `authenticate("jwt-auth") { route("/api/v1") { simulationRoutes() } }`. Health/metrics/docs are public.

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/health` · `/health/live` · `/health/ready` | No | Health / liveness / readiness (503 if DB/circuit-breaker not ready) |
| `GET` | `/metrics` | No | Prometheus scrape |
| `GET` | `/api.json` · `/swagger` | No | OpenAPI spec + Swagger UI (served unconditionally) |
| `POST` | `/auth/token` | No | Dev JWT (only when `JWT_DEV_MODE=true`) |
| `GET` | `/api/v1/simulations` | JWT | List (query `organizationId`, `page`, `size`) |
| `POST` | `/api/v1/simulations` | JWT | Create → 201 |
| `GET` | `/api/v1/simulations/{id}` | JWT | Get one |
| `POST` | `/api/v1/simulations/{id}/run` | JWT | Run a day |
| `GET` | `/api/v1/simulations/{id}/days` | JWT | List daily snapshots |
| `GET` | `/api/v1/simulations/{id}/days/{day}/snapshot` | JWT | One day's snapshot |
| `GET` | `/api/v1/simulations/{id}/cfd` | JWT | Cumulative flow diagram series |

API versioning is URL-based (ADR-0022); the OpenAPI `server.url` is `/` since paths already embed `/api/v1`. Deprecation headers (`Deprecation`/`Sunset`/`Link`) are reserved for a future v2.

---

## Error handling

Use cases return `Either<DomainError, T>`; handlers `.fold(ifLeft = { respondWithDomainError(it) }, ifRight = { ... })`. `adapters/EitherRespond.kt` maps each variant:

| DomainError | HTTP |
|---|---|
| `ValidationError` | 400 (`ValidationErrorResponse`) |
| `*NotFound` (Board/Card/Step/Organization/Simulation) | 404 |
| `InvalidDecision` | 400 |
| `DayAlreadyExecuted` | 409 |
| `ServiceUnavailable` | 503 |
| `PersistenceError` | 500 |

Every response carries `requestId` (from `X-Request-ID`). `StatusPages` also maps body-parse errors → 400 and generic `Throwable` → 500, always as `DomainErrorResponse` (stack traces never reach the client — ADR-0019).

Decision DTOs: `DecisionRequest(type, payload).toDomain()` maps `MOVE_ITEM`/`BLOCK_ITEM`/`UNBLOCK_ITEM`/`ADD_ITEM` to the sealed `Decision` (else `InvalidDecision`).

---

## RunDay sequence

```mermaid
sequenceDiagram
    autonumber
    participant C as Client
    participant R as SimulationRoutes
    participant Obs as Observability (MDC)
    participant Span as SpanHelper
    participant UC as RunDayUseCase
    participant Met as DomainMetrics

    C->>R: POST /api/v1/simulations/{id}/run + Bearer
    R->>Obs: MDC.put("simulationId", id)
    R->>Span: withSpan("simulation.run_day")
    Span->>UC: execute(RunDayCommand)
    UC-->>Span: Either<DomainError, DailySnapshot>
    alt success
        Span-->>R: Right(snapshot)
        R->>Met: kanban_simulation_days_executed_total++
        R-->>C: 200 + DailySnapshotResponse
    else error
        Span-->>R: Left(domainError)
        R-->>C: mapped status + error body (requestId)
    end
```

> Tracing is via the **OTel SDK + Ktor/JDBC library instrumentation** — no javaagent (ADR-0031). Manual spans use `SpanHelper.withSpan(...)`. See [Observability](Observability).

## References

[Architecture](Architecture) · [Architecture Usecases](Architecture-Usecases) · [API Reference](API-Reference) · [Observability](Observability) · ADR-0005 · ADR-0019 · ADR-0022
