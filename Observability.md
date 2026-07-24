# Observability

Three pillars — metrics, traces, structured logs — plus health checks and alerts. Tracing runs on the **OpenTelemetry SDK + library instrumentation, with no javaagent** (ADR-0031), which is what makes the [GraalVM Native Image](GraalVM) production build possible (a javaagent cannot instrument an AOT binary).

---

## Stack

```mermaid
flowchart LR
    APP[kanban-vision-api] -->|/metrics scrape| P[Prometheus]
    APP -->|OTLP gRPC / OTel SDK| T[Grafana Tempo]
    APP -->|stdout JSON| Logs[stdout / log sink]
    P --> G[Grafana]
    T --> G
```

| Component | Source |
|---|---|
| Micrometer + Ktor Micrometer plugin | `http_api/plugins/Metrics.kt` |
| OTel SDK + Ktor/JDBC library instrumentation | `http_api/plugins/Telemetry.kt` |
| Prometheus | `observability/prometheus.yml` (+ `prometheus-alerts.yml`) |
| Grafana Tempo (traces) | `observability/tempo.yml` |
| Grafana dashboards / datasources | `observability/grafana/*` |
| Logback JSON / text | `logback.xml` + `logback-{text,json}.xml` |

**Two deployments of the same stack:**
- **docker-compose** (local) — sources above (`observability/*`), static scrape targets.
- **in-cluster k8s** (ADR-0043 / GAP-CB) — `k8s/10-prometheus.yml` (Deployment + Service + RBAC `nodes/proxy`),
  `k8s/12-prometheus-config.yml` (`kubernetes_sd_configs`: pod annotations + kubelet cAdvisor via apiserver proxy),
  `k8s/11-prometheus-rules.yml` (rules, container ones scoped to `namespace="kanban-vision"`), `k8s/13-alertmanager.yml`
  (**Alertmanager** + a reachable in-cluster `alert-sink`), `k8s/14-grafana.yml`. Services are named
  `prometheus`/`alertmanager`/`grafana`/`alert-sink` so the reused configs resolve. Tracing (Tempo/OTLP) is **out of
  scope** in-cluster (`OTEL_*_EXPORTER=none`). All of these configs are validated by the CI `config-lint` check
(advisory — fails its own job on invalid config, but is not a required merge check).

---

## Tracing — OTel SDK, no javaagent (ADR-0031)

`configureTelemetry()` (`http_api/plugins/Telemetry.kt`) builds the SDK with `AutoConfiguredOpenTelemetrySdk` (it reads the same `OTEL_*` env vars the agent used) and wires **library instrumentation**:

- **HTTP spans** — Ktor's `KtorServerTelemetry` plugin (`opentelemetry-ktor-3.0`): one SERVER span per request, route-named.
- **JDBC spans** — `OpenTelemetryDriver.install(...)` + a URL rewrite to `jdbc:otel:` (`instrumentDatabaseConfig()`). The delegating driver means `sql_persistence` has **zero** OTel dependencies.
- **Manual spans** — `SpanHelper.withSpan("…") { }` wraps a suspending block in an INTERNAL span, using `asContextElement()` to propagate context across thread hops.

The SDK forces `otel.metrics.exporter=none` and `otel.logs.exporter=none` (metrics stay on Micrometer, logs on SLF4J). When `OTEL_TRACES_EXPORTER` (or `-Dotel.traces.exporter`) is unset or `none`, `configureTelemetry()` returns `null` and installs nothing — **zero cost**, which is the default in Kubernetes.

```
OTEL_TRACES_EXPORTER=otlp
OTEL_EXPORTER_OTLP_ENDPOINT=http://tempo:4317
OTEL_EXPORTER_OTLP_PROTOCOL=grpc
OTEL_SERVICE_NAME=kanban-vision-api
```

Explore traces in Grafana → Explore → Tempo datasource.

### Native-image context leak & the `disable.sfg` mitigation (GAP-BC)

On the **native binary** under load, Ktor's `SuspendFunctionGun` can leave the previous request's OTel context bound to the Netty event-loop thread. The Instrumenter then suppresses new SERVER spans and requests chain into one giant trace. Root cause is upstream (KTOR-9431 — fixed on the JVM in Ktor 3.4.3; `opentelemetry-java-instrumentation#16430`), but it still reproduces in the native image.

**Mitigation** — `-Dio.ktor.internal.disable.sfg=true` in the native `ENTRYPOINT`. Validated in the local Docker stack: trace isolation went from **14 / 5000** correct traces (default) to **5000 / 5000** with the flag, route names preserved, throughput unchanged. Evidence: `docs/quality/otel-context-leak-native-2026-07.md`. JVM safety net: `TelemetryContextIsolationTest`. Production is unaffected in practice — k8s runs with `OTEL_TRACES_EXPORTER=none` by default.

---

## Metrics

Prometheus endpoint: `GET /metrics` (`text/plain; version=0.0.4`). Registered via `install(MicrometerMetrics)` with a `PrometheusMeterRegistry` (bound in `di/AppModule.kt`).

| Metric | Type | Description |
|---|---|---|
| `kanban_simulation_created_total` | Counter | Simulations created |
| `kanban_simulation_days_executed_total` | Counter | Simulation days executed |
| `kanban_card_moved_total` · `_blocked_total` · `_unblocked_total` · `_completed_total` | Counter | Per-card domain events |
| `ktor_http_server_requests_seconds_*` | Timer | HTTP request latency/count (Ktor plugin) |
| `jvm_*` | — | JVM metrics (Micrometer binders) |
| `hikaricp_*` | — | HikariCP pool |
| DB circuit-breaker gauges | Gauge | `DbCircuitBreaker.bindMetrics()` (ADR-0020) |

