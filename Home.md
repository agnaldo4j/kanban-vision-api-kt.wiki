# Kanban Vision API — Documentation

> Organization-scoped Kanban flow simulator exposed as a versioned REST API — built with Kotlin, Clean Architecture and Arrow-kt on Ktor, and shipped to production as a **GraalVM Native Image**.

---

## Project status (July 2026)

| Item | State |
|---|---|
| Quality score | **9.37 / 10** (22-skill scorecard — see [Quality Analysis](Quality-Analysis)) |
| JaCoCo coverage | **≥ 98% per module** (ADR-0029) |
| Detekt / KtLint violations | **0** (`warningsAsErrors`) |
| Test suite | ~**540 tests** across 7 modules (JUnit 6.1.2 + MockK + Kotest 6.2.2 property tests + Pact) |
| Production runtime | **GraalVM Native Image** — startup 0.12 s, ~74 MiB RSS, 326 MB image (ADR-0032) |
| Observability | OTel SDK + library instrumentation, **no javaagent** (ADR-0031) |
| Supply chain | CycloneDX SBOM + osv-scanner SCA blocking gate (ADR-0025) |

### Delivery roadmap (high level)

The project evolved through hardening, operations, domain, and excellence cycles, then a quality audit (ISO/IEC 25010), and most recently the **GraalVM roadmap** — all merged to `main`:

| Phase | Outcome |
|---|---|
| Quality audit `P6` | Detekt 2 + Java 25 daemon (ADR-0024), SBOM/SCA (ADR-0025), PITest on `usecases`, Konsist fitness functions (ADR-0026), k6 baseline (ADR-0027) |
| Excellence `P7` | Mutation testing on all 4 modules, property-based tests, security ForbiddenImports (ADR-0028), JaCoCo raised to 98% (ADR-0029) |
| **GraalVM roadmap** | ADR-0030 (strategy) → ADR-0031 (observability without javaagent) → **ADR-0032 (Native Image in production)**. Production now runs two native binaries: the app and a dedicated migration binary. |

