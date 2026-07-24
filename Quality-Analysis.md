# Quality Scorecard — post-GAP-CB (in-cluster observability + CI/supply-chain hardening)

> Mirrors the in-repo immutable snapshot [`docs/quality/scorecard-2026-09.md`](https://github.com/agnaldo4j/kanban-vision-api-kt/blob/main/docs/quality/scorecard-2026-09.md) (ADR-0023) — the authoritative per-dimension evidence.

Full re-score on `main` after the **GAP-CB cycle** (ADR-0043 shipped the in-cluster k8s observability stack)
and its follow-ups **GAP-DC/DB/DA** plus two supply-chain CVE fixes. Eight dimensions rose: **Observability
9.2 → 9.5** (in-cluster Prometheus + Alertmanager + alert-sink + Grafana, ADR-0043), **Circular-dependency
8.3 → 8.7** (class↔class cycle detection — `ClassCycleTest`/`ClassGraphTest`/`CycleDetectionTest`, GAP-CO/CV),
**Infra 9.3 → 9.5**, **Security 9.0 → 9.2** (SBOM covers `migrationRuntime`, 0 osv exceptions, migrate binary
smoke-tested), **CI gates 9.7 → 9.8** (`config-lint` validates the k8s config copies, GAP-DB), **GraalVM 9.1
→ 9.2**, **c4-model 9.2 → 9.3**, **Performance 8.7 → 8.8**. See `scorecard-2026-09.md` for the full evidence.

## Overall — 9.35 / 10  (was 9.28)

**Method (reproducible):** the overall is the **simple arithmetic mean of the dimension scores** —
recomputable from the table (`205.7 / 22 = 9.35`).

Two things move the headline, and honesty demands both:
- **Microservices / Modular Monolith 8.8 → 9.4** — the intentional `[E]` structural debt ("the two
  contexts share one `domain` module … raising it needs an ADR-approved extraction, not a quick fix")
  is **resolved** by ADR-0038: a physical Gradle-module boundary with the `simulation → kanban → common`
  direction machine-enforced. It rippled gains into **Circular-dependency control (7.8 → 8.3)**,
  **Screaming Architecture (9.0 → 9.3)**, and small bumps to DDD, Clean Architecture, Refactoring, ADR,
  c4-model and Evolutionary Change.
- **A genuine full re-score corrected three dimensions the July scorecard held stale** (fixed by
  intervening gaps, verified against the code): **Security 8.5 → 9.0** (GAP-BK Swagger gating; GAP-BL
  HSTS + `/auth` limit + spoof-resistant XFF keying; org-scoped JWT), **Performance 8.0 → 8.7** (GAP-BO
  stress/soak/spike + `perf-regression.sh`), **GraalVM 9.0 → 9.1** (GAP-BM native error-path).

**Only two dimensions now sit below 9.0** (Performance 8.7, Circular-dependency 8.3).

> Overlap note: excluding the two overlapping rows (GraalVM, Circular-dependency control) the
> **20-skill** mean is **9.34** (`186.8 / 20`).

## 22-skill scorecard

> Mirrors the in-repo immutable snapshot `docs/quality/scorecard-2026-09.md` (post-GAP-CB). **Prev = 2026-08.**

| # | Skill | Dimension | Prev (2026-08) | New | Δ |
|---|---|---|---|---|---|
| 1 | ddd | Domain modeling | 9.7 | 9.7 | — |
| 2 | clean-architecture | Layering | 9.6 | 9.6 | — |
| 3 | screaming-architecture | Package intent | 9.3 | 9.3 | — |
| 4 | solid-principles | SOLID | 9.4 | 9.4 | — |
| 5 | fp-oo-kotlin | Functional Kotlin | 9.5 | 9.5 | — |
| 6 | refactoring | Code health | 9.3 | 9.3 | — |
| 7 | testing-and-observability | Test quality | 9.7 | 9.7 | — |
| 8 | kotlin-quality-pipeline | CI gates | 9.7 | **9.8** | +0.1 |
| 9 | openapi-quality | API docs | 9.0 | 9.0 | — |
| 10 | db-migrations | Schema | 9.1 | 9.1 | — |
| 11 | microservices-modular-monolith | Boundaries | 9.4 | 9.4 | — |
| 12 | local-and-production-environment | Infra | 9.3 | **9.5** | +0.2 |
| 13 | opentelemetry | Observability | 9.2 | **9.5** | +0.3 |
| 14 | evolutionary-change | Change mgmt | 9.4 | 9.4 | — |
| 15 | adr | Decision records | 9.7 | 9.7 | — |
| 16 | c4-model | Architecture docs | 9.2 | **9.3** | +0.1 |
| 17 | xp-kanban | Engineering practices | 9.4 | 9.4 | — |
| 18 | definition-of-done | DoD | 9.2 | 9.2 | — |
| 19 | owasp | Security | 9.0 | **9.2** | +0.2 |
| 20 | load-testing | Performance efficiency | 8.7 | **8.8** | +0.1 |
| 21 | graalvm | GraalVM / Native runtime | 9.1 | **9.2** | +0.1 |
| 22 | circular-dependency-control | Circular-dependency control | 8.3 | **8.7** | +0.4 |

**Mean = 205.7 / 22 = 9.35.** Eight dimensions rose this cycle (Observability, Infra, Security, CI gates, GraalVM, Circular-dependency, c4-model, Performance); the rest held; none regressed.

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
- **Supply chain:** CycloneDX SBOM + osv-scanner SCA, **blocking** (ADR-0025/GAP-DA — SBOM cobre `runtimeClasspath` + `migrationRuntime`); **0 exceções ativas**.
- **Runtime:** GraalVM Native Image — ~0.12 s startup, ~74 MiB RSS (ADR-0030→0032).

## Residual debt & candidate gaps for the next cycle

- **Performance (8.7):** profiles + comparator exist (GAP-BO) but stay **manual by design** (ADR-0027 —
  CI runners too noisy for a stable machine-dependent baseline); no per-PR regression gate; single env.
- **Circular-dependency (8.3):** class↔class cycles within a single package still not detected.
- **Security (9.0):** the concrete IDOR/header/rate-limit residuals are closed (GAP-BK/BL); what remains
  is lower-leverage — HS256 symmetric JWT, no automated DAST/pentest.
- **Microservices (9.4):** remaining cap is the unified DB schema with cross-context FKs (deferred
  Option 4 — an `[E]` decision with no current demand).
- **GraalVM (9.1):** error-path serialization fixed (GAP-BM); native all-route smoke is still a probed
  subset.

## References

[Architecture](Architecture) · [Architecture Fitness Functions](Architecture-Fitness-Functions) · ADR-0023 · ADR-0038
