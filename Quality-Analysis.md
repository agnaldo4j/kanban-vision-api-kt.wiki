# Quality Analysis

Last updated: **March 26, 2026**.

**Overall score: 9.0 / 10**

---

## 18-Skill Scorecard

| Skill | Dimensão | Score | Estado atual |
|---|---|---|---|
| `ddd` | Domain Modeling | 9.2 | Domínio alinhado em torno de `Organization`, `Simulation`, `Scenario`, `Board`, `Step`, `Card`. Relações usam OO refs (`BoardRef`, `StepRef`, `SimulationRef`, `ScenarioRef`) — sem atalhos por id em agregados core. `Board` é Aggregate Root real (GAP-I ✅). |
| `clean-architecture` | Layering | 9.5 | Fluxo de dependência claro (`http_api → usecases → domain`). Ports em `usecases/repositories/`. ForbiddenImport Detekt impede acesso direto a `Jdbc*Repository` fora do `AppModule` (GAP-S ✅). |
| `screaming-architecture` | Package Intent | 8.5 | Módulos comunicam intenção; rotas agrupadas por capacidade de negócio. |
| `solid-principles` | SOLID | 8.9 | SRP e DIP bem aplicados em use cases e portas. Remoção de paths de compatibilidade reduziu acoplamento. |
| `fp-oo-kotlin` | Functional Kotlin | 9.1 | `Either<DomainError, T>`, modelos imutáveis e validação explícita usados consistentemente. Kotlin 2.3.0 + Arrow-kt 2.0.1. |
| `refactoring` | Code Health | 9.0 | Cleanup de compatibilidade concluído — `Column → Step` (PRs #87–#91), refs por objeto, suite de testes rebuild. |
| `testing-and-observability` | Test Quality | 9.5 | Cobertura unitária/integração/rota com gate JaCoCo ≥ 96%. Suite comportamental reconstruída com foco em OO/FP (PR #89). PITest mutation testing integrado no `domain/` — Reinertsen: 38% mutation score vs 97% line coverage revelou gaps de asserção no SimulationEngine (GAP-L ✅). |
| `kotlin-quality-pipeline` | CI Gates | 9.7 | Detekt 1.23.8 + KtLint + JaCoCo ≥ 96% + PITest mutation testing executados em CI (`testAll` + `domain:pitest`). Codecov integrado. Kotlin 2.3.0 + Ktor 3.4.1 (#118). |
| `openapi-quality` | API Docs | 9.0 | Specs OpenAPI completas em todas as rotas — exemplos de body, X-Request-ID em todos os response codes, query/path param examples, Bearer schema (GAP-N ✅). |
| `db-migrations` | Schema Management | 8.8 | Flyway schema coerente com domínio (`steps`, `organizations`). Blobs JSON em `simulation_states` e `daily_snapshots` — evolução pendente (GAP-M). |
| `microservices-modular-monolith` | Module Boundaries | 8.4 | Monólito modular com boundaries claros. Context Map documentado — 3 BCs atuais + 2 candidatos a extração (GAP-T ✅). |
| `local-and-production-environment` | Infra Readiness | 9.0 | Docker multi-stage + docker-compose + Kubernetes manifests maduros. `startupProbe` K8s pendente. |
| `opentelemetry` | Observability | 8.8 | Prometheus + Grafana + Tempo + OTel Java Agent 2.14.0 integrados. `traceId`/`spanId` visíveis no JSON. Pattern texto dev não inclui `traceId` (fix pendente). OpenTelemetry API 1.47.0. |
| `evolutionary-change` | Change Management | 8.8 | Workflow incremental com políticas explícitas, protocolo 1-gap-por-sessão e J-curve tolerances. |
| `adr` | Decision Records | 9.0 | ADR-0004 a ADR-0009 ativas e vinculadas ao roadmap. ADR-0010 a ADR-0013 pendentes. |
| `c4-model` | Architecture Docs | 8.8 | Wiki inclui C4 + diagramas de classes + diagramas de sequência, atualizados após PRs #87–#91. |
| `xp-kanban` | Engineering Practices | 8.7 | WIP limit 1, PR discipline, quality-first merge policy seguidos consistentemente. |
| `definition-of-done` | DoD Compliance | 9.0 | Alta aderência a testes/cobertura/checks antes de merge. |

---

## Cobertura JaCoCo (atual)

Medição em **March 26, 2026** — Kotlin 2.3.0 + Ktor 3.4.1 + exclusões de lambdas sintéticas de DSL.

| Módulo | Cobertura |
|---|---|
| `domain` | 97.10% |
| `usecases` | 100.00% |
| `sql_persistence` | 98.17% |
| `http_api` | 96.48% |

> Gate mínimo: **96%** por módulo. `http_api` exclui lambdas sintéticas geradas pelo DSL do Ktor
> (`*RoutesKt$*`, `plugins/*Kt$*`) analogamente a `$inlined$` e `$Companion` — infraestrutura de framework,
> não lógica de negócio.

---

## Mutation Testing (PITest)

Medição inicial em **March 26, 2026** — foco em `com.kanbanvision.domain.simulation.*`.

| Métrica | Valor | Observação |
|---|---|---|
| Mutantes gerados | 182 | STRONGER mutators |
| Mutantes mortos | 70 | 38% kill rate |
| Score de mutação | **38%** | Baseline — Reinertsen: line coverage ≠ assertion quality |
| Threshold atual | 35% | Progressivo — elevar conforme asserções melhoram |

> Reinertsen (*The Principles of Product Development Flow*): sobreviventes revelam asserções fracas
> em lógica de fila e WIP do `SimulationEngine`. GAP-L estabeleceu o baseline; elevar threshold
> gradualmente como parte dos próximos ciclos de qualidade.

---

## Pontos Fortes

- Terminologia de domínio consistente no código e persistência (`Step`, `Organization`, `CardState`).
- Relações core com OO refs — sem shortcuts por string id em agregados.
- Gates de CI robustos: Detekt + KtLint + JaCoCo ≥ 96% + PITest mutation testing + Codecov.
- Comportamento determinístico da simulação reforçado por seeding estável de workers.
- Baseline de observabilidade completo: métricas, traces, logs estruturados e correlação de requests.
- Stack atualizado: Kotlin 2.3.0, Ktor 3.4.1, MockK 1.14.9, Detekt 1.23.8.
- OpenAPI completo: exemplos concretos, X-Request-ID em todos os response codes, Bearer schema.
- Context Map documentado: 3 bounded contexts identificados com padrões de integração.

---

## Roadmap de Gaps (ADR-0004)

### P3 — Domínio (em andamento)

| Gap | Tipo | Status | Descrição |
|---|---|---|---|
| GAP-J | M | ✅ Done | Analytics API: paginação + série temporal + CFD endpoint |
| GAP-H | E | ⏳ Backlog | Domain Events — CP5 feedback loops (ADR-0010 necessária) |
| GAP-K | E | ⏳ Backlog | Contract Tests Pact (ADR-0011 necessária) |

### P4 — Excelência (parcialmente concluído)

| Gap | Tipo | Status | Descrição |
|---|---|---|---|
| GAP-T | N | ✅ Done | Context Map: 3 BCs atuais + 2 candidatos a extração (PR #105) |
| GAP-X | N | ✅ Done | ServiceClass: DATE_DRIVEN + INTANGIBLE — 4 classes de serviço (PR #106) |
| GAP-N | N | ✅ Done | OpenAPI: exemplos + X-Request-ID + query/path params + Bearer schema (PR #107) |
| GAP-L | M | ✅ Done | PITest mutation testing — baseline 38%, threshold 35% (PR #111) |
| GAP-R | E | ⏳ Backlog | Domain API Build Module — ativar apenas quando build > 2min |
| GAP-M | E | ⏳ Backlog | Schema boundaries PostgreSQL (ADR-0013) |

### Fixes pendentes

| Fix | Descrição |
|---|---|
| startupProbe | Adicionar ao `k8s/03-deployment.yml` |
| traceId text appender | Adicionar `traceId`/`spanId` ao pattern texto do logback |

---

## Principais Pontos de Melhoria

| Tópico | Gap atual | Próximo passo |
|---|---|---|
| Mutation score | Baseline 38% no SimulationEngine | Melhorar asserções de fila/WIP — elevar threshold gradualmente |
| Domain Events | Transições de estado explícitas mas sem event model | GAP-H: ADR-0010 + implementação |
| Schema boundaries | Blobs JSON em `simulation_states` — evolução pendente | GAP-M: ADR-0013 + schema dedicado |
| startupProbe K8s | Ausente no `k8s/03-deployment.yml` | Fix simples — próximo PR |

---

## Referência do Roadmap

- [ADR-0004 — Avaliação de Qualidade e Gaps Priorizados](https://github.com/agnaldo4j/kanban-vision-api-kt/blob/main/adr/ADR-0004-avaliacao-qualidade-gaps-priorizados.md)

Use esta página como snapshot de execução. ADR-0004 é a fonte de decisões e histórico.

---

## Evolution Snapshot

| Período | Resultado principal |
|---|---|
| Ciclos iniciais | Baseline de arquitetura, testes, qualidade estática |
| Hardening (P1) | Auth JWT, health check real, graceful shutdown |
| Operações (P2) | Métricas, rate limit, logs JSON, Docker, K8s, CI/CD, alertas Grafana |
| Domínio (P3 parcial) | OTel Agent, SimulationEnginePort, ForbiddenImport rule, Board Aggregate Root |
| Refactors #87–#91 | Column→Step, OO refs, suite comportamental rebuild — domínio mais expressivo |
| Documentação | Wiki alinhado com código atual, C4 + class + sequence diagrams |
| Excelência (P4 parcial) | Context Map, ServiceClass 4 classes, OpenAPI completo, PITest mutation baseline |
| Stack upgrade | Kotlin 2.3.0, Ktor 3.4.1, Detekt 1.23.8, MockK 1.14.9 — qualidade mantida ≥ 96% |