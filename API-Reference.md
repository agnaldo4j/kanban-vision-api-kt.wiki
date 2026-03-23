# API Reference

Interactive docs: **http://localhost:8080/swagger**

OpenAPI JSON: **http://localhost:8080/api.json**

---

## Base Paths

| Tipo | Path | Auth |
|---|---|---|
| Health checks | `/health/*` | Não |
| Dev auth | `/auth/token` | Não (apenas com `JWT_DEV_MODE=true`) |
| API protegida | `/api/v1/*` | Sim — JWT Bearer |

```
Authorization: Bearer <token>
```

---

## Autenticação

### Obter token de dev (somente `JWT_DEV_MODE=true`)

`POST /auth/token`

**Request:**
```json
{
  "subject": "dev-user",
  "organizationId": "org-123"
}
```

**Response `200`:**
```json
{
  "token": "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9..."
}
```

---

## Endpoints

### Health

| Método | Path | Auth | Descrição |
|---|---|---|---|
| `GET` | `/health` | Não | Status geral da aplicação |
| `GET` | `/health/live` | Não | Liveness probe — o processo está vivo? |
| `GET` | `/health/ready` | Não | Readiness probe — DB acessível? |

**Response `/health/ready` (DB ok):**
```json
{ "status": "ready" }
```

**Response `/health/ready` (DB indisponível): `503 Service Unavailable`**

---

### Simulations

| Método | Path | Auth | Descrição |
|---|---|---|---|
| `POST` | `/api/v1/simulations` | Sim | Criar simulação |
| `GET` | `/api/v1/simulations/{simulationId}` | Sim | Obter simulação pelo id |
| `POST` | `/api/v1/simulations/{simulationId}/run` | Sim | Executar um dia de simulação |
| `GET` | `/api/v1/simulations/{simulationId}/days/{day}/snapshot` | Sim | Obter snapshot de métricas de um dia |

---

#### `POST /api/v1/simulations`

Cria uma nova simulação Kanban para uma organização existente.

**Request:**
```json
{
  "organizationId": "3fa85f64-5717-4562-b3fc-2c963f66afa6",
  "wipLimit": 3,
  "teamSize": 4,
  "seedValue": 42
}
```

**Response `201 Created`:**
```json
{
  "simulationId": "a1b2c3d4-e5f6-7890-abcd-ef1234567890"
}
```

**Erros possíveis:**

| Código | Situação |
|---|---|
| `400` | `wipLimit` ou `teamSize` inválidos |
| `404` | `organizationId` não encontrado |
| `500` | Erro de persistência |

---

#### `GET /api/v1/simulations/{simulationId}`

Retorna a simulação e seu estado atual.

**Response `200`:**
```json
{
  "simulationId": "a1b2c3d4-...",
  "organizationId": "3fa85f64-...",
  "wipLimit": 3,
  "teamSize": 4,
  "seedValue": 42,
  "state": {
    "currentDay": 5,
    "status": "RUNNING"
  }
}
```

**Erros possíveis:**

| Código | Situação |
|---|---|
| `404` | Simulação não encontrada |
| `500` | Erro de persistência |

---

#### `POST /api/v1/simulations/{simulationId}/run`

Executa um dia de simulação aplicando as decisões fornecidas. O resultado é determinístico para o mesmo estado + decisões + seed.

**Request:**
```json
{
  "decisions": [
    {
      "type": "MOVE_ITEM",
      "payload": {
        "cardId": "card-uuid"
      }
    },
    {
      "type": "BLOCK_ITEM",
      "payload": {
        "cardId": "card-uuid",
        "reason": "Waiting for review"
      }
    }
  ]
}
```

**Tipos de decisão disponíveis:**

| Tipo | Descrição |
|---|---|
| `MOVE_ITEM` | Move um card para o próximo step |
| `BLOCK_ITEM` | Bloqueia um card |
| `UNBLOCK_ITEM` | Desbloqueia um card |
| `ADD_ITEM` | Adiciona um card ao board |

**Response `200`:**
```json
{
  "simulationId": "a1b2c3d4-...",
  "day": 6,
  "metrics": {
    "throughput": 2,
    "wipCount": 3,
    "blockedCount": 1,
    "avgAgingDays": 4.5
  },
  "movements": [
    {
      "type": "MOVED",
      "cardId": "card-uuid",
      "day": 6,
      "reason": "Worker completed effort"
    }
  ]
}
```

**Erros possíveis:**

| Código | Situação |
|---|---|
| `400` | Tipo de decisão inválido ou body malformado |
| `404` | Simulação não encontrada |
| `409` | Dia já executado (`DayAlreadyExecuted`) |
| `500` | Erro de persistência |

---

#### `GET /api/v1/simulations/{simulationId}/days/{day}/snapshot`

Retorna o snapshot de métricas e movimentações de um dia específico.

**Path params:**
- `simulationId` — UUID da simulação
- `day` — número inteiro ≥ 1

**Response `200`:** mesma estrutura do `POST /run`.

**Erros possíveis:**

| Código | Situação |
|---|---|
| `400` | `day` não é inteiro válido |
| `404` | Simulação ou snapshot não encontrado |
| `500` | Erro de persistência |

---

## Formato de Erro

**Erro de validação (`400`):**
```json
{
  "errors": ["wipLimit must be greater than 0", "teamSize must be greater than 0"],
  "requestId": "550e8400-e29b-41d4-a716-446655440000"
}
```

**Erro de domínio / infraestrutura:**
```json
{
  "error": "Simulation not found",
  "requestId": "550e8400-e29b-41d4-a716-446655440000"
}
```

---

## Status HTTP

| Código | Significado |
|---|---|
| `200` | Sucesso |
| `201` | Recurso criado |
| `400` | Erro de validação / body malformado |
| `401` | JWT ausente ou inválido |
| `404` | Recurso não encontrado |
| `409` | Conflito — dia já executado |
| `429` | Rate limit excedido (100 req/min por IP) |
| `500` | Erro interno de persistência |

---

## Rate Limiting

Global: **100 requisições/minuto por IP do cliente**.

Usa `X-Forwarded-For` quando presente (proxy/load balancer).

---

## Headers

| Header | Direção | Descrição |
|---|---|---|
| `Authorization: Bearer <token>` | Request | JWT obrigatório em rotas protegidas |
| `X-Request-ID` | Request / Response | ID de correlação — gerado se ausente; retornado em toda resposta |