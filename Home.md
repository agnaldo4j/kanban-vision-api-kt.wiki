# Kanban Vision API — Documentation

> Simulador de fluxo Kanban multi-organização via API REST, construído em Kotlin com Clean Architecture, Arrow-kt e Ktor.

---

## Pages

| Page | Description |
|---|---|
| [Architecture](Architecture) | Hexagonal arch, C4, class diagrams (modules/domain, including SimulationContext) and sequence diagrams |
| [Development Guide](Development-Guide) | Prerequisites, local setup, build/test commands, quality gates and troubleshooting |
| [API Reference](API-Reference) | Base paths, authentication, current endpoints and error contract |
| [Observability](Observability) | Metrics, Prometheus alerts, Grafana provisioning, Tempo/OTel and request-id logs |
| [Operations](Operations) | Docker/Compose, Kubernetes manifests, CI/CD workflow and environment variables |
| [Quality Analysis](Quality-Analysis) | Current scorecard, strengths, improvement points and evolution snapshot |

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
Detekt + KtLint + JaCoCo ≥ 95% · Java 21 · Docker · Kubernetes
```
