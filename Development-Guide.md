# Development Guide

Everything to build, run and test locally. Dev and tests run on the **JVM**; the production image is a **GraalVM Native Image** (see [JVM](JVM) and [GraalVM](GraalVM)).

## Prerequisites

| Tool | Version | Notes |
|---|---|---|
| Java | 25 LTS (Temurin via SDKMAN) | **Single JDK** for daemon, toolchain and runtime (ADR-0024) — `sdk env` reads `.sdkmanrc` |
| Kotlin | 2.4.10 | Via the Gradle wrapper — do not install separately |
| Docker | 20+ | Full local stack (VM ≥ 10 GB if you build the native image) |
| Gradle | 9.6.1 (`./gradlew`) | Do not use a global Gradle |
| k6 | 2.x (`brew install k6`) | Optional — load tests ([Performance Load Testing](Performance-Load-Testing)) |

> **One Java 25 everywhere** since ADR-0024: Detekt 2.x removed the old constraint that forced a Java 21 daemon. On macOS don't use `/usr/libexec/java_home` — the JDK 25 lives in SDKMAN, not the JVM registry. Configuration cache is on (`org.gradle.configuration-cache=true`).

---

## Local setup

### 1. Select Java 25

```bash
sdk env        # reads .sdkmanrc → java=25.0.3-tem
java -version  # should show 25.x
```

### 2. Full stack (recommended)

```bash
# API + PostgreSQL + Tempo + Prometheus + Grafana
GRAFANA_ADMIN_PASSWORD=admin docker compose up --build

# With dev auth enabled (POST /auth/token)
JWT_DEV_MODE=true GRAFANA_ADMIN_PASSWORD=admin docker compose up --build
```

| Service | URL |
|---|---|
| API | http://localhost:8080 |
| Swagger UI | http://localhost:8080/swagger |
| Metrics | http://localhost:8080/metrics |
| Prometheus | http://localhost:9090 |
| Grafana | http://localhost:3000 |
| Tempo API | http://localhost:3200 |

> `--build` compiles the **Native Image** (several minutes, Docker VM ≥ 10 GB). For a fast inner loop, use the JVM path below.

```mermaid
flowchart LR
    dev(["docker compose up --build"]) --> app["app :8080<br/>native image"]
    dev --> pg[("postgres :5432")]
    dev --> prom["prometheus :9090"]
    dev --> graf["grafana :3000"]
    dev --> tempo["tempo :3200"]
    app --> pg
    app -->|/metrics| prom
    prom --> graf
    jvm(["gradlew :http_api:run<br/>fast JVM loop"]) -.->|"needs a reachable"| pg
    classDef fast fill:#fef9c3,stroke:#ca8a04
    class jvm fast
```

### 3. Fast JVM inner loop (no native build)

The app runs Flyway migrations and opens a HikariCP pool at startup, so it **needs a reachable PostgreSQL** even without Docker for the app itself. Start only the database, then run on the JVM:

```bash
GRAFANA_ADMIN_PASSWORD=admin docker compose up -d postgres
JWT_DEV_MODE=true ./gradlew :http_api:run   # connects to localhost:5432; override via DATABASE_URL
```

`./gradlew :http_api:buildFatJar` produces a runnable JAR (`kanban-vision-api.jar`) if you prefer.

---

## Build & test

```bash
./gradlew testAll                                # all tests + quality gates (Detekt, KtLint, JaCoCo, Konsist)
./gradlew :domain-simulation:test                # a single module
./gradlew :domain-kanban:test --tests "*.BoardTest"   # a single class
./gradlew ktlintFormat                           # auto-fix formatting
./gradlew :http_api:buildFatJar                  # fat JAR (JVM)

# Architecture fitness (Konsist — also runs inside testAll)
./gradlew :architecture:test                     # ADR-0026

# Mutation testing (opt-in locally; mandatory in CI)
./gradlew pitestAll                              # domain-common 90 · domain-kanban 78 · domain-simulation 73 · usecases 55 · sql_persistence 65 · http_api 45
# Reports: <module>/build/reports/pitest/index.html

# Supply chain (SBOM + SCA — see Security-Supply-Chain)
./gradlew cyclonedxBom
osv-scanner --config=osv-scanner.toml --sbom=build/reports/cyclonedx/bom.json
```

---

## Testing strategy

