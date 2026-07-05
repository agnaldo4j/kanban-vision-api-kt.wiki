# Quality Analysis

Last updated: **July 5, 2026**. **Ciclo P6 completo** (origem: [auditoria 2026-07](https://github.com/agnaldo4j/kanban-vision-api-kt/blob/main/docs/quality/audit-2026-07.md), snapshot ISO/IEC 25010; PRs #213–#225): GAP-AN ✅ (Detekt 2 + daemon Java 25, ADR-0024) → GAP-AO ✅ (SBOM + SCA, ADR-0025 — [Security Supply Chain](Security-Supply-Chain)) → GAP-AP ✅ (PITest em `usecases`) → GAP-AQ ✅ (Konsist, ADR-0026 — [Architecture Fitness Functions](Architecture-Fitness-Functions)) → GAP-AR ✅ (k6 + baseline p95, ADR-0027 — [Performance Load Testing](Performance-Load-Testing)). Próximo ciclo exige nova auditoria.

**Overall score: 9.4 / 10** _(scorecard 18 skills medido em 2026-06-19; a medição vigente por dimensão ISO 25010 vive em `docs/quality/`)_

---

## 18-Skill Scorecard

| Skill | Dimensão | Score | Estado atual |
|---|---|---|---|
| `ddd` | Domain Modeling | 9.5 | Domínio alinhado em torno de `Organization`, `Simulation`, `Scenario`, `Board`, `Step`, `Card`. Relações usam OO refs (`BoardRef`, `StepRef`, `SimulationRef`, `ScenarioRef`) — sem atalhos por id em agregados core. `Board` é Aggregate Root real (GAP-I ✅). Domain Events via sealed class `DomainEvent` + `EventPublisherPort` + `MicrometerEventPublisher` (GAP-H ✅). `Decision` como sealed interface hierárquica — padrão DDD value object com type-safety garantida pelo compilador (GAP-AD ✅). |
| `clean-architecture` | Layering | 9.5 | Fluxo de dependência claro (`http_api → usecases → domain`). Ports em `usecases/repositories/`. ForbiddenImport Detekt impede acesso direto a `Jdbc*Repository` fora do `AppModule` (GAP-S ✅). |
| `screaming-architecture` | Package Intent | 9.0 | Módulos comunicam intenção; rotas agrupadas por capacidade de negócio. `Decision` sealed hierarchy expressa domínio de simulação no nível de tipo (GAP-AD ✅). `domain/model/` sub-dividido em `kanban/`, `organization/`, `simulation/` — 27 classes organizadas por contexto semântico; `Refs.kt` retém apenas os 4 value types de referência sem ciclo de pacotes (GAP-AE ✅, PR #171). |
| `solid-principles` | SOLID | 8.9 | SRP e DIP bem aplicados em use cases e portas. Remoção de paths de compatibilidade reduziu acoplamento. |
| `fp-oo-kotlin` | Functional Kotlin | 9.5 | `Either<DomainError, T>`, modelos imutáveis e validação explícita usados consistentemente. Kotlin 2.4.0 + Arrow-kt 2.2.3. ADR-0018 ✅ implementada: `orderTodoByPriority` 4 classes Burrows (GAP-AA), `Card.consumeEffort` pura sem default `Instant.now()` (GAP-AB), `SimulationEngine` pipeline imutável `Pair<List<Card>, List<Movement>>` sem `MutableList` partilhada (GAP-AC), `Decision` sealed hierarchy elimina 4 null-guards `payload["key"] ?: return` (GAP-AD). |
| `refactoring` | Code Health | 9.0 | Cleanup de compatibilidade concluído — `Column → Step` (PRs #87–#91), refs por objeto, suite de testes rebuild. |
| `testing-and-observability` | Test Quality | 9.7 | 390 testes (175 domain, 59 usecases, 44 persistence, 112 http_api) com gate JaCoCo ≥ 97%. Property-based testing via Kotest: 22 testes validam invariantes de domínio com 1 000 inputs aleatórios cada. Contract tests Pact JVM 4.6.17: 5 consumer pacts + provider verification (GAP-K ✅). PITest mutation testing no `domain/` (GAP-L ✅) — score 68% (129/188 killed), threshold 58%. Domain Events publicados e testados (GAP-H ✅). ADR-0018: null-guards eliminados → 15 novos mutantes mortos. |
| `kotlin-quality-pipeline` | CI Gates | 9.7 | Detekt 2.0.0-alpha.5 + KtLint 1.5.0 + JaCoCo ≥ 97% + PITest (gates 58%/55%) + Konsist + Kotest property testing executados em CI. Codecov integrado. Kotlin 2.4.0 + Ktor 3.5.1 + Java 25 LTS único (daemon incluso — ADR-0024). |
| `openapi-quality` | API Docs | 9.0 | Specs OpenAPI completas em todas as rotas — exemplos de body, X-Request-ID em todos os response codes, query/path param examples, Bearer schema (GAP-N ✅). |
| `db-migrations` | Schema Management | 9.1 | Flyway schema coerente com domínio (`steps`, `organizations`). JSONB nativo em `simulation_states.state_json` e `daily_snapshots.snapshot_json` — GAP-M ✅ (ADR-0013, PR #148). Flyway como Kubernetes Job pré-deploy — GAP-Y ✅ (`MigrationMainKt`, `FLYWAY_ENABLED=false`, kustomize secret ref, PR #149). |
| `microservices-modular-monolith` | Module Boundaries | 8.4 | Monólito modular com boundaries claros. Context Map documentado — 3 BCs atuais + 2 candidatos a extração (GAP-T ✅). |
| `local-and-production-environment` | Infra Readiness | 9.1 | Docker multi-stage + docker-compose + Kubernetes manifests maduros. `startupProbe` presente no Deployment (`failureThreshold: 12`, `periodSeconds: 5`, `httpGet /health/live`). |
| `opentelemetry` | Observability | 8.9 | Prometheus + Grafana + Tempo + OTel Java Agent 2.29.0 integrados. `traceId`/`spanId` visíveis no JSON e no pattern texto dev (`[tid=%X{traceId}] [sid=%X{spanId}]`). OpenTelemetry API 1.63.0. |
| `evolutionary-change` | Change Management | 8.8 | Workflow incremental com políticas explícitas, protocolo 1-gap-por-sessão e J-curve tolerances. |
| `adr` | Decision Records | 9.5 | ADR-0005 a ADR-0018 aceitas e vinculadas ao roadmap. ADR-0004 (roadmap de gaps) integralmente executado — todos os ciclos P1–P4 concluídos. ADR-0014: Exposed DSL substituiu JDBC raw em `sql_persistence`. ADR-0018 ✅ implementada — GAP-AA #160, GAP-AB #166, GAP-AC #168, GAP-AD #169 (concluída 2026-06-19). |
| `c4-model` | Architecture Docs | 8.8 | Wiki inclui C4 + diagramas de classes + diagramas de sequência, atualizados após PRs #87–#91. |
| `xp-kanban` | Engineering Practices | 8.7 | WIP limit 1, PR discipline, quality-first merge policy seguidos consistentemente. |
| `definition-of-done` | DoD Compliance | 9.0 | Alta aderência a testes/cobertura/checks antes de merge. |

---

## Cobertura JaCoCo (atual)

Medição em **June 19, 2026** — Kotlin 2.4.0 + Ktor 3.5.0 + Java 25 LTS. 390 testes executados.

| Módulo | Cobertura | Testes |
|---|---|---|
| `domain` | 97.85% | 175 |
| `usecases` | 100.00% | 59 |
| `sql_persistence` | 97.14% | 44 |
| `http_api` | 97.07% | 112 |

> Gate mínimo: **97%** por módulo. `http_api` exclui lambdas sintéticas geradas pelo DSL do Ktor
> (`*RoutesKt$*`, `plugins/*Kt$*`) analogamente a `$inlined$` e `$Companion` — infraestrutura de framework,
> não lógica de negócio. `sql_persistence` exclui `DatabaseFactory.class` (singleton de infraestrutura
> com paths de threading/cleanup não alcançáveis em testes unitários — análogo a `MainKt.class` no `http_api`).

---

## Mutation Testing (PITest)

STRONGER mutators; gate por módulo via `mutationThreshold` no Gradle. O CI roda `./gradlew pitestAll` e publica report por módulo no PR.

### `domain` — foco `com.kanbanvision.domain.simulation.*`

| Round | Data | Mortos | Score | Threshold | Ação |
|---|---|---|---|---|---|
| Baseline (GAP-L) | Mar 26, 2026 | 70/182 | 38% | 35% | Estabeleceu infrastructure PITest em CI |
| Round 2 | Jun 11, 2026 | 98/182 | 54% | 45% | Guard tests + métricas com asserções precisas |
| Round 3 | Jun 12, 2026 | 114/182 | 63% | 58% | Success paths: block/unblock/addItem + ordering + mixed metrics |
| ADR-0018 (GAP-AD) | Jun 19, 2026 | 129/188 | **68%** | **58%** | Null-guards eliminados por sealed hierarchy — 15 novos mutantes mortos |

### `usecases` — todos os use cases (GAP-AP, PR #219)

| Round | Data | Mortos | Score | Threshold | Ação |
|---|---|---|---|---|---|
| Baseline (GAP-AP) | Jul 5, 2026 | 159/264 | **60%** | **55%** | Gate instalado no baseline medido (score PITest conta TIMED_OUT como kill); subida gradual em gaps futuros |

> ADR-0018 (GAP-AD): `Decision` sealed interface eliminou 4 ocorrências de `payload["cardId"] ?: return` do `SimulationEngine`.
> Esses null-guards eram os principais survivors do PITest (mutantes que sobreviviam por falta de injeção de payloads ausentes).
> Após a mudança, o compilador garante que os campos existem — os mutantes correspondentes foram eliminados.
> Score 68% (129/188) com threshold 58% confortável.

---

## Performance (baseline k6 — GAP-AR)

Primeira medição de performance efficiency (2026-07-05, docker compose local, M2 Pro):
**1.644 req/s, 0% falhas, p95 22ms** (create 13,8ms · run_day 21,5ms · list 32ms).
Detalhes e política: [Performance Load Testing](Performance-Load-Testing) ·
fonte da verdade: [`docs/quality/performance-baseline-2026-07.md`](https://github.com/agnaldo4j/kanban-vision-api-kt/blob/main/docs/quality/performance-baseline-2026-07.md).
Thresholds do k6 são sinal executável — mudança exige nova medição documentada (ADR-0027).

---

## Pontos Fortes

- Terminologia de domínio consistente no código e persistência (`Step`, `Organization`, `CardState`).
- Relações core com OO refs — sem shortcuts por string id em agregados.
- Gates de CI robustos: Detekt + KtLint + JaCoCo ≥ 97% + PITest mutation testing (68%, threshold 58%) + Kotest property tests + Codecov.
- 390 testes: unitários puros, property-based (Kotest), integração (zonky), rota (Ktor testApplication), contrato (Pact).
- Domain Events completos: `DomainEvent` sealed class + `EventPublisherPort` + `MicrometerEventPublisher`.
- Contract tests Pact JVM 4.6.17: 5 consumer pacts + provider verification + CI archiving.
- Comportamento determinístico da simulação reforçado por seeding estável de workers.
- Baseline de observabilidade completo: métricas, traces, logs estruturados e correlação de requests.
- Stack atualizado: Kotlin 2.4.0, Ktor 3.5.1, Java 25 LTS único, MockK 1.14.11, Detekt 2.0.0-alpha.5, Arrow-kt 2.2.3.
- Supply chain (SBOM + SCA), fitness functions de arquitetura (Konsist) e baseline de performance (k6) como gates/sinais de CI — ciclo P6.
- OpenAPI completo: exemplos concretos, X-Request-ID em todos os response codes, Bearer schema.
- Context Map documentado: 3 bounded contexts identificados com padrões de integração.
- ADR-0018 ✅ FP+OO domain purity: `Decision` sealed hierarchy, `Card.consumeEffort` pura, `SimulationEngine` pipeline imutável, scheduling Burrows 4 classes. PITest 63% → 68%.
- `Decision` sealed interface: type-safety garantida pelo compilador, null-guards eliminados do `SimulationEngine`, expressividade de domínio superior.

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

### ADR-0018 — FP+OO Domain Purity (concluído)

| Gap | Tipo | Status | Descrição |
|---|---|---|---|
| GAP-AA | N | ✅ Done | `orderTodoByPriority` — 4 classes de serviço Burrows (PR #160) |
| GAP-AB | N | ✅ Done | `Card.consumeEffort` pura — remove `Instant.now()` default (PR #166) |
| GAP-AC | N | ✅ Done | `EngineContext` imutável — pipeline retorna `Pair<List<Card>, List<Movement>>` (PR #168) |
| GAP-AD | M | ✅ Done | `Decision` sealed hierarchy — elimina 4 null-guards, PITest +5% (PR #169) |

### Screaming Architecture (concluído)

| Gap | Tipo | Status | Descrição |
|---|---|---|---|
| GAP-AE | N | ✅ Done | `domain/model/` sub-packages — `kanban/`, `organization/`, `simulation/`; `toRef()` como métodos de instância; ciclo root↔sub-packages eliminado (PR #171) |

---

## Próximos Passos

ADR-0004, ADR-0018 e GAP-AE concluídos. **Board completamente vazio.** Os itens abaixo são melhorias incrementais sem bloqueio de produção:

| Tópico | Estado atual | Ação sugerida |
|---|---|---|
| Mutation score | 68% (129/188) no SimulationEngine | Survivors concentrados em lambdas bytecode de `calculateMetrics` — progressão para 75%+ |
| GAP-R | Descartado por condição de ativação (build 16s) | Reativar se build > 2min após novo módulo Gradle |
| Nova ADR | Próximo ciclo de excelência | Definir com usuário — board está limpo |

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
| ADR-0018 — FP+OO domain purity | `Decision` sealed hierarchy, `Card.consumeEffort` pura, `SimulationEngine` pipeline imutável, scheduling Burrows 4 classes. PITest 63% → 68% (129/188). 390 testes. Score geral 9.3 → 9.4. |
| GAP-AE — Screaming Architecture | `domain/model/` sub-dividido em `kanban/`, `organization/`, `simulation/` (27 classes, 100 arquivos). `toRef()` convertido para métodos de instância — elimina ciclo root↔sub-packages. `screaming-architecture` 8.8 → 9.0. |