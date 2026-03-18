# Observability

## Stack

| Component | Version | Purpose |
|---|---|---|
| Micrometer | latest | Metrics collection |
| Prometheus | 2.54 | Metrics scraping + storage |
| Grafana | 11.3 | Dashboards + alerting |
| Logback | latest | Log output |
| logstash-logback-encoder | latest | JSON log format |
| OTel Java Agent | latest | Distributed tracing |

---

## Metrics

Metrics are exposed at `GET /metrics` (Prometheus format).

### Key metrics

| Metric | Type | Description |
|---|---|---|
| `kanban_simulation_days_executed_total` | Counter | Total simulation days run |
| `kanban_boards_created_total` | Counter | Boards created |
| `ktor_http_server_requests_seconds` | Histogram | HTTP request latency (Ktor built-in) |
| `jvm_memory_used_bytes` | Gauge | JVM heap usage |
| `hikaricp_connections_active` | Gauge | Active DB connections |

> **Prometheus naming**: Micrometer converts `kanban.simulation.days.executed` → `kanban_simulation_days_executed_total` automatically.

---

## Prometheus

Scrape config (already set up in `docker/prometheus/prometheus.yml`):

```yaml
scrape_configs:
  - job_name: kanban-vision-api
    static_configs:
      - targets: ['api:8080']
    metrics_path: /metrics
    scrape_interval: 15s
```

Access: `http://localhost:9090`

---

## Grafana

Access: `http://localhost:3000`

Credentials: `GRAFANA_ADMIN_USER` (default: `admin`) / `GRAFANA_ADMIN_PASSWORD` (required)

### Provisioned dashboards

Located in `docker/grafana/dashboards/`:

| Dashboard | Content |
|---|---|
| Kanban Vision API | HTTP golden signals: request rate, error rate, latency (p50/p95/p99) |
| JVM Overview | Heap, GC, thread pools, HikariCP connections |

Prometheus datasource is auto-provisioned via `docker/grafana/provisioning/`.

---

## Alerts

Prometheus alert rules in `docker/prometheus/rules/`:

| Alert | Condition | Severity |
|---|---|---|
| `HighErrorRate` | HTTP 5xx rate > 5% for 5m | critical |
| `HighLatency` | p95 latency > 2s for 10m | warning |
| `DatabaseConnectionPoolExhausted` | HikariCP active = max for 5m | critical |

---

## Structured Logs

Logs are JSON-formatted when `LOG_FORMAT=json` (set automatically in Docker).

```json
{
  "timestamp": "2025-01-15T10:30:00.000Z",
  "level": "INFO",
  "logger": "com.kanbanvision.http_api.routes.BoardRoutes",
  "message": "Board created",
  "traceId": "abc123",
  "tenantId": "tenant-456",
  "boardId": "board-789"
}
```

MDC keys propagated automatically: `traceId`, `tenantId`, `requestId`.

---

## OTel Agent

The OpenTelemetry Java Agent is attached via the Docker image entrypoint:

```dockerfile
ENTRYPOINT ["java", "-javaagent:/app/opentelemetry-javaagent.jar", "-jar", "/app/app.jar"]
```

Configure via environment variables:

```bash
OTEL_SERVICE_NAME=kanban-vision-api
OTEL_EXPORTER_OTLP_ENDPOINT=http://otel-collector:4317
OTEL_TRACES_EXPORTER=otlp
```
