# Quality Analysis

**Overall score: 9.4 / 10** (18-skill scorecard, ISO/IEC 25010 dimensions). This page is a current-state snapshot; the decision history lives in the [ADRs](https://github.com/agnaldo4j/kanban-vision-api-kt/tree/main/adr) and [GitHub Project #6](https://github.com/users/agnaldo4j/projects/6) (ADR-0023).

Since the scorecard was last scored, the project completed the **GraalVM roadmap** (ADR-0030 → 0031 → 0032): production now runs as a Native Image with OTel SDK observability (no javaagent).

---

## 18-skill scorecard

| Skill | Dimension | Score | Current state |
|---|---|---|---|
| `ddd` | Domain modeling | 9.5 | Aggregates `Board` + `Simulation`, typed refs, sealed `Decision`, `DomainEvent`s, pure `SimulationEngine` service |
| `clean-architecture` | Layering | 9.5 | `http_api → usecases → domain`; ports in `usecases/repositories/`; enforced by Konsist |
| `screaming-architecture` | Package intent | 9.0 | `domain/model/` split into `kanban/`, `organization/`, `simulation/` |
| `solid-principles` | SOLID | 8.9 | SRP/DIP applied across use cases and ports |
| `fp-oo-kotlin` | Functional Kotlin | 9.5 | `Either<DomainError,T>`, immutable models, Arrow 2.2.3, immutable engine pipeline (ADR-0018) |
| `refactoring` | Code health | 9.0 | Clean naming (`Step`), object refs, rebuilt behavioural suite |
| `testing-and-observability` | Test quality | 9.7 | ~501 tests, JaCoCo ≥ 98%, Kotest 6.2.1 property tests, Pact contracts, PITest on all 4 modules |
| `kotlin-quality-pipeline` | CI gates | 9.7 | Detekt 2 + KtLint + JaCoCo 98% + PITest + Konsist + Codecov; Java 25 single JDK |
| `openapi-quality` | API docs | 9.0 | Complete specs — body examples, `requestId` on all codes, Bearer scheme |
| `db-migrations` | Schema | 9.1 | Flyway; JSONB blobs (ADR-0013); migration as a native k8s Job binary |
| `microservices-modular-monolith` | Boundaries | 8.4 | Modular monolith; Context Map (3 BCs + 2 extraction candidates) |
| `local-and-production-environment` | Infra | 9.3 | **GraalVM Native Image** in prod (ADR-0032), docker-compose, hardened k8s (readOnlyRootFS, HPA, PDB) |
| `opentelemetry` | Observability | 9.2 | **OTel SDK + library instrumentation, no javaagent** (ADR-0031); Prometheus + Grafana + Tempo; MDC `trace_id`/`span_id` |
| `evolutionary-change` | Change mgmt | 8.8 | Incremental workflow, explicit policies, 1-gap-per-session, J-curve tolerances |
| `adr` | Decision records | 9.6 | 29 ADRs (0002–0032), immutable (ADR-0023); roadmap tracked on Project #6 |
| `c4-model` | Architecture docs | 9.0 | Wiki C4 + class + sequence diagrams kept in sync |
| `xp-kanban` | Engineering practices | 8.7 | WIP limit 1, PR discipline, quality-first merges |
| `definition-of-done` | DoD | 9.0 | High adherence to tests/coverage/checks before merge |

---

## Coverage (JaCoCo ≥ 98% per module — ADR-0029)

| Module | ~Tests |
|---|---|
| `domain` | 197 |
| `usecases` | 59 |
| `sql_persistence` | 76 |
| `http_api` | 155 |
| `architecture` | 14 |

**~501 tests total.** Gate is **≥ 98% instruction coverage per module** (raised from 97% in ADR-0029). Per-module excludes are framework infrastructure only (Ktor DSL synthetic lambdas, `MainKt`/`MigrationMainKt`, `DatabaseFactory`, request/response DTOs). Never lower a threshold to pass a PR.

Test types: pure unit + Kotest property-based (`domain`), MockK + `runTest` (`usecases`), embedded PostgreSQL zonky (`sql_persistence`), Ktor `testApplication` + Pact (`http_api`), Konsist fitness functions (`architecture`).

---

## Mutation testing (PITest, STRONGER)

Per-module gates in each `build.gradle.kts`; CI runs `./gradlew pitestAll`.

| Module | Gate | Scope |
|---|---|---|
| `domain` | **78** | `com.kanbanvision.domain.*` (whole module) |
| `usecases` | **55** | `com.kanbanvision.usecases.*` |
| `sql_persistence` | **65** | `com.kanbanvision.persistence.*` |
| `http_api` | **45** | `plugins.*`, `adapters.*`, `events.*` (routes excluded — hang factory / 74% of mutants) |

---

## Performance

Multiple baselines in `docs/quality/` track the runtime evolution (JVM JIT → GraalVM JIT → OTel SDK → Native Image). Current production (Native Image): startup **0.12 s**, ~**74 MiB** RSS, **326 MB** image, ~2,300 req/s at 0% failures. Full numbers, methodology and the JIT-vs-Native trade-off: [Performance Load Testing](Performance-Load-Testing). k6 thresholds are an executable signal, never a PR gate (ADR-0027).

---

## Strengths

- Consistent domain terminology in code and persistence; typed refs, no string-id shortcuts in aggregates.
- Robust CI gates: Detekt + KtLint + JaCoCo ≥ 98% + PITest (all 4 modules) + Konsist + Codecov.
- ~501 tests spanning unit, property-based (Kotest 6.2.1), integration (zonky), route (Ktor), contract (Pact).
- Complete observability: metrics, OTel SDK traces, structured logs, request correlation.
- Supply chain gate (SBOM + SCA), architecture fitness functions, and performance baselines all wired into CI.
- **Production hardening**: GraalVM Native Image (9× faster startup, −79% memory), hardened k8s, dedicated migration Job binary.

## References

[Development Guide](Development-Guide) · [Architecture Fitness Functions](Architecture-Fitness-Functions) · [Security Supply Chain](Security-Supply-Chain) · [Performance Load Testing](Performance-Load-Testing) · [GraalVM](GraalVM) · ADR index
