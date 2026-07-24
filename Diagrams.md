# Diagrams — a visual guide by seniority

Every diagram in this wiki is Mermaid (renders inline on GitHub) and reflects the current code. Use one of the three reading paths below depending on how much of the system you need to hold in your head.

> House style: **Mermaid** — `flowchart`/`graph` for structure, `sequenceDiagram` for flows, `classDiagram` for the domain model, `erDiagram` for the schema, `stateDiagram-v2` for state machines. Native C4 syntax is **not** used (flowchart renders more reliably on GitHub). See the `/c4-model` skill.

---

## 🟢 Junior — orient yourself

Start here to get the big picture and run the project.

| Diagram | Where | What it answers |
|---|---|---|
| **System Context** (C4 L1) | [Architecture](Architecture#c4--system-context) | Who uses the system and what it talks to |
| **Module dependency map** | [Architecture](Architecture#module-dependency-map) | The 7 modules (6 product + test-only architecture) and the one-way dependency rule (Konsist-enforced) |
| **Container view** (C4 L2) | [Architecture](Architecture#c4--container-view) | The processes inside the app and the stores around it |
| **Local run flow** | [Development Guide](Development-Guide#2-full-stack-recommended) | What `docker compose up` starts and on which ports |
| **Card state machine** | [Architecture — Domain](Architecture-Domain#card-state-machine) | The TODO→IN_PROGRESS→BLOCKED→DONE lifecycle |

## 🟡 Mid — how it's built

The application layer, persistence, and delivery pipeline.

| Diagram | Where | What it answers |
|---|---|---|
| **Request flow** (sequence) | [Architecture](Architecture#request-flow) | JWT → rate-limit → MDC → use case → `Either` → HTTP |
| **RunDay sequence** (CQS) | [Architecture — Usecases](Architecture-Usecases#runday-sequence) | How a command orchestrates ports, engine and events |
| **DB schema (ERD)** | [Architecture — SQL Persistence](Architecture-SQL-Persistence#schema-erd) | Tables, JSONB blobs, FKs, and the legacy tables |
| **Persistence component/sequence** | [Architecture — SQL Persistence](Architecture-SQL-Persistence#component-diagram) | Ports → Exposed repos → HikariCP → PostgreSQL |
| **CI/CD pipeline** | [Operations](Operations#cicd-github-actions) | The 5 jobs, blocking vs non-blocking |

## 🔴 Senior — design & operations

Boundaries, events, deployment, runtime.

| Diagram | Where | What it answers |
|---|---|---|
| **Domain model** (class) | [Architecture — Domain](Architecture-Domain#domain-model) | Aggregates, value objects, sealed `Decision` |
| **Bounded-context map** | [`docs/context-map.md`](https://github.com/agnaldo4j/kanban-vision-api-kt/blob/main/docs/context-map.md) | Kanban Management → Simulation → Analytics (one-way) |
| **Domain-event → metric flow** | [Observability](Observability#domain-event--metric-flow) | 6 events → `EventPublisherPort` → Micrometer counters |
| **Observability stack** | [Observability](Observability#stack) | Metrics/traces/logs → Prometheus/Tempo/Grafana |
| **k8s topology** | [Operations](Operations#topology) | Ingress → Service → Deployment ×2 + HPA + PDB + migration Job |
| **GraalVM build pipeline** | [GraalVM](GraalVM#the-build--two-native-binaries) | JVM (dev/tests) vs native (2 binaries) |

---

## Keeping diagrams honest

- Diagrams are **derived from the code**, not aspirational. A PR that changes architecture updates the relevant wiki page in the same change (`/c4-model` skill).
- Component diagrams must name **real** classes/modules; the domain class diagram excludes infrastructure (Ktor/Exposed/Koin).
- Validate new/edited Mermaid before committing (Mermaid Live or the Mermaid MCP tool).

## References

[Architecture](Architecture) · [Home](Home) · `/c4-model` skill
