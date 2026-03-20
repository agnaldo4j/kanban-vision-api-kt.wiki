# Development Guide

## Prerequisites

| Tool | Version | Notes |
|---|---|---|
| Java | 21 (Temurin) | Required by Gradle 8.13 |
| Docker | 20+ | Required for local full stack |
| Gradle | Wrapper (`./gradlew`) | Do not rely on global Gradle |

---

## Local Setup

### 1. Configure Java 21

```bash
export JAVA_HOME=$(/usr/libexec/java_home -v 21)
export ORG_GRADLE_PROJECT_org_gradle_java_home="$JAVA_HOME"
```

### 2. Run full stack

```bash
# API + PostgreSQL + Tempo + Prometheus + Grafana
GRAFANA_ADMIN_PASSWORD=admin docker compose up --build

# Enable dev auth endpoint (/auth/token)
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
| Tempo API | http://localhost:3200 |

### 3. Run API without Docker

```bash
JWT_DEV_MODE=true ./gradlew :http_api:run
```

Requires a running PostgreSQL and proper `DATABASE_*` env vars.

---

## Build and Test Commands

```bash
./gradlew testAll
./gradlew :domain:test
./gradlew :usecases:test
./gradlew :sql_persistence:test
./gradlew :http_api:test
./gradlew :http_api:buildFatJar
./gradlew ktlintFormat
```

---

## Testing Strategy

| Layer | Approach |
|---|---|
| `domain` | Unit tests (pure Kotlin) |
| `usecases` | Unit tests with mocked ports |
| `sql_persistence` | Integration tests with Embedded PostgreSQL |
| `http_api` | Ktor `testApplication` with Koin wiring |

Quality gate:

- JaCoCo minimum coverage: **95% per module**.
- `testAll` must be green before opening PR.

---

## Quality Gates

Enforced by CI and `./gradlew testAll`:

- Detekt (`warningsAsErrors=true`)
- KtLint
- JaCoCo coverage verification
- Module tests + integration tests

Do not lower thresholds to pass PRs.

---

## Common Pitfalls

### Column vs Step naming (transitional)

The project keeps compatibility contracts (`ColumnRepository`, `columnId`) while domain/persistence already use `Step` and `step_id` internally.

### Board hydration in use cases

`BoardRepository.findById()` returns board without loaded step cards.
Use cases must fetch steps/cards and hydrate before aggregate operations that rely on list state.

### Simulation context consistency

`RunDayUseCase` validates `SimulationState.context` against `Scenario` (`organizationId`/`boardId`) and assignment integrity:
- `workerAssignments` must reference known workers/steps in context.
- assigned `Step` must belong to the same `boardId` in context.
- assigned `Worker` must have the `Step.requiredAbility`.

If state JSON is manually changed or corrupted, `run day` returns validation error.

### Simulation determinism

`SimulationEngine.runDay` remains deterministic for same inputs:
- auto-advance ordering is seed-based.
- assigned-worker daily capacities are generated from a stable seed derived from simulation seed + day + workerId + stepId.

### JWT dev endpoint missing

`POST /auth/token` is available only with `JWT_DEV_MODE=true`.

### Java version mismatch

Build issues often come from running Gradle with Java != 21.

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| Auth always returns 401 | Invalid/missing JWT | Use dev token in local mode or valid production token |
| `/health/ready` returns 503 | DB unavailable | Verify `DATABASE_URL`, `DATABASE_USER`, `DATABASE_PASSWORD` |
| KtLint failures | Formatting drift | Run `./gradlew ktlintFormat` |
| Coverage gate fails | Missing tests | Add tests; do not lower thresholds |
