# Operations

How the service is packaged, deployed and operated. The production artifact is a **GraalVM Native Image** (ADR-0032); dev and tests run on the JVM (see [JVM](JVM) and [GraalVM](GraalVM)).

---

## Docker

### Run the local stack

```bash
# API + PostgreSQL + Tempo + Prometheus + Grafana
GRAFANA_ADMIN_PASSWORD=admin docker compose up --build

# With dev auth enabled (POST /auth/token)
JWT_DEV_MODE=true GRAFANA_ADMIN_PASSWORD=admin docker compose up --build
```

> `--build` compiles the **Native Image** — the first build takes several minutes and needs a Docker VM with **≥ 10 GB RAM** (native-image needs ~7 GB). For a fast JVM inner loop see the [Development Guide](Development-Guide).

`docker-compose.yml` services: `app` (built from the Dockerfile, port 8080, healthcheck `wget /health/live`), `postgres` (`postgres:16-alpine`), `tempo` (`grafana/tempo:2.4.1`), `prometheus` (`prom/prometheus:v2.54.1`), `grafana` (`grafana/grafana:11.3.0`).

### The Dockerfile — native, multi-stage

| Stage | Base image | What it does |
|---|---|---|
| `build` | `container-registry.oracle.com/graalvm/native-image:25` | `./gradlew :http_api:nativeCompile :http_api:nativeMigrationCompile` — compiles **two** native binaries |
| `runtime` | `container-registry.oracle.com/os/oraclelinux:9-slim` | non-root `appuser` (uid/gid 1000), copies both binaries + SQL migrations as files |

Key details:
- **Two binaries**: `kanban-vision-api` (the app) and `kanban-vision-migrate` (the Flyway migration runner — the k8s Job below).
- `ENV FLYWAY_LOCATIONS=filesystem:/app/db/migration` — Flyway's classpath scanner cannot read the `resource:` protocol from a native binary, so migrations are copied as files and read from the filesystem.
- `ENTRYPOINT ["/app/kanban-vision-api", "-Djava.io.tmpdir=/tmp", "-Dio.ktor.internal.disable.sfg=true"]` — the `disable.sfg` flag mitigates a native-only OTel context leak (GAP-BC; see [Observability](Observability)).
- Result: **326 MB** image, **0.12 s** startup, ~**74 MiB** RSS (vs. 820 MB / 1.08 s / 355 MiB for the old fat JAR). Full numbers in [Performance Load Testing](Performance-Load-Testing).

> The JVM path is still fully supported for dev/test: `./gradlew :http_api:buildFatJar` produces a runnable JAR. Only the container image is native.

---

## Container registry

Published to `ghcr.io/agnaldo4j/kanban-vision-api-kt`.

| CI trigger | Tags |
|---|---|
| Pull request | Build only (no push) — Dockerfile validated + smoke test |
| Push to `main` | `sha-<short>` + `latest` |
| Tag `v*.*.*` | `sha-<short>` + `v<version>` + `latest` |

---

## Kubernetes

Manifests in `k8s/`, assembled by `kustomization.yaml` (`secretGenerator` from `secrets.env`, image `newTag`):

| File | Purpose |
|---|---|
| `00-namespace.yml` | Namespace `kanban-vision` |
| `01-configmap.yml` | Non-secret config (see env vars below) |
| `03-deployment.yml` | App Deployment — 2 replicas, RollingUpdate `maxSurge 1 / maxUnavailable 0` |
| `04-service.yml` | ClusterIP (port 80 → http) |
| `05-ingress.yml` | nginx Ingress (`kanban-vision.local`) |
| `06-hpa.yml` | HPA — min 2 / max 10, CPU 70% + memory 80% |
| `07-pdb.yml` | PodDisruptionBudget `minAvailable: 1` |
| `09-migration-job.yml` | Migration Job (ADR-0013) — runs the native migration binary |
| `10-prometheus.yml` | **Prometheus** Deployment + Service + ServiceAccount/ClusterRole (`nodes/proxy`) — ADR-0043 |
| `11-prometheus-rules.yml` | Alert rules ConfigMap (container rules scoped to `namespace="kanban-vision"`) |
| `12-prometheus-config.yml` | Scrape ConfigMap — `kubernetes_sd_configs` (pod annotations + kubelet cAdvisor) |
| `13-alertmanager.yml` | **Alertmanager** + a reachable in-cluster `alert-sink` |
| `14-grafana.yml` | **Grafana** Deployment + Service (Prometheus datasource + dashboard) |

