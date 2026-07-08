# Architecture Fitness Functions (Konsist)

> Decision: [ADR-0026](https://github.com/agnaldo4j/kanban-vision-api-kt/blob/main/adr/ADR-0026-fitness-functions-konsist.md).

The hexagonal-architecture invariants are **executable tests** (Konsist 0.17.3 + JUnit 5) in the test-only `architecture/` module. They run inside `testAll`, so a structural violation **fails CI** — it no longer depends on human review.

---

## The four test classes

`architecture/src/test/kotlin/com/kanbanvision/architecture/`:

### `HexagonalArchitectureTest` — the Dependency Rule
Four `Layer`s (`Domain`, `UseCases`, `Persistence`, `HttpApi`) with:
- `domain` depends on nothing.
- `usecases` depends only on `domain`.
- `persistence` depends only on `domain` + `usecases`.
- `httpApi` is outermost (may depend on all inner layers; nothing depends on it).

The single dependency direction also guarantees **no cross-layer cycles**. The `http_api → sql_persistence` edge is allowed only for DI wiring in `AppModule` (see ConventionsTest).

### `DomainPurityTest` — domain stays pure
`domain/src/main` imports none of: `io.ktor.`, `org.koin.`, `org.jetbrains.exposed.`, `java.sql.`, `javax.`, `jakarta.`, `org.slf4j.`, `kotlinx.serialization.`, `com.zaxxer.`, `org.flywaydb.`, `io.micrometer.` (Arrow-kt is allowed as pure FP).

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
- **Build-cache correctness (ADR-0026 requirement)** — the scanned `src/main` dirs are declared as `inputs` of the `test` task in `architecture/build.gradle.kts`. Without this, a PR touching only `domain/` would reuse a stale-green cached result.
- **JUnit Platform** — Konsist needs Platform 1.x; an explicit `junit-platform-launcher` aligns the classpath.

## Adding a rule

1. Write the test in `architecture/src/test/kotlin/...` (new file if a suite passes ~200 lines — Detekt `LargeClass`).
2. **Mandatory negative sanity check** — sabotage the rule locally and confirm the test FAILS before trusting it. Revert.
3. Rules start from the real state of the code — a fitness function must not be born red; if current code violates the desired rule, fix the code first.
4. Changing layers/structure requires a new ADR (ADR-0026 covers the mechanism, not the rule set).

## References

[Konsist docs](https://docs.konsist.lemonappdev.com/) · [Architecture](Architecture) · ADR-0026 · ADR-0028
