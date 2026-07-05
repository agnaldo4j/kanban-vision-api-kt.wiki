# Operations

## Docker

### Run local stack

```bash
# API + PostgreSQL + Tempo + Prometheus + Grafana
GRAFANA_ADMIN_PASSWORD=admin docker compose up --build

# Com dev auth habilitado (POST /auth/token)
JWT_DEV_MODE=true GRAFANA_ADMIN_PASSWORD=admin docker compose up --build
```

### Build da imagem apenas

```bash
./gradlew :http_api:buildFatJar
docker build -t kanban-vision-api .
```

### Dockerfile highlights

- Multi-stage build: `eclipse-temurin:21-jdk` (build) → `eclipse-temurin:21-jre` (runtime)
- Stage `otel-agent`: download do OpenTelemetry Java Agent
- Entrypoint inclui `-javaagent:/app/opentelemetry-javaagent.jar`
- Imagem mínima: sem shell desnecessário

---

## Container Registry

Imagem publicada: `ghcr.io/agnaldo4j/kanban-vision-api-kt`

| Trigger CI | Tags geradas |
|---|---|
| Pull Request | Build only — sem push |
| Push para `main` | `sha-<short>` + `latest` |
| Tag `v*.*.*` | `sha-<short>` + `v<version>` + `latest` |

---

## Kubernetes

Manifests em `k8s/`:

| Arquivo | Propósito |
|---|---|
| `00-namespace.yml` | Namespace `kanban-vision` |
| `01-configmap.yml` | Configuração não-sensível (OTel, app settings) |
| `02-secret.template.yml` | Template para secrets (DB, JWT) |
| `03-deployment.yml` | Deployment da aplicação |
| `04-service.yml` | ClusterIP service |
| `05-ingress.yml` | Ingress |
| `06-hpa.yml` | HorizontalPodAutoscaler |
| `07-pdb.yml` | PodDisruptionBudget |
| `kustomization.yaml` | Composição + secretGenerator + image tag |

### Probes configuradas

| Probe | Path | Notas |
|---|---|---|
| `livenessProbe` | `GET /health/live` | ✅ configurado |
| `readinessProbe` | `GET /health/ready` | ✅ configurado (verifica DB) |
| `startupProbe` | — | ⚠️ **pendente** — card no board: *fix: startupProbe no k8s/03-deployment.yml* |

### Deploy

```bash
# Criar arquivo de secrets (não commitar)
cp k8s/secrets.env.example k8s/secrets.env
# editar k8s/secrets.env com valores reais

kubectl apply -k k8s/
kubectl rollout status deployment/kanban-vision-api -n kanban-vision
```

> Após mudanças em secrets, reiniciar o rollout do deployment.

---

## CI/CD (GitHub Actions)

Workflow: `.github/workflows/ci.yml`

### Job: Quality Gates

```mermaid
flowchart LR
    Push[Push / PR] --> Setup[Setup Java 25]
    Setup --> Test[./gradlew testAll\nDetekt 2 + KtLint + JaCoCo\n+ testes + Konsist]
    Test --> Pit[./gradlew pitestAll\nPITest domain 58% · usecases 55%]
    Pit --> Upload[Upload artefatos\ntests · detekt · jacoco · pitest]
    Upload --> Comment[PR comments\nDetekt · JaCoCo · PITest\n· Architecture Fitness]
    Comment --> Codecov[Upload Codecov]
```

### Job: Supply Chain (SBOM + SCA) — ADR-0025

Paralelo ao Quality Gates ([detalhes](Security-Supply-Chain)):

```mermaid
flowchart LR
    Push2[Push / PR] --> BOM[./gradlew cyclonedxBom\nSBOM CycloneDX]
    BOM --> Art[Artifact sbom-cyclonedx]
    BOM --> OSV[osv-scanner vs OSV.dev\ngate bloqueante]
    OSV --> Rep[PR comment\nSupply Chain Report]
```

### Job: Build & Push Image

Executa após **Quality Gates ✅ e Supply Chain ✅** — nenhuma imagem é publicada sem os dois gates:

```mermaid
flowchart LR
    QG[Quality Gates ✅] --> Build[Docker build]
    SC[Supply Chain ✅] --> Build
    Build -->|PR| NoPush[Sem push\nvalida Dockerfile]
    Build -->|main push| Push[Push GHCR\nsha-short + latest]
    Build -->|tag v*| PushTag[Push GHCR\nsha-short + version + latest]
```

### Workflow: Load Test (manual) — ADR-0027

`.github/workflows/load-test.yml` (`workflow_dispatch` — **nunca gate de PR**): escolhe o perfil
(`smoke` 1 VU/30s ou `baseline` 20 VUs/4min), sobe o compose, seeda a organização de teste,
roda o k6 e publica `k6-summary.json` como artifact (30 dias). Recomendado antes de release/tag.
O baseline oficial é medido localmente — ver [Performance Load Testing](Performance-Load-Testing).

---

## Environment Variables

| Variável | Obrigatória | Descrição |
|---|---|---|
| `PORT` | Não | Porta HTTP (default 8080) |
| `DATABASE_URL` | Sim | JDBC URL do PostgreSQL |
| `DATABASE_USER` | Sim | Usuário do banco |
| `DATABASE_PASSWORD` | Sim | Senha do banco |
| `JWT_SECRET` | Sim | Segredo para assinatura JWT |
| `JWT_ISSUER` | Não | Issuer do JWT |
| `JWT_AUDIENCE` | Não | Audience do JWT |
| `JWT_TTL_MS` | Não | Tempo de expiração do JWT em ms |
| `JWT_DEV_MODE` | Não | `true` habilita `POST /auth/token` |
| `LOG_FORMAT` | Não | `json` para produção; texto em dev |
| `GRAFANA_ADMIN_USER` | Não | Usuário admin Grafana |
| `GRAFANA_ADMIN_PASSWORD` | Sim (compose) | Senha admin Grafana |
| `OTEL_SERVICE_NAME` | Não | Nome do serviço no OTel |
| `OTEL_EXPORTER_OTLP_ENDPOINT` | Não | Endpoint OTLP (ex.: `http://tempo:4317`) |
| `OTEL_EXPORTER_OTLP_PROTOCOL` | Não | Protocolo OTLP (`grpc` ou `http/protobuf`) |
| `OTEL_RESOURCE_ATTRIBUTES` | Não | Atributos de resource OTel |
| `OTEL_LOGS_EXPORTER` | Não | Exporter de logs OTel |
| `OTEL_METRICS_EXPORTER` | Não | Exporter de métricas OTel |
| `OTEL_TRACES_EXPORTER` | Não | Exporter de traces OTel (`otlp`) |