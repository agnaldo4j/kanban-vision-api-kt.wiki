# API Reference

Interactive docs: **http://localhost:8080/swagger** · OpenAPI JSON: **http://localhost:8080/api.json** (both served unconditionally). Business routes are versioned under `/api/v1` (ADR-0022).

## Base paths

| Type | Path | Auth |
|---|---|---|
| Health | `/health/*` | No |
| Metrics | `/metrics` | No |
| Dev auth | `/auth/token` | No (only with `JWT_DEV_MODE=true`) |
| Business API | `/api/v1/*` | Yes — JWT Bearer |

```
Authorization: Bearer <token>
```

---

## Authentication

### Dev token (only when `JWT_DEV_MODE=true`) — `POST /auth/token`

```json
// request
{ "subject": "dev-user", "organizationId": "3fa85f64-5717-4562-b3fc-2c963f66afa6" }
// 200
{ "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..." }
```

In production, tokens are issued by your identity provider (HMAC256, `JWT_ISSUER`/`JWT_AUDIENCE`). This endpoint is never mounted when `JWT_DEV_MODE` is off (ADR-0005).

---

## Health

| Method | Path | Description |
|---|---|---|
| `GET` | `/health` | General status (compat) |
| `GET` | `/health/live` | Liveness — process alive? |
| `GET` | `/health/ready` | Readiness — `503` if DB unreachable or circuit breaker open |

---

## Simulations

| Method | Path | Description |
|---|---|---|
| `POST` | `/api/v1/simulations` | Create a simulation |
| `GET` | `/api/v1/simulations` | List simulations for an organization (paginated) |
| `GET` | `/api/v1/simulations/{id}` | Get a simulation |
| `POST` | `/api/v1/simulations/{id}/run` | Run one day |
| `GET` | `/api/v1/simulations/{id}/days` | List all daily snapshots |
| `GET` | `/api/v1/simulations/{id}/days/{day}/snapshot` | One day's snapshot |
| `GET` | `/api/v1/simulations/{id}/cfd` | Cumulative flow diagram series |

### `POST /api/v1/simulations` → 201

```json
// request
{ "organizationId": "3fa85f64-…", "wipLimit": 3, "teamSize": 4, "seedValue": 42 }
// 201
{ "simulationId": "a1b2c3d4-…" }
```
Errors: `400` (invalid `wipLimit`/`teamSize`), `404` (org not found), `500`.

### `GET /api/v1/simulations?organizationId=…&page=1&size=20`

Paginated list. `page` ≥ 1, `size` 1..100.

```json
{ "data": [ { "simulationId": "…", "name": "…", "status": "RUNNING", "currentDay": 5 } ],
  "page": 1, "size": 20, "total": 42 }
```

### `GET /api/v1/simulations/{id}` → 200

```json
{ "simulationId": "a1b2c3d4-…", "organizationId": "3fa85f64-…",
  "wipLimit": 3, "teamSize": 4, "seedValue": 42,
  "state": { "currentDay": 5, "status": "RUNNING", "wipLimit": 3, "teamSize": 4, "itemCount": 7 } }
```
Errors: `404`, `500`.

### `POST /api/v1/simulations/{id}/run` → 200

Executes one day applying the given decisions. Deterministic for the same state + decisions + seed.

```json
// request
{ "decisions": [
  { "type": "MOVE_ITEM",  "payload": { "cardId": "card-uuid" } },
  { "type": "BLOCK_ITEM", "payload": { "cardId": "card-uuid", "reason": "Waiting for review" } }
] }
```

| Decision `type` | Meaning | Required payload |
|---|---|---|
| `MOVE_ITEM` | Move a card forward | `cardId` |
| `BLOCK_ITEM` | Block a card | `cardId` (+ optional `reason`) |
| `UNBLOCK_ITEM` | Unblock a card | `cardId` |
| `ADD_ITEM` | Add a card | `title` (+ optional service class) |

```json
// 200
{ "simulationId": "a1b2c3d4-…", "day": 6,
  "metrics": { "throughput": 2, "wipCount": 3, "blockedCount": 1, "avgAgingDays": 4.5 },
  "movements": [ { "type": "MOVED", "cardId": "card-uuid", "day": 6, "reason": "Worker completed effort" } ] }
```
Errors: `400` (invalid decision / malformed body), `404`, `409` (`DayAlreadyExecuted`), `500`.

### `GET /api/v1/simulations/{id}/days` → 200

All daily snapshots, ordered by day: `{ "days": [ { day, throughput, wipCount, blockedCount, avgAgingDays } ] }`.

### `GET /api/v1/simulations/{id}/days/{day}/snapshot` → 200

Same shape as `POST /run`. `day` ≥ 1. Errors: `400`, `404`, `500`.

### `GET /api/v1/simulations/{id}/cfd` → 200

Cumulative flow series: `{ "simulationId": "…", "series": [ { day, throughputCumulative, wipCount, blockedCount } ] }`.

---

## Error format

```json
// validation (400)
{ "errors": ["wipLimit must be greater than 0", "teamSize must be greater than 0"],
  "requestId": "550e8400-…" }
// domain / infrastructure
{ "error": "Simulation not found", "requestId": "550e8400-…" }
```

Stack traces are never returned to the client (ADR-0019); use `requestId` to correlate with logs.

## HTTP status codes

| Code | Meaning |
|---|---|
| `200` / `201` | Success / created |
| `400` | Validation / malformed body |
| `401` | JWT missing/invalid |
| `404` | Not found |
| `409` | Conflict — day already executed |
| `413` | Payload too large (> 1 MB) |
| `429` | Rate limit exceeded (100 req/min per IP) |
| `503` | DB / circuit breaker unavailable |
| `500` | Internal persistence error |

## Rate limiting & headers

Global **100 requests/min per client IP** (first `X-Forwarded-For` if present).

| Header | Direction | Description |
|---|---|---|
| `Authorization: Bearer <token>` | Request | Required on `/api/v1/*` |
| `X-Request-ID` | Request / Response | Correlation id — generated if absent, echoed on every response |
| `API-Version` | Response | `1.0` (ADR-0022) |

## References

[Architecture HTTP API](Architecture-HTTP-API) · [Development Guide](Development-Guide) · [Observability](Observability) · ADR-0005 · ADR-0019 · ADR-0022
