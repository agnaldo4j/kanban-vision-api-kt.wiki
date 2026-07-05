# Observability

## Stack

```mermaid
flowchart LR
    APP[kanban-vision-api] -->|/metrics| P[Prometheus]
    APP -->|OTLP gRPC| T[Grafana Tempo]
    APP -->|stdout JSON| L[Loki / stdout]
    P --> G[Grafana]
    T --> G
    L --> G
```

| Componente | Fonte |
|---|---|
| Micrometer + Ktor Micrometer plugin | `http_api/plugins/Metrics.kt` |
| Prometheus | `observability/prometheus.yml` |
| Grafana + Alertmanager | `observability/grafana/*` |
| Grafana Tempo (traces) | `observability/tempo.yml` |
| OpenTelemetry Java Agent | Dockerfile stage `otel-agent` |
| Logback JSON / texto | `http_api/src/main/resources/logback.xml` + `logback-{text,json}.xml` (seleção via `<include>` por `LOG_FORMAT`) |

---

## Métricas

Endpoint Prometheus: `GET /metrics`

### Métricas de domínio

| Métrica | Tipo | Descrição |
|---|---|---|
| `kanban_simulation_days_executed_total` | Counter | Total de dias de simulação executados |

### Métricas automáticas (Ktor + JVM + HikariCP)

| Prefixo | Origem |
|---|---|
| `ktor_http_server_requests_seconds_*` | Ktor Micrometer plugin |
| `jvm_*` | Micrometer JVM metrics |
| `hikaricp_*` | HikariCP connection pool |

---

## Alertas Prometheus

Config: `observability/prometheus-alerts.yml`

| Alerta | Condição |
|---|---|
| `HighHttpErrorRate` | Taxa HTTP 5xx > 5% |
| `HighHttpLatencyP95` | p95 de latência > 2s |
| `HikariPoolExhaustion` | Connection pool > 90% |
| `ServiceDown` | Target da API indisponível |

Acesso: http://localhost:9090

---

## Grafana

Acesso: http://localhost:3000

Provisioning automático:

| Tipo | Caminho |
|---|---|
| Datasources | `observability/grafana/provisioning/datasources/*.yml` |
| Dashboard provider | `observability/grafana/provisioning/dashboards/dashboard.yml` |
| Dashboard JSON | `observability/grafana/dashboards/kanban-vision-api.json` |

Datasources provisionados:

| UID | Tipo |
|---|---|
| `prometheus` | Prometheus |
| `tempo` | Grafana Tempo |

---

## Tracing (OTel Java Agent + Tempo)

O Dockerfile inclui o OpenTelemetry Java Agent em stage dedicado:

```dockerfile
FROM eclipse-temurin:21-jre AS runtime
COPY --from=otel-agent /app/opentelemetry-javaagent.jar /app/
ENTRYPOINT ["java", "-javaagent:/app/opentelemetry-javaagent.jar", "-jar", "/app/app.jar"]
```

O agente instrumenta automaticamente:
- **Ktor (Netty)** — span por requisição HTTP
- **JDBC / HikariCP** — span por query SQL
- **Logback bridge** — injeta `traceId` e `spanId` no MDC automaticamente

Variáveis de ambiente (compose / K8s ConfigMap):

```
OTEL_EXPORTER_OTLP_ENDPOINT=http://tempo:4317
OTEL_TRACES_EXPORTER=otlp
OTEL_SERVICE_NAME=kanban-vision-api
```

### Span manual (SimulationRoutes)

```kotlin
withSpan("simulation.run_day") {
    runDay.execute(command)
}
```

Acesso ao Tempo via Grafana → Explore → Datasource: Tempo.

---

## Logs Estruturados

Formato controlado por `LOG_FORMAT`, que seleciona o arquivo incluído pelo `logback.xml`
(`<include resource="logback-${LOG_FORMAT:-text}.xml"/>`):

| Valor | Arquivo | Formato | Uso |
|---|---|---|---|
| `json` | `logback-json.xml` | Logstash JSON encoder | Produção (Loki, CloudWatch, Datadog) |
| qualquer outro | `logback-text.xml` | Texto com `[rid=…] [tid=…] [sid=…]` | Desenvolvimento |

> **Pitfall (corrigido no GAP-AR, PR #225)**: o logback 1.5.x **removeu** o suporte a `<if>`
> condicional (Janino). O condicional antigo era ignorado em silêncio e NENHUM root logger era
> configurado — a aplicação rodava completamente muda. Nunca reintroduzir `<if>` no logback.xml.

### MDC keys propagadas pela API

| Key | Origem |
|---|---|
| `requestId` | `Observability.kt` — reusado do header `X-Request-ID` ou gerado |
| `simulationId` | `SimulationRoutes.kt` — injetado nos handlers de simulação |
| `day` | `SimulationRoutes.kt` — injetado no handler de run day e snapshot |
| `traceId` | OTel Java Agent — injetado automaticamente (visível no JSON) |
| `spanId` | OTel Java Agent — injetado automaticamente (visível no JSON) |

> **Nota:** o pattern texto inclui `rid`/`tid`/`sid` — `traceId`/`spanId` só têm valor com o
> OTel Java Agent ativo (no compose sempre está; via `./gradlew :http_api:run` ficam vazios).

O header `X-Request-ID` é retornado em todas as respostas e reutilizado quando enviado na requisição.