> Progress is tracked only on [GitHub Project #6](https://github.com/users/agnaldo4j/projects/6) (ADR-0023). ADRs are immutable records of decisions; this wiki references them but never restates a decision.

---

## Architecture in one line

```mermaid
flowchart LR
    Client[Client / Player] -->|HTTP + JWT Bearer| API[http_api\nKtor 3.5 REST + OpenAPI]
    API --> UC[usecases\nCQS application layer]
    UC --> D[domain\nAggregates + SimulationEngine]
    UC --> SP[sql_persistence\nJDBC + Exposed + HikariCP]
    SP --> PG[(PostgreSQL)]

    subgraph Observability
      P[Prometheus] --> G[Grafana]
      T[Tempo] --> G
    end

    API -->|/metrics| P
    API -->|OTLP gRPC / OTel SDK| T
```

Strict Dependency Rule (`domain ← usecases ← sql_persistence/http_api`) enforced in CI by [Konsist fitness functions](Architecture-Fitness-Functions). See [Architecture](Architecture) for the C4 view and module index.

---

## Tech stack

| Concern | Technology |
|---|---|
| Language / build | Kotlin 2.4.10 · Gradle 9.6.1 (config cache) · **Java 25 LTS** single JDK (ADR-0024) — see [JVM](JVM) |
| Production runtime | **GraalVM Native Image** (AOT) — Oracle Linux 9 slim, 326 MB (ADR-0030/0032) — see [GraalVM](GraalVM) |
| HTTP | Ktor 3.5.1 (Netty) — routes versioned under `/api/v1` (ADR-0022) |
| Auth | JWT Bearer (`ktor-server-auth-jwt`) |
| Rate limiting | 100 req/min per IP (`ktor-server-rate-limit`) |
| Serialization | kotlinx.serialization |
| DI | Koin 4.2.2 |
| Persistence | Exposed DSL 1.3.1 + HikariCP 7.1.0; Flyway 12.11.0 migrations; PostgreSQL |
| Functional types | Arrow-kt 2.2.3 (Either, Raise, zipOrAccumulate) |
| Metrics | Micrometer + Prometheus (`/metrics`) |
| Tracing | OpenTelemetry SDK + library instrumentation → Grafana Tempo (**no javaagent** — ADR-0031) |
| Logs | SLF4J + Logback + logstash JSON encoder (`LOG_FORMAT=json`); MDC `trace_id`/`span_id` |
| Testing | JUnit 6.1.2 + MockK 1.14.11 + zonky embedded PostgreSQL + Kotest 6.2.2 property tests + Pact JVM 4.7.3 |
| Mutation testing | PITest 1.25.3 (STRONGER) — gates `domain-common` 90 · `domain-kanban` 78 · `domain-simulation` 73 · `usecases` 55 · `sql_persistence` 65 · `http_api` 45 |
| Fitness functions | Konsist 0.17.3 — test-only `architecture/` module (ADR-0026) |
| Supply chain | CycloneDX SBOM 3.3.0 (runtimeClasspath + migrationRuntime) + osv-scanner v2 SCA — blocking gate (ADR-0025) |
| Load testing | k6 2.x — `load/simulation-journey.js`, baselines in `docs/quality/` (ADR-0027) — see [Performance Load Testing](Performance-Load-Testing) |
| Quality | Detekt 2.0.0-alpha.5 + KtLint 1.5.0 + JaCoCo ≥ 98% + Codecov |
| Containers / orchestration | Docker multi-stage (native) + docker-compose + Kubernetes manifests |
| CI/CD | GitHub Actions → GHCR (build + push on merge / tag) |

---

## Pages

### Overview & usage
| Page | Description |
|---|---|
| [Architecture](Architecture) | C4 view, module map, Dependency Rule |
| [API Reference](API-Reference) | Endpoints, JWT auth, error model, examples |
| [Development Guide](Development-Guide) | Setup, commands, quality gates, pitfalls |

### Architecture deep-dive
| Page | Description |
|---|---|
| [Architecture Domain](Architecture-Domain) | Aggregates, `SimulationEngine`, value objects, invariants |
| [Architecture Usecases](Architecture-Usecases) | CQS commands/queries, ports |
| [Architecture HTTP API](Architecture-HTTP-API) | Routes, plugins, DTOs, error handling |
| [Architecture SQL Persistence](Architecture-SQL-Persistence) | Exposed DSL, JDBC, Flyway, JSONB |
| [Architecture Fitness Functions](Architecture-Fitness-Functions) | Konsist rules enforcing the architecture in CI |

### Runtime & build
| Page | Description |
|---|---|
| [JVM](JVM) | Java 25 single-JDK model, convention plugin, config cache, fat JAR, JIT |
| [GraalVM](GraalVM) | Native Image in production, reachability metadata, AOT trade-offs |

### Operations & quality
| Page | Description |
|---|---|
| [Observability](Observability) | Metrics, OTel SDK traces, structured logs, health, Grafana stack |
| [Operations](Operations) | Native Docker image, Kubernetes, CI/CD, env vars |
| [Performance Load Testing](Performance-Load-Testing) | k6 journey, profiles, all baselines, JIT vs Native |
| [Quality Analysis](Quality-Analysis) | 22-skill scorecard, gates, coverage |
| [Security Supply Chain](Security-Supply-Chain) | SBOM, SCA, exception policy, security headers |

---

## Quick links

- [GitHub repository](https://github.com/agnaldo4j/kanban-vision-api-kt)
- [Swagger UI](http://localhost:8080/swagger) _(local)_
- [CI pipeline](https://github.com/agnaldo4j/kanban-vision-api-kt/actions)
- [ADR index](https://github.com/agnaldo4j/kanban-vision-api-kt/tree/main/adr)
- [Explicit policies](https://github.com/agnaldo4j/kanban-vision-api-kt/blob/main/docs/politicas-explicitas.md)
- [Performance baselines](https://github.com/agnaldo4j/kanban-vision-api-kt/tree/main/docs/quality)

---

## Project at a glance

```
Kotlin 2.4.10 · Ktor 3.5.1 · Arrow-kt 2.2.3 · Koin 4.2.2 · Exposed DSL · Flyway · PostgreSQL
Java 25 LTS · GraalVM Native Image (production) · OTel SDK (no javaagent) · Docker · Kubernetes
Detekt 2 + KtLint + JaCoCo ≥ 98% + PITest + Konsist + Kotest + Pact · CycloneDX SBOM + osv-scanner SCA
```