> The whole observability stack now ships **in-cluster** (ADR-0043 / GAP-CB), no Operator/CRD — the pod scrape
> annotations finally have a collector. Reused configs are kept as **local copies** in `k8s/` (`alertmanager.yml`,
> `grafana-datasource-prometheus.yml`, `grafana-dashboard-provider.yml`, `grafana-dashboard.json`) so
> `kubectl apply -k k8s/` works under default kustomize restrictions.

### Topology

```mermaid
flowchart TB
    ing["Ingress (nginx)<br/>kanban-vision.local"] --> svc["Service<br/>ClusterIP :80"]
    svc --> dep["Deployment<br/>kanban-vision-api ×2"]
    hpa["HPA 2–10<br/>CPU 70% · mem 80%"] -.->|scales| dep
    pdb["PDB<br/>minAvailable 1"] -.->|guards| dep
    cm["ConfigMap"] --> dep
    sec["Secret"] --> dep
    job["Migration Job<br/>kanban-vision-migrate"] -->|"Flyway (runs first)"| pg[("PostgreSQL")]
    dep -->|"FLYWAY_ENABLED=false"| pg
    classDef ext fill:#f3f4f6,stroke:#6b7280
    class pg ext
```

### Hardened Deployment

- `securityContext`: `runAsNonRoot`, `runAsUser/fsGroup 1000`, `readOnlyRootFilesystem: true`, `capabilities: drop [ALL]`, writable `/tmp` `emptyDir`.
- Resources: requests `100m / 256Mi`, limits `500m / 512Mi` (comfortable now that the native binary boots at ~74 MiB).
- Probes: `startupProbe` `/health/live` (failureThreshold 12 × 5 s), `livenessProbe` `/health/live`, `readinessProbe` `/health/ready` (503 without restart if the DB/circuit-breaker is not ready).
- Prometheus scrape annotations on `/metrics`.

### Migration Job (ADR-0013)

`kanban-migration` runs `["/app/kanban-vision-migrate", "-Djava.io.tmpdir=/tmp"]` — the **dedicated native binary** (the native image has no `java`, so the previous `java -cp app.jar MigrationMainKt` no longer applies). `backoffLimit 3`, `ttlSecondsAfterFinished 300`. App pods run with **`FLYWAY_ENABLED=false`** — migrations are owned by the Job, not by the pods.

> **Two-phase rollout for column-type changes** (e.g. TEXT → JSONB): run the Job first (`kubectl wait --for=condition=complete`), then roll out the new pods. The Flyway lock only serializes replicas; it does not stop old pods writing to an incompatible schema.

### Deploy

```bash
cp k8s/secrets.env.example k8s/secrets.env   # fill DB + JWT secrets (do not commit)
kubectl apply -k k8s/
kubectl -n kanban-vision wait --for=condition=complete job/kanban-migration   # if migrating
kubectl -n kanban-vision rollout status deployment/kanban-vision-api
```

---

## CI/CD (GitHub Actions)

Workflow `.github/workflows/ci.yml` — **six jobs**, all on Java 25 Temurin. Three are **blocking** gates (`quality`, `supply-chain`, `config-lint`), two are **non-blocking** PR signals (`pr-size`, `flow-metrics`), and `build` runs after the blocking gates pass.

```mermaid
flowchart TB
    PR["Pull Request / push to main"] --> Q & SC & CL & PS & FM
    Q["quality<br/>testAll + pitestAll<br/>(blocking)"]:::block
    SC["supply-chain<br/>SBOM + osv-scanner<br/>(blocking)"]:::block
    CL["config-lint<br/>amtool/promtool over<br/>observability + k8s copies<br/>(blocking)"]:::block
    PS["pr-size<br/>≤400-line warn<br/>(non-blocking)"]:::soft
    FM["flow-metrics<br/>cycle/lead/WIP<br/>(non-blocking)"]:::soft
    Q --> B
    SC --> B
    B["build<br/>image + smoke test<br/>needs quality + supply-chain"]:::block
    B -->|"main / tag"| GHCR[("ghcr.io push")]
    classDef block fill:#dcfce7,stroke:#16a34a
    classDef soft fill:#fef9c3,stroke:#ca8a04
```

### Job `quality`

```mermaid
flowchart LR
    Push[Push / PR] --> Setup[Setup Java 25]
    Setup --> Test[./gradlew testAll\nDetekt 2 + KtLint + JaCoCo 98% + tests + Konsist]
    Test --> Pit[./gradlew pitestAll\nPITest domain-common/kanban/simulation · usecases · sql · http]
    Pit --> Comment[PR comments\nDetekt · JaCoCo · PITest · Konsist]
    Comment --> Codecov[Upload Codecov]
```

### Job `supply-chain` (ADR-0025)

