# Architecture Fitness Functions (Konsist + JUnit)

> Decision: [ADR-0026](https://github.com/agnaldo4j/kanban-vision-api-kt/blob/main/adr/ADR-0026-fitness-functions-konsist.md).

The hexagonal-architecture invariants are **executable tests** (Konsist 0.17.3 + JUnit 5) in the test-only `architecture/` module. They run inside `testAll`, so a structural violation **fails CI** — it no longer depends on human review.

---

## The twelve suites (35 fitness tests)

`architecture/src/test/kotlin/com/kanbanvision/architecture/`:

### `HexagonalArchitectureTest` — the Dependency Rule
Four `Layer`s (`Domain`, `UseCases`, `Persistence`, `HttpApi`) with:
- `domain` depends on nothing (the `Domain` layer spans all three domain modules via the `com.kanbanvision.domain..` package glob).
- `usecases` depends only on `domain`.
- `persistence` depends only on `domain` + `usecases`.
- `httpApi` is outermost (may depend on all inner layers; nothing depends on it).

The single dependency direction also guarantees **no cross-layer cycles**. The `http_api → sql_persistence` edge is allowed only for DI wiring in `AppModule` (see ConventionsTest).

### `ProjectDependencyGraphTest` — the domain module graph (ADR-0038)
Asserts the Gradle **`project`-dependency** graph `domain-simulation → domain-kanban → domain-common` — no inversion, and `domain-common` declares no domain-module dep. `HexagonalArchitectureTest` can't see this: it checks package/source imports, but `implementation` scope only limits *transitive exposure* — it wouldn't stop `domain-kanban implementation(project(":domain-simulation"))`. Konsist has no API for `project` deps, so this test **parses the `build.gradle.kts`** (tolerant to multiline / `project(path = …)` forms; comment-stripped).

### `ContextBoundaryTest` — Kanban Management BC ↛ Simulation BC
The Kanban Management packages (`model.kanban`, `model.organization`) must not import or reference the Simulation packages (`model.simulation`, `domain.simulation`) — the customer-supplier edge is one-way. Module-agnostic: scopes all production and filters by package, so it survived the module extraction.

### `PackageCycleTest` — whole-graph package acyclicity
Builds the import→package graph across every production module and DFS-detects cycles (Konsist has no cycle primitive). Package granularity (GAP-BN).

### `ClassCycleTest` (+ `ClassGraphTest`, `CycleDetectionTest`) — intra-package class cycles (GAP-CO/CV)
`PackageCycleTest` sees cycles *between* packages (import graph), but two classes in the **same** package reference each other by simple name with no import. `ClassCycleTest` builds the class↔class **composition** graph (edge = a class's property type or supertype, generics unwrapped) per package, with **homonym-safe FQN node identity** (`pkg.Outer.Nested`, so homonymous nested types / `companion object` don't collapse), and DFS-detects a cycle. `ClassGraphTest` is the positive-fixture suite for that graph pipeline; `CycleDetectionTest` is the anti-vacuity guard for the shared `findCycle` DFS. The skill `/circular-dependency-control` ranks intra-package class cycles as the highest-severity case (recursive init → `StackOverflowError`).

### `DiWiringCycleTest` — constructor-injection (Koin DI) cycles (GAP-DD)
Closes the one high-severity cycle class the graphs above still miss: a **constructor-injection** cycle (`A(B)` + `B(A)`) is assembled in `AppModule`, crossing packages/modules and resolved by *type* (`get()`), so neither the import graph nor the intra-package composition graph sees it — yet it `StackOverflowError`s the Koin wiring. This suite parses `AppModule`'s `single { … }` bindings into a **port→impl** map, reads each component's primary-constructor parameter types (Konsist), builds the `impl → injected-impl` graph and runs the same `findCycle` DFS. Green today (use case → port → adapter is a DAG) — its value is a **regression guard**, like `ProjectDependencyGraphTest`. The pure parser/graph (`KoinBindings.kt`) has its own fixtures; the real gate carries an anchor-set sanity assertion so it can never pass vacuously.

### `ContractPackageTest` — module-private `*.internal` packages
Any package whose path contains an `internal` segment is private to its owning module; no other module may import or fully-qualify it — the cheap JPMS-`exports` equivalent (ADR-0033). Only `di/AppModule.kt` is exempt.

### `DomainPurityTest` — domain stays pure
The three domain modules import none of: `io.ktor.`, `org.koin.`, `org.jetbrains.exposed.`, `java.sql.`, `javax.`, `jakarta.`, `org.slf4j.`, `kotlinx.serialization.`, `com.zaxxer.`, `org.flywaydb.`, `io.micrometer.` (Arrow-kt is allowed as pure FP). Module-agnostic: scopes all production and filters to `com.kanbanvision.domain` so it covers `domain-common`/`domain-kanban`/`domain-simulation`.

### `PortsPlacementTest` — ports vs adapters
- Every `interface *Repository` lives in `com.kanbanvision.usecases.repositories` (ports **never** in `domain`).
- Every `class *Repository` lives in `com.kanbanvision.persistence.repositories`.
- Every `*Repository` implementation implements a **real** port from `usecases.repositories` (a similar name is not enough).

### `ConventionsTest` — project conventions (incl. the Jdbc rule, migrated from Detekt per ADR-0028)
- Concrete `Jdbc*` / `Exposed*` repositories may be imported only in `di/AppModule.kt`.
- Files in `httpapi.routes` may not import `com.kanbanvision.persistence`.
- Every `*UseCase` exposes `execute` returning `Either<…>`.
- Classes under `..commands` end in `Command`; under `..queries` end in `Query`.
- Test functions use descriptive backtick names.

> Detekt's `ForbiddenImport` now covers only **security** imports (`ObjectInputStream`, `MessageDigest` — ADR-0028); the "Jdbc-only-in-AppModule" rule moved to Konsist here because a rule-level Detekt `excludes` would also exempt AppModule from the security rules.

---

## Running

```bash
./gradlew :architecture:test    # just the fitness functions (~3s)
./gradlew testAll               # includes :architecture:check
```

Each PR gets an **Architecture Fitness Report** comment with the rule-by-rule table (posted even when the gate breaks).

## Implementation details that matter

- **Scoped by sources, not classpath** — `Konsist.scopeFromProduction()` scans every module's `src/main` by path, so `architecture/` needs no project dependencies. `assertTrue` throws on an empty list: an empty scope never passes silently.
- **Build-cache correctness (ADR-0026 requirement)** — the scanned `src/main` dirs (and, for `ProjectDependencyGraphTest`, each module's `build.gradle.kts` + a `rootDir` system property) are declared as `inputs` of the `test` task in `architecture/build.gradle.kts`. Without this, a PR touching only one domain module would reuse a stale-green cached result.
- **JUnit Platform** — Konsist needs Platform 1.x; an explicit `junit-platform-launcher` aligns the classpath.

## Adding a rule

1. Write the test in `architecture/src/test/kotlin/...` (new file if a suite passes ~200 lines — Detekt `LargeClass`).
2. **Mandatory negative sanity check** — sabotage the rule locally and confirm the test FAILS before trusting it. Revert.
3. Rules start from the real state of the code — a fitness function must not be born red; if current code violates the desired rule, fix the code first.
4. Changing layers/structure requires a new ADR (ADR-0026 covers the mechanism, not the rule set).

## References

[Konsist docs](https://docs.konsist.lemonappdev.com/) · [Architecture](Architecture) · ADR-0026 · ADR-0028
