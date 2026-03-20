# API Reference

Interactive docs: **http://localhost:8080/swagger**

OpenAPI JSON: **http://localhost:8080/api.json**

---

## Base Paths

- Public health endpoints: `/health/*`
- Dev auth endpoint (only with `JWT_DEV_MODE=true`): `/auth/token`
- Protected API endpoints: `/api/v1/*`

All `/api/v1/*` routes require JWT Bearer token.

```
Authorization: Bearer <token>
```

---

## Authentication

### Issue dev token (dev mode only)

`POST /auth/token`

Request:
```json
{
  "subject": "dev-user",
  "organizationId": "org-123"
}
```

Response:
```json
{
  "token": "eyJ..."
}
```

---

## Endpoints

### Health

| Method | Path | Auth | Description |
|---|---|---|---|
| `GET` | `/health` | No | Compatibility health endpoint |
| `GET` | `/health/live` | No | Liveness probe |
| `GET` | `/health/ready` | No | Readiness probe (checks DB) |

### Boards

| Method | Path | Auth | Description |
|---|---|---|---|
| `POST` | `/api/v1/boards` | Yes | Create board |
| `GET` | `/api/v1/boards/{id}` | Yes | Get board by id |

Request `POST /api/v1/boards`:
```json
{
  "name": "My Board"
}
```

### Columns (compatibility)

| Method | Path | Auth | Description |
|---|---|---|---|
| `POST` | `/api/v1/columns` | Yes | Create column (compatibility route) |
| `GET` | `/api/v1/columns/{id}` | Yes | Get column by id |
| `GET` | `/api/v1/boards/{boardId}/columns` | Yes | List board columns |

Request `POST /api/v1/columns`:
```json
{
  "boardId": "board-uuid",
  "name": "Development",
  "requiredAbility": "DEVELOPER"
}
```

### Steps (preferred)

| Method | Path | Auth | Description |
|---|---|---|---|
| `POST` | `/api/v1/steps` | Yes | Create step |
| `GET` | `/api/v1/steps/{id}` | Yes | Get step by id |
| `GET` | `/api/v1/boards/{boardId}/steps` | Yes | List board steps |

Request `POST /api/v1/steps`:
```json
{
  "boardId": "board-uuid",
  "name": "Test",
  "requiredAbility": "TESTER"
}
```

### Cards

| Method | Path | Auth | Description |
|---|---|---|---|
| `POST` | `/api/v1/cards` | Yes | Create card |
| `GET` | `/api/v1/cards/{id}` | Yes | Get card by id |
| `PATCH` | `/api/v1/cards/{id}/move` | Yes | Move card |

Request `POST /api/v1/cards`:
```json
{
  "columnId": "step-or-column-uuid",
  "title": "Fix login bug",
  "description": "Optional"
}
```

Request `PATCH /api/v1/cards/{id}/move`:
```json
{
  "columnId": "target-step-or-column-uuid",
  "position": 1
}
```

### Scenarios

| Method | Path | Auth | Description |
|---|---|---|---|
| `POST` | `/api/v1/scenarios` | Yes | Create scenario |
| `GET` | `/api/v1/scenarios/{scenarioId}` | Yes | Get scenario |
| `POST` | `/api/v1/scenarios/{scenarioId}/run` | Yes | Run one simulation day |
| `GET` | `/api/v1/scenarios/{scenarioId}/days/{day}/snapshot` | Yes | Get day snapshot |
| `GET` | `/api/v1/scenarios/{scenarioId}/days/{day}/movements` | Yes | Get day movements |
| `GET` | `/api/v1/scenarios/{scenarioId}/metrics?fromDay={n}&toDay={m}` | Yes | Get metrics range |

Request `POST /api/v1/scenarios`:
```json
{
  "organizationId": "org-uuid",
  "wipLimit": 3,
  "teamSize": 4,
  "seedValue": 42
}
```

Request `POST /api/v1/scenarios/{scenarioId}/run`:
```json
{
  "decisions": [
    {
      "type": "MOVE_ITEM",
      "payload": {
        "cardId": "card-uuid"
      }
    }
  ]
}
```

Notes:
- `run day` uses the `seedValue` defined when the scenario was created.
- For same scenario state + same decisions + same seed, simulation output is deterministic.

---

## Error Responses

Validation errors:
```json
{
  "errors": ["Name must not be blank"],
  "requestId": "req-uuid"
}
```

Domain/infrastructure errors:
```json
{
  "error": "Board not found",
  "requestId": "req-uuid"
}
```

Common statuses:

| HTTP | Meaning |
|---|---|
| `400` | Validation error / malformed payload |
| `401` | Missing or invalid JWT |
| `404` | Resource not found |
| `409` | Day already executed |
| `429` | Rate limit exceeded |
| `500` | Internal persistence/server error |

---

## Rate Limiting

Global rate limit: **100 requests/minute per client IP**.

`X-Forwarded-For` is used when present.