Parallel to `quality` — `./gradlew cyclonedxBom` (SBOM over `runtimeClasspath` **+ `migrationRuntime`**, so the migration binary's classpath is scanned too — GAP-DA) → `osv-scanner` against OSV.dev (**blocking gate**; exceptions only in `osv-scanner.toml`, currently **0**) → PR comment. See [Security Supply Chain](Security-Supply-Chain).

### Job `config-lint` (GAP-CY / GAP-DB, blocking)

Parallel to `quality` — semantically validates the observability configs (the class of bug a plain YAML parser misses): `amtool check-config` + `promtool check config`/`check rules` over `observability/*.yml` **and** the k8s copies (`k8s/alertmanager.yml` + the rules/scrape ConfigMap payloads extracted by `scripts/extract-k8s-observability-payloads.py`), a k8s inhibit-scope invariant (`scripts/assert-k8s-observability-invariants.py`) and a Grafana-yml drift-guard. Tool versions are pinned from `docker-compose.yml`.

### Job `build`

Runs after the gates pass. On PRs it builds the image with `load: true` and runs a **smoke test** — against an ephemeral `postgres:16-alpine` it first **boots the native `kanban-vision-migrate` binary** (applying the migrations, exercising Flyway/native-path reachability — GAP-DA), then starts the app container and requires `/health/ready` (`OTEL_*=none`). On `main`/tags it pushes to GHCR.

### Job `pr-size` (GAP-BH, non-blocking)

Counts changed lines (`additions + deletions`) via the GitHub API, excluding generated GraalVM reachability metadata, and posts a **PR Size Report** comment warning when a PR exceeds the 400-line heuristic. Never fails the build.

### Job `flow-metrics` (GAP-BI, non-blocking)

Runs `scripts/flow-metrics.sh` (PR cycle time / lead time / cadence / size distribution / board WIP) and posts a rolling **Flow Metrics Report** comment. Never fails the build. Board WIP needs a PAT with `read:project` in the `FLOW_PROJECT_TOKEN` secret; otherwise that line reads "unavailable".

### Load Test (manual)

`.github/workflows/load-test.yml` — `workflow_dispatch` only, **never a PR gate**. Boots the compose stack, seeds the test org, runs k6, uploads `k6-summary.json` (30 days). See [Performance Load Testing](Performance-Load-Testing).

---

## Environment variables

Read via Ktor HOCON `application.conf` (`${?VAR}` overrides) and `System.getenv` in code.

| Variable | Required | Description |
|---|---|---|
| `PORT` | No | HTTP port (default 8080) |
| `DATABASE_URL` | Yes | PostgreSQL JDBC URL |
| `DATABASE_USER` / `DATABASE_PASSWORD` | Yes | DB credentials |
| `JWT_SECRET` | Yes | HMAC256 signing secret |
| `JWT_ISSUER` / `JWT_AUDIENCE` / `JWT_TTL_MS` | No | JWT claims / TTL |
| `JWT_DEV_MODE` | No | `true` mounts `POST /auth/token` (never in prod) |
| `FLYWAY_ENABLED` | No | `false` disables app-side migrations (k8s: Job owns them) |
| `FLYWAY_LOCATIONS` | No | `filesystem:/app/db/migration` in the native image |
| `LOG_FORMAT` | No | `json` for production; text otherwise |
| `CORS_ALLOWED_ORIGINS` | No | Comma-separated origins; empty = none |
| `MAX_REQUEST_BODY_SIZE` | No | Max request body in bytes (default 1 MB) |
| `OTEL_TRACES_EXPORTER` | No | `otlp` enables traces; unset/`none` = zero cost (default in k8s) |
| `OTEL_EXPORTER_OTLP_ENDPOINT` / `_PROTOCOL` | No | e.g. `http://tempo:4317` / `grpc` |
| `OTEL_SERVICE_NAME` / `OTEL_RESOURCE_ATTRIBUTES` | No | Resource identity |
| `OTEL_METRICS_EXPORTER` / `OTEL_LOGS_EXPORTER` | No | Kept `none` (metrics via Micrometer, logs via SLF4J) |
| `GRAFANA_ADMIN_USER` / `GRAFANA_ADMIN_PASSWORD` | compose | Grafana admin (compose only) |

> There is **no `ENABLE_SWAGGER` variable** — Swagger UI (`/swagger`, `/api.json`) is served unconditionally by `configureOpenApi()`.

---

## References

[Development Guide](Development-Guide) · [GraalVM](GraalVM) · [Observability](Observability) · [Security Supply Chain](Security-Supply-Chain) · ADR-0013 · ADR-0025 · ADR-0032
