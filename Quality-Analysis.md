# Quality Analysis

Last updated: **June 12, 2026**. ADR-0004 integralmente executado — todos os ciclos P1–P4 concluídos.

**Overall score: 9.3 / 10**

---

## 18-Skill Scorecard

| Skill | Dimensão | Score | Estado atual |
|---|---|---|---|
| `ddd` | Domain Modeling | 9.4 | Domínio alinhado em torno de `Organization`, `Simulation`, `Scenario`, `Board`, `Step`, `Card`. Relações usam OO refs (`BoardRef`, `StepRef`, `SimulationRef`, `ScenarioRef`) — sem atalhos por id em agregados core. `Board` é Aggregate Root real (GAP-I ✅). Domain Events via sealed class `DomainEvent` + `EventPublisherPort` + `MicrometerEventPublisher` (GAP-H ✅). |
| `clean-architecture` | Layering | 9.5 | Fluxo de dependência claro (`http_api → usecases → domain`). Ports em `usecases/repositories/`. ForbiddenImport Detekt impede acesso direto a `Jdbc*Repository` fora do `AppModule` (GAP-S ✅). |
| `screaming-architecture` | Package Intent | 8.5 | Módulos comunicam intenção; rotas agrupadas por capacidade de negócio. |
| `solid-principles` | SOLID | 8.9 | SRP e DIP bem aplicados em use cases e portas. Remoção de paths de compatibilidade reduziu acoplamento. |
| `fp-oo-kotlin` | Functional Kotlin | 9.1 | `Either<DomainError, T>`, modelos imutáveis e validação explícita usados consistentemente. Kotlin 2.4.0 + Arrow-kt 2.2.3. |
| `refactoring` | Code Health | 9.0 | Cleanup de compatibilidade concluído — `Column → Step` (PRs #87–#91), refs por objeto, suite de testes rebuild. |
| `testing-and-observability` | Test Quality | 9.7 | 365 testes (175 domain, 59 usecases, 44 persistence, 87 http_api) com gate JaCoCo ≥ 97%. Property-based testing via Kotest: 22 testes validam invariantes de domínio com 1 000 inputs aleatórios cada. Contract tests Pact JVM 4.6.17: 5 consumer pacts + provider verification (GAP-K ✅). PITest mutation testing no `domain/` (GAP-L ✅) — score 63%, threshold 58%. Domain Events publicados e testados (GAP-H ✅). |
| `kotlin-quality-pipeline` | CI Gates | 9.7 | Detekt 1.23.8 + KtLint 1.5.0 + JaCoCo ≥ 97% + PITest mutation testing + Kotest property testing executados em CI. Codecov integrado. Kotlin 2.4.0 + Ktor 3.5.0 + Java 25 LTS (daemon Java 21). |
| `openapi-quality` | API Docs | 9.0 | Specs OpenAPI completas em todas as rotas — exemplos de body, X-Request-ID em todos os response codes, query/path param examples, Bearer schema (GAP-N ✅). |
| `db-migrations` | Schema Management | 9.1 | Flyway schema coerente com domínio (`steps`, `organizations`). JSONB nativo em `simulation_states.state_json` e `daily_snapshots.snapshot_json` — GAP-M ✅ (ADR-0013, PR #148). Flyway como Kubernetes Job pré-deploy — GAP-Y ✅ (`MigrationMainKt`, `FLYWAY_ENABLED=false`, kustomize secret ref, PR #149). |
| `microservices-modular-monolith` | Module Boundaries | 8.4 | Monólito modular com boundaries claros. Context Map documentado — 3 BCs atuais + 2 candidatos a extração (GAP-T ✅). |
| `local-and-production-environment` | Infra Readiness | 9.0 | Docker multi-stage + docker-compose + Kubernetes manifests maduros. `startupProbe` K8s pendente. |
| `opentelemetry` | Observability | 8.8 | Prometheus + Grafana + Tempo + OTel Java Agent 2.14.0 integrados. `traceId`/`spanId` visíveis no JSON. Pattern texto dev não inclui `traceId` (fix pendente). OpenTelemetry API 1.47.0. |
| `evolutionary-change` | Change Management | 8.8 | Workflow incremental com políticas explícitas, protocolo 1-gap-por-sessão e J-curve tolerances. |
| `adr` | Decision Records | 9.3 | ADR-0005 a ADR-0014 aceitas e vinculadas ao roadmap. ADR-0004 (roadmap de gaps) integralmente executado — todos os ciclos P1–P4 concluídos. ADR-0014: Exposed DSL substituiu JDBC raw em `sql_persistence`. |
| `c4-model` | Architecture Docs | 8.8 | Wiki inclui C4 + diagramas de classes + diagramas de sequência, atualizados após PRs #87–#91. |
| `xp-kanban` | Engineering Practices | 8.7 | WIP limit 1, PR discipline, quality-first merge policy seguidos consistentemente. |
| `definition-of-done` | DoD Compliance | 9.0 | Alta aderência a testes/cobertura/checks antes de merge. |

---

## Cobertura JaCoCo (atual)

Medição em **June 12, 2026** — Kotlin 2.4.0 + Ktor 3.5.0 + Java 25 LTS. 365 testes executados.

| Módulo | Cobertura | Testes |
|---|---|---|
| `domain` | 97.55% | 175 |
| `usecases` | 100.00% | 59 |
| `sql_persistence` | 97.28% | 44 |
| `http_api` | 97.01% | 87 |

> Gate mínimo: **97%** por módulo. `http_api` exclui lambdas sintéticas geradas pelo DSL do Ktor
> (`*RoutesKt$*`, `plugins/*Kt$*`) analogamente a `$inlined$` e `$Companion` — infraestrutura de framework,
> não lógica de negócio. `sql_persistence` exclui `DatabaseFactory.class` (singleton de infraestrutura
> com paths de threading/cleanup não alcançáveis em testes unitários — análogo a `MainKt.class` no `http_api`).

---

## Mutation Testing (PITest)

Foco em `com.kanbanvision.domain.simulation.*` — STRONGER mutators.

| Round | Data | Mortos | Score | Threshold | Ação |
|---|---|---|---|---|---|
| Baseline (GAP-L) | Mar 26, 2026 | 70/182 | 38% | 35% | Estabeleceu infrastructure PITest em CI |
| Round 2 | Jun 11, 2026 | 98/182 | 54% | 45% | Guard tests + métricas com asserções precisas |
| Round 3 | Jun 12, 2026 | 114/182 | **63%** | **58%** | Success paths: block/unblock/addItem + ordering + mixed metrics |

> Reinertsen (*The Principles of Product Development Flow*): sobreviventes concentrados em null-safety guards
> (`payload["cardId"] ?: return`) e lambdas de `calculateMetrics` — difíceis de matar sem injeção de inputs
> inválidos. Score 63% representa cobertura sólida dos caminhos comportamentais principais.

---

## Pontos Fortes

- Terminologia de domínio consistente no código e persistência (`Step`, `Organization`, `CardState`).
- Relações core com OO refs — sem shortcuts por string id em agregados.
- Gates de CI robustos: Detekt + KtLint + JaCoCo ≥ 97% + PITest mutation testing (63%, threshold 58%) + Kotest property tests + Codecov.
- 365 testes: unitários puros, property-based (Kotest), integração (zonky), rota (Ktor testApplication), contrato (Pact).
- Domain Events completos: `DomainEvent` sealed class + `EventPublisherPort` + `MicrometerEventPublisher`.
- Contract tests Pact JVM 4.6.17: 5 consumer pacts + provider verification + CI archiving.
- Comportamento determinístico da simulação reforçado por seeding estável de workers.
- Baseline de observabilidade completo: métricas, traces, logs estruturados e correlação de requests.
- Stack atualizado: Kotlin 2.4.0, Ktor 3.5.0, Java 25 LTS, MockK 1.14.9, Detekt 1.23.8, Arrow-kt 2.2.3.
- OpenAPI completo: exemplos concretos, X-Request-ID em todos os response codes, Bearer schema.
- Context Map documentado: 3 bounded contexts identificados com padrões de integração.

---

## Roadmap de Gaps (ADR-0004)

### P3 — Domínio (concluído)

| Gap | Tipo | Status | Descrição |
|---|---|---|---|
| GAP-J | M | ✅ Done | Analytics API: paginação + série temporal + CFD endpoint — PR #103 |
| GAP-H | E | ✅ Done | Domain Events / CP5 Feedback Loops — `DomainEvent` sealed class, `EventPublisherPort`, `MicrometerEventPublisher` — PR #134 |
| GAP-K | E | ✅ Done | Contract Tests Pact JVM 4.6.17 — 5 consumer pacts + provider verification — PR #135 |

### P4 — Excelência (concluído)

| Gap | Tipo | Status | Descrição |
|---|---|---|---|
| GAP-T | N | ✅ Done | Context Map: 3 BCs atuais + 2 candidatos a extração (PR #105) |
| GAP-X | N | ✅ Done | ServiceClass: DATE_DRIVEN + INTANGIBLE — 4 classes de serviço (PR #106) |
| GAP-N | N | ✅ Done | OpenAPI: exemplos + X-Request-ID + query/path params + Bearer schema (PR #107) |
| GAP-L | M | ✅ Done | PITest mutation testing — baseline 38%, threshold 35% (PR #111). Score elevado a 63% threshold 58% (PRs #157, #158) |
| GAP-R | E | ~~Descartado~~ | Domain API Build Module — condição não atingida (build 16s < threshold 2min) |
| GAP-M | E | ✅ Done | JSONB nativo em simulation_states + daily_snapshots (ADR-0013, PR #148) |
| GAP-Y | M | ✅ Done | Flyway como Kubernetes Job pré-deploy — `MigrationMainKt`, `FLYWAY_ENABLED=false` (PR #149) |

### Fixes pendentes

| Fix | Descrição |
|---|---|
| startupProbe | Adicionar ao `k8s/03-deployment.yml` |
| traceId text appender | Adicionar `traceId`/`spanId` ao pattern texto do logback |

---

## Próximos Passos

Todos os gaps do ADR-0004 foram concluídos. Os itens abaixo são melhorias incrementais sem bloqueio de produção:

| Tópico | Estado atual | Ação sugerida |
|---|---|---|
| Mutation score | 63% (114/182) no SimulationEngine | Restantes concentrados em null-guards e lambdas bytecode — progressão para 70%+ requer injeção de inputs inválidos |
| startupProbe K8s | Ausente no `k8s/03-deployment.yml` | Fix simples — próximo PR |
| traceId no appender de texto | Pattern dev não inclui `traceId`/`spanId` | Fix simples — logback.xml |
| GAP-R | Descartado por condição de ativação (build 16s) | Reativar se build > 2min após novo módulo Gradle |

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
| Stack upgrade | Kotlin 2.4.0, Ktor 3.5.0, Java 25 LTS, Arrow-kt 2.2.3 — qualidade mantida ≥ 97% |
| Domínio (P3 completo) | Domain Events (GAP-H), Contract Tests Pact (GAP-K) — P3 100% concluído |
| Property testing | Kotest property-based testing — 22 testes, 1 000 iterações cada, invariantes de domínio |
| Excelência (P4 completo) | JSONB nativo (GAP-M, ADR-0013), Flyway K8s Job (GAP-Y), Exposed DSL (ADR-0014) — ADR-0004 100% executado |
| Quality gate 97% | JaCoCo threshold elevado para 97% em todos os módulos — gate mais rigoroso do que na ADR original |
| Mutation testing rounds 2–3 | Score PITest 38% → 54% → 63% (114/182 killed), threshold 35% → 45% → 58%. 365 testes. Deps: Exposed 1.3.0, Flyway 12.8.1, codecov-action v7 |