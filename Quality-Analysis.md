# Quality Scorecard — post-GAP-DD/DE (evolução das dimensões abaixo de 9.0)

> Mirrors the in-repo immutable snapshot [`docs/quality/scorecard-2026-10.md`](https://github.com/agnaldo4j/kanban-vision-api-kt/blob/main/docs/quality/scorecard-2026-10.md) (ADR-0023) — the authoritative per-dimension evidence.

Full re-score on `main` after the **evolution cycle** that targeted the two dimensions still below 9.0 in the
2026-09 scorecard. **Two dimensions rose:** **Circular-dependency 8.7 → 9.0** (GAP-DD #341 — the
constructor-injection Koin DI cycle fitness function `DiWiringCycleTest`) and **Performance 8.8 → 8.9**
(GAP-DE #342 — p99 tail-latency tracking in the k6 baseline). The other 20 held. Both were **principled
plateaus**, so the cycle chose the highest-value increment for each and **explicitly accepted** the residual
cap rather than chase the score.

## Overall — 9.37 / 10  (was 9.35)

**Method (reproducible):** the overall is the **simple arithmetic mean of the dimension scores** —
recomputable from the table (`206.1 / 22 = 9.37`).

- **Circular-dependency 8.7 → 9.0** — GAP-DD closed the highest-severity blind spot the
  `/circular-dependency-control` skill itself names: a **constructor-injection cycle** (`A(B)` + `B(A)` →
  Koin `StackOverflowError` at wiring), invisible to the import graph (`PackageCycleTest`) and the
  intra-package composition graph (`ClassCycleTest`) because wiring is assembled in `AppModule`,
  cross-package, resolved by *type* (`get()`). `DiWiringCycleTest` parses the `single { }` bindings into a
  port→impl map, reads each component's primary-constructor param types (Konsist) and runs the shared
  `findCycle` DFS — green today (the wiring is a DAG), so its value is a **regression guard**. Review
  hardened it: self-injection self-edges are preserved (a real Koin cycle, ≠ data composition) and a
  wired-component simple-name collision now fails loud. **Residual:** static import/declaration analysis,
  not a runtime call-graph.
- **Performance 8.8 → 8.9** — GAP-DE enriched the SLO signal from p95-only to **p95 + p99** (tail latency):
  `summaryTrendStats` materialises `p(99)`, per-endpoint p99 SLO budgets in `baseThresholds`, and
  `perf-regression.sh` compares the tail with its own `P99_RISE_PCT` tolerance (graceful-skip until the CI
  reference is re-bootstrapped). **Residual (why still < 9.0):** the deliberate **no per-PR blocking gate**
  (ADR-0027: a flaky perf gate is worse than none) and single reference environment remain — an accepted
  trade-off, not a defect; the empirical p99 baseline lands on the next reference-machine run / CI-reference
  bootstrap (ADR-0039).

**Only Performance now sits below 9.0** (8.9); Circular-dependency crossed to 9.0.

> Overlap note: excluding the two overlapping rows (GraalVM, Circular-dependency control) the **20-skill**
> mean is **9.395** (`187.9 / 20`).

## 22-skill scorecard

> Mirrors the in-repo immutable snapshot `docs/quality/scorecard-2026-10.md`. **Prev = 2026-09.**

| # | Skill | Dimension | Prev (2026-09) | New | Δ |
|---|---|---|---|---|---|
| 1 | ddd | Domain modeling | 9.7 | 9.7 | — |
| 2 | clean-architecture | Layering | 9.6 | 9.6 | — |
| 3 | screaming-architecture | Package intent | 9.3 | 9.3 | — |
| 4 | solid-principles | SOLID | 9.4 | 9.4 | — |
| 5 | fp-oo-kotlin | Functional Kotlin | 9.5 | 9.5 | — |
| 6 | refactoring | Code health | 9.3 | 9.3 | — |
| 7 | testing-and-observability | Test quality | 9.7 | 9.7 | — |
| 8 | kotlin-quality-pipeline | CI gates | 9.8 | 9.8 | — |
| 9 | openapi-quality | API docs | 9.0 | 9.0 | — |
| 10 | db-migrations | Schema | 9.1 | 9.1 | — |
| 11 | microservices-modular-monolith | Boundaries | 9.4 | 9.4 | — |
| 12 | local-and-production-environment | Infra | 9.5 | 9.5 | — |
| 13 | opentelemetry | Observability | 9.5 | 9.5 | — |
| 14 | evolutionary-change | Change mgmt | 9.4 | 9.4 | — |
| 15 | adr | Decision records | 9.7 | 9.7 | — |
| 16 | c4-model | Architecture docs | 9.3 | 9.3 | — |
| 17 | xp-kanban | Engineering practices | 9.4 | 9.4 | — |
| 18 | definition-of-done | DoD | 9.2 | 9.2 | — |
| 19 | owasp | Security | 9.2 | 9.2 | — |
| 20 | load-testing | Performance efficiency | 8.8 | **8.9** | +0.1 |
| 21 | graalvm | GraalVM / Native runtime | 9.2 | 9.2 | — |
| 22 | circular-dependency-control | Circular-dependency control | 8.7 | **9.0** | +0.3 |

**Mean = 206.1 / 22 = 9.37.** Two dimensions rose (Circular-dependency, Performance); twenty held; none regressed.

## What moved, and why (evidence)

- **Circular-dependency 8.7 → 9.0** — `DiWiringCycleTest` (GAP-DD) is the fourth cycle gate, alongside
  `PackageCycleTest` (import graph), the class-cycle trio `ClassCycleTest`/`ClassGraphTest`/`CycleDetectionTest`
  (GAP-CO/CV) and `ProjectDependencyGraphTest` (module graph) — all on the shared `CycleDetection.findCycle`
  DFS. It models the one high-severity cycle class the others miss: constructor injection assembled in
  `AppModule`. The review of #341 sharpened a durable lesson (now in `docs/quality/lessons-learned.md` +
  the `pr-harness` §2.5 checklist): **reusing a cycle detector across gates requires re-validating what a
  self-loop means in that domain** — data composition (`TreeNode(children: List<TreeNode>)`, legitimate) ≠
  eager DI construction (self-injection, a real cycle).
- **Performance 8.8 → 8.9** — the k6 journey now summarises `p(99)` (via `summaryTrendStats`) and carries
  per-endpoint p99 SLO ceilings; `perf-regression.sh` compares the tail. The empirical p99 is deferred to a
  reference-machine measurement / CI-reference bootstrap — no number is fabricated in a noisy environment.
- **The other 20 dimensions held** — re-verified against the current code; no material change since #340.

## Key metrics (current)

- **Modules:** **7 total** — 6 product (`domain-common`, `domain-kanban`, `domain-simulation`, `usecases`, `sql_persistence`, `http_api`) + the test-only `architecture`. Graph `simulation → kanban → common`.
- **Coverage:** JaCoCo gate **≥ 98%/module** (ADR-0029); measured overall ~99.4%.
- **Architecture fitness:** Konsist + JUnit — now **12 suites**, including the new **`DiWiringCycleTest`**
  (constructor-injection cycle).
- **Static analysis:** Detekt 2.0.0-alpha.5 `warningsAsErrors`, **0** · KtLint 1.5.0, **0**.
- **Performance:** k6 baseline p95 ~22 ms, ~1,644 req/s (ADR-0027, manual); **p99 tail-latency now tracked**
  (GAP-DE); scheduled non-blocking regression tripwire (ADR-0039).
- **Supply chain:** CycloneDX SBOM over `runtimeClasspath` **+ `migrationRuntime`** + osv-scanner, **blocking**
  (ADR-0025/GAP-DA); **0 active exceptions**.
- **Runtime:** GraalVM Native Image — ~0.12 s startup, ~74 MiB RSS (ADR-0030→0032).

## Residual debt & candidate gaps for the next cycle

- **Performance (8.9):** the **sole** dimension below 9.0 — capped **by design** (ADR-0027: no per-PR gate,
  shared runners too noisy; single reference environment). p99 is now instrumented; its empirical baseline
  lands on the next reference-machine run / CI-reference bootstrap (ADR-0039).
- **Circular-dependency (9.0):** static import/declaration graphs only; a runtime call-graph is out of scope.
- **Security (9.2):** HS256 symmetric JWT (no asymmetric rotation), no automated DAST/pentest.
- **Microservices (9.4):** unified DB schema with cross-context FKs (Database-per-context deferred, no driver).
- **GraalVM (9.2):** native API smoke is still a probed subset of routes.

## References

[Architecture](Architecture) · [Architecture Fitness Functions](Architecture-Fitness-Functions) · ADR-0023 · ADR-0027 · ADR-0038
