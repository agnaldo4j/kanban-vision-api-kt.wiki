# Operations

## Docker

### Build and run

```bash
# Full stack (API + PostgreSQL + Prometheus + Grafana)
GRAFANA_ADMIN_PASSWORD=admin docker compose up --build

# Dev mode (enables POST /auth/token)
JWT_DEV_MODE=true GRAFANA_ADMIN_PASSWORD=admin docker compose up --build

# Build fat JAR only
./gradlew :http_api:buildFatJar
```

### Dockerfile (multi-stage)

The image uses **eclipse-temurin:21-jre** as the runtime base:

```
Stage 1 (builder): gradle:8.13-jdk21 → ./gradlew :http_api:buildFatJar
Stage 2 (runtime): eclipse-temurin:21-jre → COPY fat JAR → ENTRYPOINT
```

OTel Java Agent is bundled in the image at `/app/opentelemetry-javaagent.jar`.

### Image registry

```
ghcr.io/agnaldo4j/kanban-vision-api-kt
```

Tags published by CI:

| Trigger | Tags |
|---|---|
| Push to `main` | `sha-<short>` + `latest` |
| Tag `v*.*.*` | `sha-<short>` + `v<version>` + `latest` |
| Pull Request | Image built only (not pushed) |

---

## Kubernetes

Manifests in `k8s/`:

| Manifest | Purpose |
|---|---|
| `namespace.yaml` | Namespace `kanban-vision` |
| `configmap.yaml` | Non-secret env vars |
| `deployment.yaml` | 2 replicas, liveness + readiness probes |
| `service.yaml` | ClusterIP service on port 8080 |
| `ingress.yaml` | Nginx ingress with TLS |
| `hpa.yaml` | HorizontalPodAutoscaler (2–10 replicas, CPU 70%) |
| `pdb.yaml` | PodDisruptionBudget (minAvailable: 1) |

### Deploy

```bash
# Create namespace + apply all manifests
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/

# Check rollout
kubectl rollout status deployment/kanban-vision-api -n kanban-vision

# Rollback if needed
kubectl rollout undo deployment/kanban-vision-api -n kanban-vision
```

### Health probes

```yaml
livenessProbe:
  httpGet: { path: /health/live, port: 8080 }
  initialDelaySeconds: 30
readinessProbe:
  httpGet: { path: /health/ready, port: 8080 }
  initialDelaySeconds: 10
```

---

## CI/CD — GitHub Actions

Workflow: `.github/workflows/ci.yml`

### Job `quality` (every PR + push to `main`)

1. Setup Java 21 (Temurin)
2. `./gradlew testAll` — Detekt + KtLint + tests + JaCoCo
3. Upload artifacts (14 days): test reports, Detekt results, JaCoCo
4. Post PR comments: Detekt summary + JaCoCo coverage diff

### Job `build` (runs after `quality`)

| Trigger | Action |
|---|---|
| Pull Request | Build Docker image only (validates Dockerfile) |
| Push to `main` | Build + push `sha-<short>` + `latest` |
| Tag `v*.*.*` | Build + push `sha-<short>` + `v<version>` + `latest` |

---

## Environment Variables

| Variable | Required | Default | Description |
|---|---|---|---|
| `DATABASE_URL` | Yes | — | PostgreSQL JDBC URL |
| `DATABASE_USER` | Yes | — | DB username |
| `DATABASE_PASSWORD` | Yes | — | DB password |
| `JWT_SECRET` | Yes | — | Secret for JWT signing |
| `JWT_DEV_MODE` | No | `false` | Enables `POST /auth/token` endpoint |
| `LOG_FORMAT` | No | `text` | Set to `json` for structured logs |
| `GRAFANA_ADMIN_USER` | No | `admin` | Grafana admin username |
| `GRAFANA_ADMIN_PASSWORD` | Yes (compose) | — | Grafana admin password |
| `OTEL_SERVICE_NAME` | No | — | OpenTelemetry service name |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | No | — | OTel Collector endpoint |