### Domain-event → metric flow

The `kanban_*` counters are not incremented ad hoc — they are the observability adapter for the domain events. A use case publishes `DomainEvent`s through the `EventPublisherPort`; the `MicrometerEventPublisher` (the http_api adapter bound in `AppModule`) maps each event type to a counter. This keeps `domain`/`usecases` free of Micrometer.

```mermaid
flowchart LR
    subgraph uc["usecases"]
      CS["CreateSimulationUseCase"]
      RD["RunDayUseCase"]
    end
    CS -->|"SimulationCreated"| PORT["EventPublisherPort<br/>(usecases port)"]
    RD -->|"SimulationDayExecuted<br/>CardMoved / Blocked / Unblocked / Completed"| PORT
    PORT --> PUB["MicrometerEventPublisher<br/>(http_api adapter)"]
    PUB --> C1["kanban_simulation_created_total"]
    PUB --> C2["kanban_simulation_days_executed_total"]
    PUB --> C3["kanban_card_moved_total"]
    PUB --> C4["kanban_card_blocked_total"]
    PUB --> C5["kanban_card_unblocked_total"]
    PUB --> C6["kanban_card_completed_total"]
    C1 & C2 & C3 & C4 & C5 & C6 --> PROM[("Prometheus /metrics")]
```

---

## Alerts

Rules: `observability/prometheus-alerts.yml` (compose) and the in-cluster copy in `k8s/11-prometheus-rules.yml`
(container rules scoped to `namespace="kanban-vision"`; a k8s-only `ApiTargetsAbsent` covers a total outage where
pod SD yields no `up` series). Delivered via **Alertmanager** (`observability/alertmanager.yml` / `k8s/alertmanager.yml`)
to receivers — an in-cluster `alert-sink` proves end-to-end delivery. A critical alert **inhibits** warnings from the
same source: `equal: ['instance','name']` in compose, `['namespace','pod']` in k8s (the kubelet cAdvisor has no `name`
label and its `instance` is the node — GAP-DC).

| Alert | Condition | Severity |
|---|---|---|
| `HighHttpErrorRate` | HTTP 5xx rate > 5% | critical |
| `HighHttpLatencyP95` | p95 latency > 0.5 s (k6 run_day budget) | warning |
| `HikariPoolExhaustion` | pool active/max > 90% | warning |
| `RateLimitRedisDegraded` | Redis circuit-breaker open (rate limit degraded to local, ADR-0041) | warning |
| `DbConnectionFleetExhaustion` | fleet connections > 85 | critical |
| `ContainerCpuThrottling` / `ContainerMemoryNearLimit` / `ContainerOomKilled` | cAdvisor container signals | warning/critical |
| `ServiceDown` / `ApiTargetsAbsent` | target unreachable / no targets discovered | critical |

All of these configs are semantically validated by the CI `config-lint` check (amtool/promtool + invariants;
advisory, not a required merge check), for both `observability/*` and the k8s copies.

---

## Grafana

Access: http://localhost:3000. Auto-provisioned:

| Type | Path |
|---|---|
| Datasources (`prometheus`, `tempo`) | `observability/grafana/provisioning/datasources/*.yml` |
| Dashboard provider | `observability/grafana/provisioning/dashboards/dashboard.yml` |
| Dashboard JSON | `observability/grafana/dashboards/kanban-vision-api.json` |

---

## Health checks

`routes/HealthRoutes.kt`:

| Endpoint | Meaning |
|---|---|
| `GET /health` | Legacy/compat |
| `GET /health/live` | Liveness — 200 while the process is alive |
| `GET /health/ready` | Readiness — **503** (without restart) if the DB circuit breaker is open or the DB is unreachable |

---

## Structured logs

`logback.xml` selects the format via `<include resource="logback-${LOG_FORMAT:-text}.xml"/>`:

| `LOG_FORMAT` | File | Format | Use |
|---|---|---|---|
| `json` | `logback-json.xml` | Logstash JSON encoder | Production |
| anything else | `logback-text.xml` | Text with `[rid=…] [tid=…] [sid=…]` | Development |

Both wrap the console appender in `io.opentelemetry.instrumentation.logback.mdc.v1_0.OpenTelemetryAppender`, which injects `trace_id`/`span_id` into the MDC at runtime — this replaces the old javaagent log bridge (ADR-0031).

**MDC keys** — `requestId` (from `X-Request-ID`, echoed on every response), `simulationId`/`day` (injected by simulation handlers), and `trace_id` / `span_id`.

> **Pitfall — snake_case MDC keys.** The real OTel MDC keys are `trace_id` and `span_id` (snake_case). The earlier camelCase (`traceId`/`spanId`) were silently empty — log↔trace correlation only started working once the keys matched (fixed alongside ADR-0031).

> **Pitfall — no Janino `<if>`.** Logback 1.5.x removed conditional `<if>` (Janino). An old conditional was silently ignored and left **no** root logger configured — the app ran completely mute. Never reintroduce `<if>` in `logback.xml`.

---

## References

[Operations](Operations) · [GraalVM](GraalVM) · [Performance Load Testing](Performance-Load-Testing) · ADR-0031 · **ADR-0043 (in-cluster stack)** · ADR-0009 (historical javaagent, superseded) · `/opentelemetry` skill
