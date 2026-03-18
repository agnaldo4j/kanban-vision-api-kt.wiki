# Development Guide

## Prerequisites

| Tool | Version | Notes |
|---|---|---|
| Java | 21 (Temurin) | Gradle 8.13 is incompatible with JDK > 21 |
| Docker | 20+ | Required for docker compose stack |
| Gradle | 8.13 (wrapper) | Use `./gradlew` — never install globally |

---

## Local Setup

### 1 — Configure Java 21

```bash
# macOS — find installed JDK 21
export JAVA_HOME=$(/usr/libexec/java_home -v 21)

# Set for Gradle (no file changes required)
export ORG_GRADLE_PROJECT_org_gradle_java_home="$JAVA_HOME"

# Or pin permanently in gradle.properties (local override):
# org.gradle.java.home=/path/to/jdk21
```

### 2 — Run the full stack

```bash
# API + PostgreSQL + Prometheus + Grafana
GRAFANA_ADMIN_PASSWORD=admin docker compose up --build

# With JWT dev endpoint enabled (POST /auth/token)
JWT_DEV_MODE=true GRAFANA_ADMIN_PASSWORD=admin docker compose up --build
```

Services:

| Service | URL |
|---|---|
| API | http://localhost:8080 |
| Swagger UI | http://localhost:8080/swagger |
| Metrics | http://localhost:8080/metrics |
| Prometheus | http://localhost:9090 |
| Grafana | http://localhost:3000 |

### 3 — Run without Docker (Gradle only)

```bash
# Needs a running PostgreSQL instance — connection via env vars
JWT_DEV_MODE=true ./gradlew :http_api:run
```

---

## Build Commands

```bash
./gradlew testAll                              # all tests + quality gates (use before every PR)
./gradlew :domain:test                         # single module
./gradlew :domain:test --tests "*.BoardTest"   # single class
./gradlew :http_api:buildFatJar               # build fat JAR
./gradlew ktlintFormat                         # auto-fix formatting (run before git add)
```

---

## Testing

### Test structure

| Layer | Approach | Dependencies |
|---|---|---|
| Domain | Pure unit tests | None |
| Use cases | MockK to isolate repositories | `kotlinx-coroutines-test` (`runTest`) |
| Persistence | Integration with Embedded PostgreSQL (zonky) | Real DB — never mock |
| Routes | `testApplication` (Ktor) + Koin with mocked repos | MockK |

### Given-When-Then pattern

Every test must cover the happy path **and** at least one error path:

```kotlin
@Test
fun `execute saves entity and returns its id`() = runTest { ... }      // happy path

@Test
fun `execute returns ValidationError when name is blank`() = runTest { ... }  // error path
```

### Coverage

JaCoCo gate: **≥ 95% instruction coverage per module**. Build fails if not met. Never lower the threshold — write the missing test.

---

## Quality Gates

All gates run via `./gradlew testAll`. **Never edit** quality config files — fix the code.

| Tool | Config | Threshold |
|---|---|---|
| Detekt 1.23.7 | `config/detekt/detekt.yml` | `warningsAsErrors = true`, cyclomatic complexity ≤ 10, max 200 lines/class |
| KtLint 1.5.0 | Kotlin official style | `./gradlew ktlintFormat` auto-fixes |
| JaCoCo | per-module | ≥ 95% instruction coverage |

**`@Suppress` rules**: only with a comment explaining why — no justification = PR rejected.

---

## Known Pitfalls

### MockK + `@JvmInline value class`
`any()` typed matcher (e.g., `any<ScenarioId>()`) may fail at runtime. Use specific values or untyped `any()`.

### `raise()` inside `either {}`
`raise()` is a member of `Raise<E>` — available implicitly inside the DSL. Do **not** `import arrow.core.raise.raise`.

### Board aggregate hydration
`JdbcBoardRepository.findById()` returns `Board(columns = emptyList())`. Use cases must load existing columns/cards and build a hydrated board before calling `board.addColumn()` / `board.addCard()`.

### JWT_DEV_MODE
`POST /auth/token` is only mounted when `JWT_DEV_MODE=true`. Never set in production.

### Koin DI in route tests
Both `CreateColumnUseCase` and `CreateCardUseCase` require `BoardRepository` — update the Koin module in every route test that creates boards.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `Gradle JVM incompatible` | JDK > 21 active | Pin JAVA_HOME to JDK 21 |
| `Flyway checksum mismatch` | Edited an existing migration | Never edit migrations — create a new `V{N}__*.sql` |
| `MockK any() fails for inline class` | Typed matcher on `@JvmInline` | Use untyped `any()` or a specific value |
| `KtLint: unexpected indent` | Tabs vs spaces | Run `./gradlew ktlintFormat` |
| Port 5432 already in use | Local Postgres running | `brew services stop postgresql` or change docker port |
