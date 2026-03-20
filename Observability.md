# Observability

## Stack

| Component | Source |
|---|---|
| Micrometer + Ktor Micrometer plugin | `http_api/plugins/Metrics.kt` |
| Prometheus | `observability/prometheus.yml` |
| Grafana | `observability/grafana/*` |
| Tempo (traces) | `observability/tempo.yml` |
| Logback JSON/Text | `http_api/src/main/resources/logback.xml` |

---

## Metrics

Metrics endpoint:

- `GET /metrics` (Prometheus format)

Domain metric:

- `kanban_simulation_days_executed_total`

Also available:

- Ktor HTTP metrics (`ktor_http_server_requests_seconds_*`)
- JVM metrics (`jvm_*`)
- HikariCP metrics (`hikaricp_*`)

---

## Prometheus

Config file:

- `observability/prometheus.yml`

Alert rules:

- `observability/prometheus-alerts.yml`

Configured alerts:

| Alert | Meaning |
|---|---|
| `HighHttpErrorRate` | HTTP 5xx rate > 5% |
| `HighHttpLatencyP95` | p95 latency > 2s |
| `HikariPoolExhaustion` | connection pool > 90% usage |
| `ServiceDown` | API target unavailable |

Access:

- http://localhost:9090

---

## Grafana

Access:

- http://localhost:3000

Provisioning paths:

- Datasources: `observability/grafana/provisioning/datasources/*.yml`
- Dashboards provider: `observability/grafana/provisioning/dashboards/dashboard.yml`
- Dashboard JSON: `observability/grafana/dashboards/kanban-vision-api.json`

Provisioned datasources:

- Prometheus (`uid: prometheus`)
- Tempo (`uid: tempo`)

---

## Tracing (Tempo + OTel)

Tempo config:

- `observability/tempo.yml`

Local compose exports OTLP traces to Tempo with:

- `OTEL_EXPORTER_OTLP_ENDPOINT=http://tempo:4317`
- `OTEL_TRACES_EXPORTER=otlp`

Docker image includes OpenTelemetry Java Agent and starts with:

```text
-javaagent:/app/opentelemetry-javaagent.jar
```

---

## Structured Logs

Log format is controlled by `LOG_FORMAT`:

- `json` -> Logstash JSON encoder
- any other value -> plain text pattern

Current MDC key propagated by API:

- `requestId`

The API returns `X-Request-ID` in responses and reuses incoming value when provided.
