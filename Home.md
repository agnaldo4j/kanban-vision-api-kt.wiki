# Kanban Vision API — Documentation

> Simulador de fluxo Kanban multi-organização via API REST, construído em Kotlin com Clean Architecture, Arrow-kt e Ktor.

---

## Status do Projeto (julho 2026)

| Item | Estado |
|---|---|
| Score de qualidade | **9.4 / 10** |
| Cobertura JaCoCo | ≥ 97% por módulo (`domain 97.85%`, `usecases 100%`, `sql_persistence 97.14%`, `http_api 97.07%`) |
| Violações Detekt / KtLint | 0 |
| Ciclo P1 — Hardening | ✅ Concluído (GAP-A, GAP-B, GAP-C) |
| Ciclo P2 — Operações | ✅ Concluído (GAP-D, GAP-E, GAP-F, GAP-G, GAP-U, GAP-V) |
| Ciclo P3 — Domínio | ✅ Concluído (GAP-W → GAP-O → GAP-P → GAP-Q → GAP-S → GAP-I → GAP-J → GAP-H → GAP-K) |
| Ciclo P4 — Excelência | ✅ Concluído (GAP-T → GAP-X → GAP-N → GAP-L → GAP-M → GAP-Y; GAP-R descartado) |
| ADR-0004 | ✅ Todos os 20 gaps executados ou descartados com justificativa |
| ADR-0018 — FP+OO Domain Purity | ✅ Concluído (GAP-AA → GAP-AB → GAP-AC → GAP-AD) |
| Ciclo P6 — Auditoria 2026-07 | ✅ **Completo** (PRs #213–#225): GAP-AN (Detekt 2 + daemon Java 25) → GAP-AO (SBOM+SCA) → GAP-AP (PITest usecases) → GAP-AQ (Konsist) → GAP-AR (k6 + baseline p95) |

### Últimas entregas notáveis

| PR | Mudança |
|---|---|
| #224–225 | GAP-AR — Load tests k6 + baseline p95 (1.644 req/s, 0% falhas) e 5 fixes de runtime do fat JAR (ADR-0027) |
| #220–221 | GAP-AQ — Fitness functions de arquitetura: Konsist 0.17.3, 8 regras executáveis no CI (ADR-0026) |
| #219 | GAP-AP — PITest em `usecases`: baseline 60%, gate 55%; report de PR por módulo |
| #216–217 | GAP-AO — Supply chain: SBOM CycloneDX + gate SCA osv-scanner bloqueando a imagem (ADR-0025) |
| #213–215 | GAP-AN — Detekt 2.0.0-alpha.5, daemon Gradle em Java 25 e configuration cache (ADR-0024) |
| #169 | GAP-AD — `Decision` sealed hierarchy: elimina null-guards, PITest 63% → 68% (ADR-0018) |
| #168 | GAP-AC — `SimulationEngine` pipeline imutável: `Pair<List<Card>, List<Movement>>` por fase |
| #166 | GAP-AB — `Card.consumeEffort` pura: remove `Instant.now()` default |
| #160 | GAP-AA — `orderTodoByPriority` 4 classes de serviço Burrows (EXPEDITE > FIXED_DATE > STANDARD > INTANGIBLE) |
| #151 | Quality gate elevado: JaCoCo ≥ 97% em todos os módulos |
| #143–145 | Kotest property-based testing — 22 testes, 1 000 iterações por propriedade |
| #135 | GAP-K — Contract Tests Pact JVM 4.6.17 — 5 consumer pacts + provider verification |
| #134 | GAP-H — Domain Events: `DomainEvent` sealed class + `EventPublisherPort` + `MicrometerEventPublisher` |

---

## Arquitetura em uma linha

```mermaid
flowchart LR
    Client[Cliente / Player] -->|HTTP + JWT Bearer| API[http_api\nKtor 3.5 REST + OpenAPI]
    API --> UC[usecases\nCQS Application Layer]
    UC --> D[domain\nEntidades + SimulationEngine]
    UC --> SP[sql_persistence\nJDBC + HikariCP]
    SP --> PG[(PostgreSQL)]

    subgraph Observability
      P[Prometheus] --> G[Grafana + Alertmanager]
      T[Tempo OTel] --> G
    end

    API -->|/metrics| P
    API -->|OTLP| T
```

---

## Stack Técnico

| Concern | Tecnologia |
|---|---|
| HTTP | Ktor 3.5.1 (Netty) — rotas versionadas em `/api/v1` |
| Autenticação | JWT Bearer (`ktor-server-auth-jwt`) |
| Rate Limiting | 100 req/min por IP (`ktor-server-rate-limit`) |
| Serialização | kotlinx.serialization |
| DI | Koin 4.2.2 |
| ORM | Exposed DSL 1.3.1 + HikariCP 7.1.0 |
| Migrations | Flyway 12.10.0 |
| DB | PostgreSQL |
| Métricas | Micrometer + Prometheus |
| Tracing | OpenTelemetry Java Agent + Grafana Tempo |
| Logs | SLF4J + Logback + logstash-logback-encoder (JSON) |
| Tipos funcionais | Arrow-kt (Either, Raise, zipOrAccumulate) |
| Testes | JUnit Jupiter 6.1.1 + MockK 1.14.11 + zonky embedded PostgreSQL + Kotest property + Pact JVM 4.7.3 |
| Load testing | k6 2.x — scripts em `load/`, baseline em `docs/quality/` ([detalhes](Performance-Load-Testing)) |
| Mutation | PITest 1.25.3 (STRONGER mutators) — gates: `domain` 58%, `usecases` 55% |
| Fitness functions | Konsist 0.17.3 — módulo test-only `architecture/` ([detalhes](Architecture-Fitness-Functions)) |
| Supply chain | SBOM CycloneDX 3.2.4 + SCA osv-scanner v2 — gate bloqueante ([detalhes](Security-Supply-Chain)) |
| OpenAPI | ktor-openapi 5.7.0 + ktor-swagger-ui 5.7.0 |
| Qualidade | Detekt 2.0.0-alpha.5 (`dev.detekt`) + KtLint 1.5.0 + JaCoCo ≥ 97% + Codecov |
| Containers | Docker multi-stage (`eclipse-temurin:25-jre`) + docker-compose + Kubernetes |
| CI/CD | GitHub Actions → GHCR — build+push em merge + tag |
| Java | 25 LTS — um único JDK para daemon Gradle, toolchain e runtime (ADR-0024) |

---

## Pages

| Page | Description |
|---|---|
| [Architecture](Architecture) | Visão C4, fluxo macro, índice de módulos |
| [Architecture Domain](Architecture-Domain) | Entidades, OO refs, regras de negócio, diagramas de classes |
| [Architecture Usecases](Architecture-Usecases) | Use cases de simulação, CQS, portas |
| [Architecture HTTP API](Architecture-HTTP-API) | Rotas, plugins, DTOs, diagramas de sequência |
| [Architecture SQL Persistence](Architecture-SQL-Persistence) | Repositórios JDBC, serializadores, schema |
| [API Reference](API-Reference) | Endpoints, autenticação, erros, exemplos |
| [Development Guide](Development-Guide) | Setup, comandos, quality gates, pitfalls |
| [Observability](Observability) | Prometheus, Grafana, Tempo, OTel, logs estruturados |
| [Operations](Operations) | Docker, Kubernetes, CI/CD, variáveis de ambiente |
| [Quality Analysis](Quality-Analysis) | Scorecard 18 skills, roadmap de gaps |
| [Security Supply Chain](Security-Supply-Chain) | SBOM CycloneDX, SCA osv-scanner, política de exceções |
| [Architecture Fitness Functions](Architecture-Fitness-Functions) | Konsist — as 8 regras, como rodar e como evoluir |
| [Performance Load Testing](Performance-Load-Testing) | k6 — jornada, perfis, baseline p95 e workflow manual |

---

## Quick Links

- [GitHub Repository](https://github.com/agnaldo4j/kanban-vision-api-kt)
- [Swagger UI](http://localhost:8080/swagger) _(local)_
- [CI Pipeline](https://github.com/agnaldo4j/kanban-vision-api-kt/actions)
- [ADR-0004 — Quality Gaps Roadmap](https://github.com/agnaldo4j/kanban-vision-api-kt/blob/main/adr/ADR-0004-avaliacao-qualidade-gaps-priorizados.md)
- [Explicit Policies](https://github.com/agnaldo4j/kanban-vision-api-kt/blob/main/docs/politicas-explicitas.md)
- [Performance Baseline 2026-07](https://github.com/agnaldo4j/kanban-vision-api-kt/blob/main/docs/quality/performance-baseline-2026-07.md)

---

## Project at a Glance

```
Kotlin 2.4.0 · Ktor 3.5.1 · Arrow-kt 2.2.3 · Koin 4.2.2 · PostgreSQL · Flyway · Exposed DSL
Detekt 2 + KtLint + JaCoCo ≥ 97% + PITest + Konsist + Kotest + Pact · SBOM + SCA · Java 25 LTS · Docker · K8s · OTel
```