# Operations

## Docker

### Run local stack

```bash
# API + PostgreSQL + Tempo + Prometheus + Grafana
GRAFANA_ADMIN_PASSWORD=admin docker compose up --build

# Enable dev auth endpoint (/auth/token)
JWT_DEV_MODE=true GRAFANA_ADMIN_PASSWORD=admin docker compose up --build
```

### Build API image only

```bash
./gradlew :http_api:buildFatJar
```

Dockerfile highlights:

- Multi-stage build (JDK 21 build stage + JRE 21 runtime stage)
- OTel Java agent downloaded in dedicated stage
- Runtime entrypoint includes `-javaagent:/app/opentelemetry-javaagent.jar`

---

## Container Registry

Published image:

- `ghcr.io/agnaldo4j/kanban-vision-api-kt`

Tag behavior from CI:

| Trigger | Result |
|---|---|
| Pull Request | Build only (no push) |
| Push to `main` | Push `sha-<short>` and `latest` |
| Tag `v*.*.*` | Push `sha-<short>`, `v<version>`, `latest` |

---

## Kubernetes

Manifests in `k8s/`:

| File | Purpose |
|---|---|
| `00-namespace.yml` | Namespace |
| `01-configmap.yml` | Non-secret configuration |
| `02-secret.template.yml` | Secret template |
| `03-deployment.yml` | App deployment |
| `04-service.yml` | ClusterIP service |
| `05-ingress.yml` | Ingress |
| `06-hpa.yml` | Horizontal Pod Autoscaler |
| `07-pdb.yml` | Pod Disruption Budget |
| `kustomization.yaml` | Resource composition + secretGenerator + image tag |

Deploy example:

```bash
kubectl apply -k k8s/
kubectl rollout status deployment/kanban-vision-api -n kanban-vision
```

Notes:

- `kustomization.yaml` uses `secretGenerator` with `k8s/secrets.env`.
- After secret changes, restart deployment rollout.

---

## CI/CD (GitHub Actions)

Workflow: `.github/workflows/ci.yml`

### Job: `Quality Gates`

Main steps:

1. Setup Java 21
2. `./gradlew testAll`
3. Upload reports (tests, Detekt, JaCoCo)
4. Publish PR comments (tests, Detekt, JaCoCo)
5. Upload coverage to Codecov

### Job: `Build & Push Image`

Runs after quality job:

- PR: Docker build only
- `main`/tags: Docker build and push to GHCR

---

## Environment Variables

| Variable | Required | Description |
|---|---|---|
| `PORT` | No | HTTP port (default 8080) |
| `DATABASE_URL` | Yes | JDBC URL |
| `DATABASE_USER` | Yes | DB user |
| `DATABASE_PASSWORD` | Yes | DB password |
| `JWT_SECRET` | Yes | JWT signing secret |
| `JWT_ISSUER` | No | JWT issuer |
| `JWT_AUDIENCE` | No | JWT audience |
| `JWT_TTL_MS` | No | JWT expiration time in ms |
| `JWT_DEV_MODE` | No | Enables `/auth/token` |
| `LOG_FORMAT` | No | `json` or text output |
| `GRAFANA_ADMIN_USER` | No | Grafana admin user |
| `GRAFANA_ADMIN_PASSWORD` | Yes (compose) | Grafana admin password |
| `OTEL_SERVICE_NAME` | No | OTel service name |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | No | OTLP endpoint |
| `OTEL_EXPORTER_OTLP_PROTOCOL` | No | OTLP protocol |
| `OTEL_RESOURCE_ATTRIBUTES` | No | Resource attributes |
| `OTEL_LOGS_EXPORTER` | No | Logs exporter |
| `OTEL_METRICS_EXPORTER` | No | Metrics exporter |
| `OTEL_TRACES_EXPORTER` | No | Traces exporter |
