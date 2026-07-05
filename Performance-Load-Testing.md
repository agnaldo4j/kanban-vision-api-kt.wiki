# Performance & Load Testing (k6)

> Decisão: [ADR-0027](https://github.com/agnaldo4j/kanban-vision-api-kt/blob/main/adr/ADR-0027-load-tests-k6-baseline-p95.md) · Entrega: GAP-AR (PRs [#224](https://github.com/agnaldo4j/kanban-vision-api-kt/pull/224), [#225](https://github.com/agnaldo4j/kanban-vision-api-kt/pull/225)) · Ciclo P6

Primeira medição de performance efficiency do projeto (era a única característica ISO/IEC 25010 sem medição). Scripts k6 versionados em `load/`, baseline p95/throughput versionado em `docs/quality/` — **nunca gate de PR** (runners compartilhados dão latência ruidosa; um gate flaky corrói a confiança no CI).

---

## Baseline vigente (2026-07)

Fonte da verdade: [`docs/quality/performance-baseline-2026-07.md`](https://github.com/agnaldo4j/kanban-vision-api-kt/blob/main/docs/quality/performance-baseline-2026-07.md) (ambiente, parâmetros e reprodução).

| Métrica | Valor |
|---|---|
| Throughput | **1.644 req/s** (394.681 requests, 20 VUs, 4min) |
| Falhas | **0,00%** |
| p95 geral | **22 ms** |

| Endpoint (p95) | Valor | Threshold |
|---|---|---|
| create | 13,8 ms | < 300 ms |
| run_day | 21,5 ms | < 500 ms |
| snapshot | 7,5 ms | < 300 ms |
| cfd | 7,7 ms | < 300 ms |
| list | **32,0 ms** | < 300 ms |

> `list` é o endpoint mais caro e cresce com o volume acumulado — primeiro candidato a paginação se subir em medições futuras.

## O script — `load/simulation-journey.js`

**Jornada por iteração** (~10 requests): token dev → `POST /api/v1/simulations` → 5× `POST .../run` → `GET .../days` → `GET .../days/1/snapshot` → `GET .../cfd` → `GET /api/v1/simulations?organizationId=`.

| Perfil | Carga | Uso |
|---|---|---|
| `smoke` (default) | 1 VU, 30s | validar script/ambiente; workflow de CI |
| `baseline` | ramp 0→20 VUs, 4min | medição oficial |

**Decisões de design:**
- **1 iteração = 1 cliente**: o rate limit da API (100 req/min) é chaveado pelo primeiro IP do `X-Forwarded-For`; cada iteração usa um XFF único — medimos a capacidade do servidor sob N clientes, não o limitador.
- **Fail fast**: perfil inválido falha no init; token ≠ 200 aborta o teste; falha em um `run day` encerra a iteração (queries derivadas não contaminam o p95).
- **Thresholds são sinal executável, não gate**: alterar um threshold exige nova medição documentada em `docs/quality/` (Confirmation da ADR-0027).

## Como rodar localmente

```bash
# 1. Stack completo com dev auth
JWT_DEV_MODE=true GRAFANA_ADMIN_PASSWORD=admin docker compose up --build -d

# 2. Seed da organização (não há rota nem migration de criação)
docker compose exec -T postgres psql -U kanban -d kanbanvision -c \
  "INSERT INTO organizations (id, name) VALUES ('11111111-1111-4111-8111-111111111111', 'k6-load-org') ON CONFLICT (id) DO NOTHING;"

# 3. Rodar (brew install k6, uma vez)
k6 run load/simulation-journey.js                    # smoke
k6 run -e PROFILE=baseline load/simulation-journey.js # medição oficial
```

## Workflow manual no CI

`Actions → Load Test (manual)` (`.github/workflows/load-test.yml`, `workflow_dispatch`): escolhe o perfil, sobe o compose, seeda a organização, roda o k6 e publica `k6-summary.json` como artifact (30 dias). Recomendado antes de release/tag. Números de runner compartilhado servem como smoke — **o baseline oficial é sempre local**.

## Histórico — o que o primeiro baseline encontrou

A primeira medição exigiu consertar o runtime do fat JAR, quebrado sem que nenhum gate visse (o CI constrói a imagem mas nunca a executa): OTel agent defasado vs logback, `application.conf` não carregado (embeddedServer programático), Flyway sem plugins (merge de service files, KTOR-8987), logback mudo (`<if>`/Janino removido no 1.5.x) e wiring Koin sem bind de interface. Detalhes e fixes: [PR #225](https://github.com/agnaldo4j/kanban-vision-api-kt/pull/225). Lição registrada para o próximo ciclo: smoke test da imagem no CI fecharia essa classe de bug.

## Referências

[k6 docs](https://grafana.com/docs/k6/latest/) · [Observability](Observability) (Grafana/Prometheus do compose) · [Quality Analysis](Quality-Analysis) · [Operations](Operations)
