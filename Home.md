# Kanban Vision API — Documentation

> Simulador de fluxo Kanban multi-organização via API REST, construído em Kotlin com Clean Architecture, Arrow-kt e Ktor.

---

## Status do Projeto (março 2026)

| Item | Estado |
|---|---|
| Score de qualidade | **8.9 / 10** |
| Cobertura JaCoCo | ≥ 95% por módulo (`domain 95.60%`, `sql_persistence 95.05%`, `http_api 95.43%`) |
| Violações Detekt / KtLint | 0 |
| Ciclo P1 — Hardening | ✅ Concluído (GAP-A, GAP-B, GAP-C) |
| Ciclo P2 — Operações | ✅ Concluído (GAP-D, GAP-E, GAP-F, GAP-G, GAP-U, GAP-V) |
| Ciclo P3 — Domínio | 🔄 Em andamento — GAP-J (Analytics API) é o próximo |
| Ciclo P4 — Excelência | ⏳ Pendente |

### Últimas entregas notáveis

| PR | Mudança |
|---|---|
| #87 | `Column` removido — padronizado em `Step` |
| #88 | Unificação do domínio de simulação |
| #89 | Rebuild da suite de testes com foco comportamental OO/FP |
| #90 | Relações de domínio por object refs |
| #91 | Enforcement de OO refs — remove compatibilidade por id |

---

## Arquitetura em uma linha

```mermaid
flowchart LR
    Client[Cliente / Player] -->|HTTP + JWT Bearer| API[http_api\nKtor REST + OpenAPI]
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
| HTTP | Ktor 3.1.2 (Netty) |
| Autenticação | JWT Bearer (`ktor-server-auth-jwt`) |
| Rate Limiting | 100 req/min por IP (`ktor-server-rate-limit`) |
| Serialização | kotlinx.serialization |
| DI | Koin 4.1.1 |
| JDBC | Raw JDBC + HikariCP 7.0.2 |
| Migrations | Flyway 10 |
| DB | PostgreSQL |
| Métricas | Micrometer + Prometheus |
| Tracing | OpenTelemetry Java Agent + Grafana Tempo |
| Logs | SLF4J + Logback + logstash-logback-encoder (JSON) |
| Tipos funcionais | Arrow-kt (Either, Raise, zipOrAccumulate) |
| Testes | JUnit 5 + MockK + zonky embedded PostgreSQL |
| OpenAPI | ktor-openapi + ktor-swagger-ui |
| Qualidade | Detekt + KtLint + JaCoCo ≥ 95% |
| Containers | Docker multi-stage + docker-compose + Kubernetes |
| CI/CD | GitHub Actions → GHCR |
| Java | 21 (Temurin) |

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

---

## Quick Links

- [GitHub Repository](https://github.com/agnaldo4j/kanban-vision-api-kt)
- [Swagger UI](http://localhost:8080/swagger) _(local)_
- [CI Pipeline](https://github.com/agnaldo4j/kanban-vision-api-kt/actions)
- [ADR-0004 — Quality Gaps Roadmap](https://github.com/agnaldo4j/kanban-vision-api-kt/blob/main/adr/ADR-0004-avaliacao-qualidade-gaps-priorizados.md)
- [Explicit Policies](https://github.com/agnaldo4j/kanban-vision-api-kt/blob/main/docs/politicas-explicitas.md)

---

## Project at a Glance

```
Kotlin 2.x · Ktor 3.1.2 · Arrow-kt · Koin 4.1.1 · PostgreSQL · Flyway
Detekt + KtLint + JaCoCo ≥ 95% · Java 21 · Docker · Kubernetes · OTel
```