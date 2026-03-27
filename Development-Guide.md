# Development Guide

## Prerequisites

| Tool | Version | Notes |
|---|---|---|
| Java | 21 (Temurin) | Obrigatório — Gradle 8.13 é incompatível com JDKs mais novos |
| Kotlin | 2.3.0 | Via Gradle wrapper — não instalar separado |
| Docker | 20+ | Para full stack local |
| Gradle | 8.13 (Wrapper `./gradlew`) | Não usar Gradle global |

---

## Local Setup

### 1. Configure Java 21

```bash
export JAVA_HOME=$(/usr/libexec/java_home -v 21)
# ou via gradle.properties:
# org.gradle.java.home=/path/to/java21
```

### 2. Run full stack (recomendado)

```bash
# API + PostgreSQL + Tempo + Prometheus + Grafana
GRAFANA_ADMIN_PASSWORD=admin docker compose up --build

# Com dev auth habilitado (POST /auth/token)
JWT_DEV_MODE=true GRAFANA_ADMIN_PASSWORD=admin docker compose up --build
```

Serviços disponíveis:

| Serviço | URL |
|---|---|
| API | http://localhost:8080 |
| Swagger UI | http://localhost:8080/swagger |
| Métricas | http://localhost:8080/metrics |
| Prometheus | http://localhost:9090 |
| Grafana | http://localhost:3000 |
| Tempo API | http://localhost:3200 |

### 3. Rodar API sem Docker

```bash
JWT_DEV_MODE=true ./gradlew :http_api:run
```

Requer PostgreSQL em execução com as variáveis `DATABASE_*` configuradas.

---

## Build e Teste

```bash
./gradlew testAll                                     # todos os testes + quality gates
./gradlew :domain:test                                # apenas módulo domain
./gradlew :usecases:test                              # apenas módulo usecases
./gradlew :sql_persistence:test                       # apenas módulo sql_persistence
./gradlew :http_api:test                              # apenas módulo http_api
./gradlew :domain:test --tests "*.BoardTest"          # classe específica
./gradlew :http_api:buildFatJar                       # gera fat JAR
./gradlew ktlintFormat                                # auto-fix de formatação

# Mutation testing (opt-in — lento, não faz parte do testAll)
./gradlew :domain:pitest                              # PITest no SimulationEngine
./gradlew pitestAll                                   # PITest em todos os módulos
# Relatório: domain/build/reports/pitest/index.html
```

---

## Estratégia de Testes

| Módulo | Abordagem |
|---|---|
| `domain` | Testes unitários puros (sem mocks, sem framework) |
| `usecases` | Testes unitários com portas mockadas (MockK) |
| `sql_persistence` | Testes de integração com PostgreSQL embarcado (zonky) |
| `http_api` | Ktor `testApplication` com wiring Koin completo |

Quality gate: **JaCoCo ≥ 96% por módulo**. Nunca reduzir thresholds para passar PRs.

---

## Quality Gates

Executados por CI e por `./gradlew testAll`:

- **Detekt** (`warningsAsErrors=true`) — zero violações
- **KtLint** — zero erros de formatação
- **JaCoCo** — ≥ 96% de cobertura de instruções por módulo
- **Testes** — todos os testes passando
- **PITest** — mutation testing no `domain/` (opt-in via `./gradlew :domain:pitest`, threshold 35% como baseline)

Thresholds e configurações de qualidade **nunca são editados** para facilitar aprovação.

---

## Common Pitfalls

### Board hydration em use cases

`BoardRepository.findById()` retorna board sem steps/cards carregados.
Use cases devem buscar steps e cards e hidratar antes de chamar métodos do Aggregate Root:

```kotlin
// Padrão obrigatório
val steps = stepRepository.findByBoardId(boardId)
val hydratedBoard = board.copy(steps = steps)
hydratedBoard.addStep(name, ability) // invariante verificada
```

### `raise()` dentro de `either {}`

`raise()` é membro de `Raise<E>` — disponível implicitamente dentro do DSL.
**Não** importar `arrow.core.raise.raise` — não é função top-level.

```kotlin
// Correto
either {
    ensure(name.isNotBlank()) { DomainError.ValidationError("Name required") }
}

// Errado — causa erro de compilação
import arrow.core.raise.raise
```

### JWT dev endpoint ausente

`POST /auth/token` só existe com `JWT_DEV_MODE=true`. Nunca habilitado em produção.

### Determinismo da simulação

`SimulationEngine.runDay` é determinístico para os mesmos inputs:
- Ordenação de auto-advance é seed-based.
- Capacidades diárias dos workers derivadas de seed estável: `simulationSeed + day + workerId + stepId`.
- Mesmo estado + mesmas decisões + mesmo seed = output idêntico.

### Versão do Java

Erros de build geralmente são causados por Java ≠ 21. Verificar com `java -version`.

---

## Troubleshooting

| Sintoma | Causa | Solução |
|---|---|---|
| `401 Unauthorized` | JWT ausente ou inválido | Usar dev token ou token válido de produção |
| `/health/ready` retorna `503` | DB indisponível | Verificar `DATABASE_URL`, `DATABASE_USER`, `DATABASE_PASSWORD` |
| Falhas KtLint | Drift de formatação | Executar `./gradlew ktlintFormat` |
| Coverage gate falha | Testes insuficientes | Adicionar testes; não reduzir threshold |
| Falha de build Gradle | Java ≠ 21 | Configurar `JAVA_HOME` para Java 21 |
| Detekt violation | Novo código viola regra | Corrigir código — nunca editar `detekt.yml` |