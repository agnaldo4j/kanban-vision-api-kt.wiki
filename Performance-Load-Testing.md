# Performance & Load Testing (k6)

> Decision: [ADR-0027](https://github.com/agnaldo4j/kanban-vision-api-kt/blob/main/adr/ADR-0027-load-tests-k6-baseline-p95.md). Scripts live in `load/`; baselines are immutable snapshots in `docs/quality/`. Load tests are **never a PR gate** — shared runners give noisy latency and a flaky gate erodes trust in CI.

Performance efficiency was the only ISO/IEC 25010 characteristic with no measurement; this closed that gap and now also tracks the runtime evolution (JVM JIT → GraalVM JIT → OTel SDK → Native Image AOT).

---

## The script — `load/simulation-journey.js`

A single k6 script exercises the full business journey. Env: `BASE_URL` (default `http://localhost:8080`), `PROFILE` (default `smoke`), `ORG_ID` (default `11111111-1111-4111-8111-111111111111`).

### Journey per iteration (~10 requests)

`setup()` issues a token via `POST /auth/token` (`{subject, organizationId}`; `exec.test.abort` if not 200), then each iteration runs:

```
POST /api/v1/simulations                       (wipLimit 5, teamSize 4, seed 12345)
5× POST /api/v1/simulations/{id}/run           (DAYS_TO_RUN = 5)
GET  /api/v1/simulations/{id}/days
GET  /api/v1/simulations/{id}/days/1/snapshot
GET  /api/v1/simulations/{id}/cfd
GET  /api/v1/simulations?organizationId=…
```

Business-invariant checks (a bad body fails the check rather than aborting): `days.length == 5`, `snapshot.day == 1`, `cfd.series.length == 5`, `list.total ≥ 1`.

### Profiles

| Profile | Load | Use |
|---|---|---|
| `smoke` (default) | 1 VU, 30 s | Validate script/env; the manual CI workflow |
| `baseline` | ramp 0→5 (30 s) → 5→20 (1 m) → 20 (2 m) → 20→0 (30 s) ≈ 4 min | Official measurement |

### Thresholds (executable signal, not a gate)

`http_req_failed: rate < 0.01`; per-endpoint `http_req_duration` p(95): `create < 300 ms`, `run_day < 500 ms`, `snapshot`/`cfd`/`list`/`days < 300 ms`. **Tail-latency p(99) budgets (GAP-DE):** `create < 400 ms`, `run_day < 700 ms`, the rest `< 400 ms` — with `p(99)` added to `summaryTrendStats` so the `--summary-export` materialises the tail (k6 only summarises listed percentiles). The p(99) values are **SLO ceilings** (headroom over p95); the empirical p99 enters the CI reference on the next bootstrap (ADR-0039) and a future reference-machine baseline — not fabricated in a noisy env. Changing a threshold requires a new documented measurement (ADR-0027 Confirmation).

### Design decisions

- **1 iteration = 1 client.** The 100 req/min rate limit is keyed on the first `X-Forwarded-For` IP; each iteration uses a unique `10.x.x.x` XFF, so we measure server capacity under N clients, not the limiter.
- **Fail fast.** Invalid profile fails at init; a non-200 token aborts the test; a failed `run day` ends that iteration so derived queries don't pollute the p95.
- **Org seed is mandatory** — no route or migration creates organizations, and `CreateSimulationUseCase` does `findById` on the org.

---

## Running locally

```bash
# 1. Full stack with dev auth
JWT_DEV_MODE=true GRAFANA_ADMIN_PASSWORD=admin docker compose up --build -d

# 2. Seed the test organization (no route/migration creates it)
docker compose exec -T postgres psql -U kanban -d kanbanvision -c \
  "INSERT INTO organizations (id, name) VALUES ('11111111-1111-4111-8111-111111111111', 'k6-load-org') ON CONFLICT (id) DO NOTHING;"

# 3. Run (brew install k6, once)
k6 run load/simulation-journey.js                     # smoke
k6 run -e PROFILE=baseline load/simulation-journey.js # official measurement
```

> For runtime comparisons, zero the DB between runs (`docker compose down -v`) so accumulated volume doesn't skew the `list` endpoint.

---

## Measurement policy

- Baselines are measured **locally** against docker compose (CI runners are too noisy).
- Hardware, tool versions and parameters are recorded next to the numbers.
- Comparisons are valid **only within the same session**, column by column.
- Each baseline is an **immutable snapshot** — a new measurement is a new file (ADR-0027/0023).

---

## Baselines (all `docs/quality/`, Apple M2 Pro, k6 v2.1.0, `baseline` profile)

Each row links its source doc. Headline numbers only — see the docs for full tables and reproduction.

### 1. First baseline — JVM (Temurin + OTel javaagent)
[`performance-baseline-2026-07.md`](https://github.com/agnaldo4j/kanban-vision-api-kt/blob/main/docs/quality/performance-baseline-2026-07.md) (GAP-AR). **1,644 req/s** (394,681 requests), **0.00% failures**, **p95 22.09 ms**. Per-endpoint p95: create 13.8, run_day 21.5, snapshot 7.5, cfd 7.7, **list 32.0 ms** (costliest, grows with volume — first candidate for pagination). This run also uncovered and fixed 5 fat-JAR runtime bugs invisible to CI.

### 2. GraalVM JIT vs Temurin
[`performance-baseline-2026-07-graalvm.md`](https://github.com/agnaldo4j/kanban-vision-api-kt/blob/main/docs/quality/performance-baseline-2026-07-graalvm.md) (GAP-AY, ADR-0030 Phase 1 — same fat JAR, Oracle GraalVM JDK 25 JIT instead of Temurin JRE). Throughput **+11.8%** (876.9 → 980.0 req/s), p95 **−22.1%** (60.5 → 47.1 ms), 0% failures both. Startup/memory ~tie; image 297 → 820 MB. Startup/memory wins were deferred to Phase 2 (Native).

### 3. OTel SDK vs javaagent
[`performance-baseline-2026-07-otel-sdk.md`](https://github.com/agnaldo4j/kanban-vision-api-kt/blob/main/docs/quality/performance-baseline-2026-07-otel-sdk.md) (GAP-AZ, ADR-0031 — javaagent → SDK + library instrumentation, both on GraalVM JIT). Throughput **+10.4%** (1,381 → 1,524 req/s), p95 **−7.3%**, **peak memory −52%** (738.8 → 354.9 MiB). Also fixed log↔trace correlation (MDC keys are snake_case `trace_id`/`span_id`).

### 4. Native Image AOT vs JIT fat JAR
[`performance-baseline-2026-07-native.md`](https://github.com/agnaldo4j/kanban-vision-api-kt/blob/main/docs/quality/performance-baseline-2026-07-native.md) (GAP-BB, ADR-0032 — the current production artifact).

| Metric | JIT (fat JAR) | Native Image | Δ |
|---|---|---|---|
| Throughput | 2,481 req/s | 2,305 req/s | **−7.1%** |
| HTTP failures | 0.00% | 0.00% | = |
| p95 overall | 15.83 ms | 16.73 ms | +5.7% |
| Startup | 1.077 s | **0.120 s** | **−89% (9×)** |
| Memory post-boot | 354.8 MiB | **73.6 MiB** | **−79%** |
| Memory post-baseline | 640.7 MiB | **41.5 MiB** | **−94%** |
| Image size | 820 MB | **326 MB** | **−60%** |

**Reading JIT vs Native:** the JIT keeps ~7% more peak throughput; the native binary trades that for a **9× faster startup, a fraction of the memory, and a 60% smaller image** — exactly the properties that matter for Kubernetes (probes, HPA, density, cold start). The trade-off was accepted explicitly in ADR-0032. See [GraalVM](GraalVM).

> Known native limitation: an OTel trace-context leak under load, mitigated by `-Dio.ktor.internal.disable.sfg=true` in the ENTRYPOINT — [`otel-context-leak-native-2026-07.md`](https://github.com/agnaldo4j/kanban-vision-api-kt/blob/main/docs/quality/otel-context-leak-native-2026-07.md) and [Observability](Observability).

---

## Manual CI workflow

`Actions → Load Test (manual)` (`.github/workflows/load-test.yml`, `workflow_dispatch` — **never a PR gate**): pick the profile, boots the compose stack, waits on `/health`, seeds the org, runs k6, uploads `k6-summary.json` (30 days). Shared-runner numbers are a smoke signal — the **official baseline is always local**.

## Scheduled CI signal — tripwire (ADR-0039)

`Actions → Performance Regression (scheduled)` (`.github/workflows/perf-regression.yml`) runs **weekly** (cron) and on demand. It boots the same compose stack, runs the `baseline` profile, and compares the summary against a **CI-measured reference** (`load/ci-reference-summary.json`) via `scripts/perf-regression.sh` with **wide tolerances** (throughput −25% / p95 +50% / p99 +60% / error +0.02) to absorb shared-runner noise. The result is written to the **job summary**; a regression beyond the wide tolerance turns the run **red** (a visible tripwire).

- **Non-blocking:** the workflow only triggers on `schedule` / `workflow_dispatch` — never on `pull_request` — so it is structurally incapable of blocking a merge (ADR-0027 invariant preserved).
- **CI-vs-CI:** it compares a CI run against a CI reference (same environment). The **authoritative** baseline stays the **local** number in `docs/quality/`; the CI reference is a coarse tripwire, not the source of truth.
- **Bootstrap / updating the reference:** trigger the workflow, download the `k6-summary` artifact, review it, and commit it as `load/ci-reference-summary.json`. Until it exists, the workflow only reports the numbers (does not fail). Re-commit it when performance changes legitimately (drift controlled by diff review).

---

## References

[k6 docs](https://grafana.com/docs/k6/latest/) · [GraalVM](GraalVM) · [JVM](JVM) · [Observability](Observability) · [Operations](Operations) · `/load-testing` skill
