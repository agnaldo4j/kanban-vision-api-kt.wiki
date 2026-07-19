# Quality Scorecard — post-ADR-0038 (module extraction complete)

> Mirrors the in-repo immutable snapshot [`docs/quality/scorecard-2026-08.md`](https://github.com/agnaldo4j/kanban-vision-api-kt/blob/main/docs/quality/scorecard-2026-08.md) (ADR-0023).

Full re-score on `main` @ `bb190c0`, after the ADR-0038 cycle (GAP-CE..CL, PRs #295–#302) split the
single `:domain` module into three bounded-context modules — `domain-common`, `domain-kanban`,
`domain-simulation` — with the dependency graph `simulation → kanban → common` enforced by a new
fitness function. Each of the 22 dimensions was re-assessed with the corresponding `/skill` rubric and
the live CI signals.

## Overall — 9.22 / 10  (was 9.12)

**Method (reproducible):** the overall is the **simple arithmetic mean of the dimension scores** —
recomputable from the table (`202.9 / 22 = 9.22`).

The headline is a single structural change realised across eight small PRs:
- **Microservices / Modular Monolith 8.8 → 9.4** — the intentional `[E]` structural debt named last
  cycle ("the two contexts share one `domain` module … raising it needs an ADR-approved extraction,
  not a quick fix") is **resolved**. The context boundary is now a physical Gradle-module boundary, and
  the `simulation → kanban → common` direction is machine-enforced. **It crosses 9.0 for the first
  time; only three dimensions now sit below 9.0.**
- The extraction rippled honest gains into **Circular-dependency control (7.8 → 8.3)**, **Screaming
  Architecture (9.0 → 9.3)**, and small bumps to DDD, Clean Architecture, Refactoring, ADR, c4-model
  and Evolutionary Change.

> Overlap note: excluding the two overlapping rows (GraalVM, Circular-dependency control) the
> **20-skill** mean is **9.28** (`185.6 / 20`).

## 22-skill scorecard

| # | Skill | Dimension | Prev | New | Δ |
|---|---|---|---|---|---|
| 1 | ddd | Domain modeling | 9.6 | **9.7** | +0.1 |
| 2 | clean-architecture | Layering | 9.5 | **9.6** | +0.1 |
| 3 | screaming-architecture | Package intent | 9.0 | **9.3** | +0.3 |
| 4 | solid-principles | SOLID | 9.4 | 9.4 | — |
| 5 | fp-oo-kotlin | Functional Kotlin | 9.5 | 9.5 | — |
| 6 | refactoring | Code health | 9.2 | **9.3** | +0.1 |
| 7 | testing-and-observability | Test quality | 9.7 | 9.7 | — |
| 8 | kotlin-quality-pipeline | CI gates | 9.7 | 9.7 | — |
| 9 | openapi-quality | API docs | 9.0 | 9.0 | — |
| 10 | db-migrations | Schema | 9.1 | 9.1 | — |
| 11 | microservices-modular-monolith | Boundaries | 8.8 | **9.4** | +0.6 |
| 12 | local-and-production-environment | Infra | 9.3 | 9.3 | — |
| 13 | opentelemetry | Observability | 9.2 | 9.2 | — |
| 14 | evolutionary-change | Change mgmt | 9.2 | **9.4** | +0.2 |
| 15 | adr | Decision records | 9.6 | **9.7** | +0.1 |
| 16 | c4-model | Architecture docs | 9.0 | **9.2** | +0.2 |
| 17 | xp-kanban | Engineering practices | 9.4 | 9.4 | — |
| 18 | definition-of-done | DoD | 9.2 | 9.2 | — |
| 19 | owasp | Security | 8.5 | 8.5 | — |
| 20 | load-testing | Performance efficiency | 8.0 | 8.0 | — |
| 21 | graalvm | GraalVM / Native runtime | 9.0 | 9.0 | — |
| 22 | circular-dependency-control | Circular-dependency control | 7.8 | **8.3** | +0.5 |

**Mean = 202.9 / 22 = 9.22.** Nine dimensions rose; thirteen held; none regressed.

## What moved, and why (evidence)

- **Microservices/Modular 8.8 → 9.4** — `:domain` split into `domain-common` (`Domain`/`Audit`/
  `DomainError`/`CommonError`), `domain-kanban` (Board/Card/Step/Worker/Ability + Organization/Tribe/
  Squad/PolicySet + `KanbanError`) and `domain-simulation` (Simulation/Scenario/SimulationEngine/… +
  `SimulationError`). The customer-supplier edge `simulation → kanban` is a real `project` dependency,
  and `ProjectDependencyGraphTest` asserts the whole `simulation → kanban → common` graph and blocks any
  inversion (parses `build.gradle.kts`, since Konsist can't see `project` deps; parser hardened for
  multiline / named-arg forms). **Residual cap:** the DB schema is still unified with cross-context FKs
  (Database-per-context is ADR-0038's deferred Option 4).
- **Circular-dependency 7.8 → 8.3** — the project-dependency graph is now explicitly asserted, closing
  the "someone declares an inverted `project(...)` edge" gap that the package-level `HexagonalArchitectureTest`
  can't see. `PackageCycleTest` (whole-graph) still holds. Residual: class↔class cycles within a single
  package are not analysed (import-based, package granularity).
- **Screaming Architecture 9.0 → 9.3** — Gradle module names now scream the bounded contexts; errors are
  co-located with their aggregates (`KanbanError`/`SimulationError`); the generic `domain.errors` package
  is retired.
- **Evolutionary Change 9.2 → 9.4** — ADR-0038 executed as an eight-step J-Curve (GAP-CE..CL), each a
  single green PR, ADR-first for the `[E]` decision — a textbook incremental structural change.
- **DDD 9.7 / Clean 9.6 / Refactoring 9.3 / ADR 9.7 / c4-model 9.2** — strategic design sharpened
  (contexts as modules, per-context IDs and errors); dependency rule holds across three acyclic domain
  modules; disciplined behaviour-preserving refactoring; the architecture diagrams were updated this cycle.

## Key metrics (current)

- **Modules:** **7** — `domain-common`, `domain-kanban`, `domain-simulation`, `usecases`,
  `sql_persistence`, `http_api`, plus test-only `architecture`. Domain graph
  `domain-simulation → domain-kanban → domain-common` (fitness-enforced).
- **Tests:** ~540 across the product modules + Konsist.
- **Coverage:** JaCoCo gate **≥ 98%/module** (ADR-0029), all 7 modules; overall ~99%.
- **Mutation (PITest, STRONGER):** domain-common 100 (gate 90) · domain-kanban 82 (78) ·
  domain-simulation 77 (73) · usecases 60 (55) · sql_persistence 72 (65) · http_api 51 (45).
- **Static analysis:** Detekt 2.0.0-alpha.5 `warningsAsErrors`, **0** · KtLint 1.5.0, **0**.
- **Architecture fitness:** **19 fitness tests** across 8 suites, incl. the new **Project dependency
  graph**; `ContextBoundaryTest`/`DomainPurityTest` are now module-agnostic.
- **Supply chain:** CycloneDX SBOM + osv-scanner SCA, **blocking** (ADR-0025); 1 documented exception.
- **Runtime:** GraalVM Native Image — ~0.12 s startup, ~74 MiB RSS (ADR-0030→0032).

## Residual debt & candidate gaps for the next cycle

- **Security (8.5) — highest-value:** JWT verifies only the audience, not an `organizationId` claim; no
  caller-vs-resource ownership check (IDOR / cross-tenant); Swagger mounted unconditionally; no HSTS;
  rate limit keyed on a spoofable first `X-Forwarded-For`.
- **Performance (8.0):** single manual k6 baseline; no stress/soak/spike, no automated regression gate.
- **Circular-dependency (8.3):** class↔class cycles within a single package still not detected.
- **Microservices (9.4):** remaining cap is the unified DB schema with cross-context FKs (deferred
  Option 4 — an `[E]` decision with no current demand).
- **GraalVM (9.0):** `DomainErrorResponse` native error-path serialization relies on reachability
  metadata; native all-route smoke is manual.

## References

[Architecture](Architecture) · [Architecture Fitness Functions](Architecture-Fitness-Functions) · ADR-0023 · ADR-0038