| Module | Approach | ~Tests |
|---|---|---|
| `domain-common` · `domain-kanban` · `domain-simulation` | Pure unit + **Kotest property-based** (no mocks, no framework) | 212 |
| `usecases` | MockK-isolated ports + `runTest` | 70 |
| `sql_persistence` | Integration with embedded PostgreSQL (zonky) — never mock the DB | 60 |
| `http_api` | Ktor `testApplication` + Koin + Pact consumer/provider | 182 |
| `architecture` | Konsist + JUnit fitness functions | 19 |

**~540 tests total.** Quality gate: **JaCoCo ≥ 98% per module** (ADR-0029). Never lower a threshold to pass a PR.

### Property-based testing (Kotest 6.2.1)

Ten `*PropertyTest.kt` files validate invariants with randomized inputs via `forAll`/`checkAll` inside JUnit 5, wrapped in `runBlocking`:

```kotlin
@Test
fun `Board addStep always rejects duplicate step names`() {
    runBlocking {
        forAll(ARB_NON_BLANK) { name ->
            val board = Board.create("Board").addStep(name, AbilityName.DEVELOPER)
            runCatching { board.addStep(name, AbilityName.DEVELOPER) }.isFailure
        }
    }
}
```

> **Block body, not expression body.** `forAll`/`checkAll` return `PropertyContext`, not `Unit`; an expression body hides the test from JUnit 5.

> **Kotest 6 pitfall:** `Arb.double(min, max)` includes `NaN` in its edge cases even with a range. If the value feeds a `require(x >= 0)`, use `Arb.numericDouble(min, max)` (no NaN/±Inf).

---

## Quality gates

Run by CI and by `./gradlew testAll`:

- **Detekt** (`warningsAsErrors=true`) — zero violations
- **KtLint** — zero formatting errors (`./gradlew ktlintFormat` fixes)
- **JaCoCo** — ≥ 98% instruction coverage per module (ADR-0029)
- **Konsist** — architecture fitness functions (ADR-0026)
- **PITest** — mutation gates per module (all 6 product modules mandatory in CI via `pitestAll`)

Quality thresholds and config files (`detekt.yml`, `.editorconfig`, convention plugin) are **never edited** to pass — fix the code.

---

## Common pitfalls

**Board management is not wired** — after GAP-BF there is no `Board`/`Step`/`Card` repository or use case. The `Board` aggregate still exists and its invariants are exercised by domain tests, but there is no `BoardRepository.findById()` today. If Board persistence is added, load steps/cards and hydrate (`board.copy(steps = …)`) before calling the aggregate methods.

**`raise()` inside `either {}`** — it's a member of `Raise<E>`, available implicitly in the DSL. Do **not** `import arrow.core.raise.raise` (not a top-level function).

**JWT dev endpoint** — `POST /auth/token` exists only with `JWT_DEV_MODE=true`. Never in production.

**Simulation determinism** — `SimulationEngine.runDay` is deterministic: auto-advance ordering is seed-based, per-worker daily capacities derive from a stable seed (`simulationSeed + day + workerId + stepId`); same state + decisions + seed ⇒ identical output.

**Java version** — daemon, toolchain and runtime share **one JDK 25** (ADR-0024). Run `sdk env` at the repo root.

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `401 Unauthorized` | JWT missing/invalid | Use a dev token (`JWT_DEV_MODE=true`) or a valid prod token |
| `/health/ready` → `503` | DB unreachable / circuit breaker open | Check `DATABASE_URL`/`DATABASE_USER`/`DATABASE_PASSWORD` and that PostgreSQL is up |
| `:http_api:run` fails at startup | No PostgreSQL on `localhost:5432` | `docker compose up -d postgres` first (see §3) |
| KtLint failures | Formatting drift | `./gradlew ktlintFormat` |
| Coverage gate fails | Insufficient tests | Add tests — never lower the threshold |
| Gradle build fails | Daemon JVM ≠ 25 | `sdk env` at the repo root |
| Native Docker build OOMs | Docker VM < ~10 GB | Raise the VM memory or use the JVM path for dev |

---

## References

[JVM](JVM) · [GraalVM](GraalVM) · [Quality Analysis](Quality-Analysis) · [Architecture Fitness Functions](Architecture-Fitness-Functions) · [Performance Load Testing](Performance-Load-Testing)
