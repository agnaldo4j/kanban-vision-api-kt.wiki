# Development Guide

## Prerequisites

| Tool | Version | Notes |
|---|---|---|
| Java | 25 LTS (Temurin via SDKMAN) | **Único JDK** para daemon, toolchain e runtime (ADR-0024) — `sdk env` lê o `.sdkmanrc` |
| Kotlin | 2.4.0 | Via Gradle wrapper — não instalar separado |
| Docker | 20+ | Para full stack local |
| Gradle | 9.6.1 (Wrapper `./gradlew`) | Não usar Gradle global |
| k6 | 2.x (`brew install k6`) | Opcional — load tests ([Performance Load Testing](Performance-Load-Testing)) |

> **Um único Java 25** desde a ADR-0024: o Detekt 2.x eliminou o antigo bloqueio que exigia
> daemon em Java 21. Não use `/usr/libexec/java_home` no macOS — o JDK 25 vive no SDKMAN,
> não no registro da JVM. Configuration cache ativo (`org.gradle.configuration-cache=true`).

---

## Local Setup

### 1. Configure Java 25 (daemon + toolchain + runtime — ADR-0024)

```bash
# Com sdkman (recomendado — .sdkmanrc no repositório aponta java=25.0.3-tem):
sdk env
```

> Desde a ADR-0024 (Detekt 2.x), um único JDK 25 serve daemon Gradle, toolchain e runtime.
> Não use `/usr/libexec/java_home` no macOS — o JDK vive no SDKMAN, não no registro da JVM.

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

# Fitness functions de arquitetura (Konsist — também rodam dentro do testAll)
./gradlew :architecture:test                          # ~3s; 8 regras (ADR-0026)

# Mutation testing (opt-in — lento, não faz parte do testAll; obrigatório no CI)
./gradlew :domain:pitest                              # gate 58% (SimulationEngine)
./gradlew :usecases:pitest                            # gate 55% (GAP-AP)
./gradlew pitestAll                                   # domain + usecases
# Relatórios: <módulo>/build/reports/pitest/index.html

# Supply chain (SBOM + SCA — ver wiki Security-Supply-Chain)
./gradlew cyclonedxBom                                # SBOM em build/reports/cyclonedx/bom.json
osv-scanner scan source --config=osv-scanner.toml -L build/reports/cyclonedx/bom.json
```

---

## Estratégia de Testes

| Módulo | Abordagem | Testes |
|---|---|---|
| `domain` | Unitários puros + **Kotest property-based** (sem mocks, sem framework) | 115 |
| `usecases` | Unitários com portas mockadas (MockK) | 40 |
| `sql_persistence` | Integração com PostgreSQL embarcado (zonky) | 42 |
| `http_api` | Ktor `testApplication` + Koin + Pact consumer/provider | 87 |

**Total: 284 testes.** Quality gate: **JaCoCo ≥ 97% por módulo**. Nunca reduzir thresholds para passar PRs.

### Property-based Testing (Kotest)

O módulo `domain` usa `kotest-property:5.9.1` para validar invariantes com inputs aleatórios (1 000 iterações por propriedade). Os testes usam `forAll`/`checkAll` dentro de JUnit 5 com `runBlocking`:

```kotlin
@Test
fun `Board addStep always rejects duplicate step names`() {
    runBlocking {
        forAll(ARB_NON_BLANK) { name ->
            val board = Board.create("Board").addStep(name, AbilityName.DEVELOPER)
            runCatching { board.addStep(name, AbilityName.DEVELOPER) }.isFailure
        }
    }
}
```

> **Importante:** usar corpo em bloco `{ runBlocking { ... } }` — não `= runBlocking { ... }`.
> `forAll`/`checkAll` retornam `PropertyContext`, não `Unit`. Expression body com esse retorno impede
> a descoberta de testes pelo JUnit 5.

---

## Quality Gates

Executados por CI e por `./gradlew testAll`:

- **Detekt** (`warningsAsErrors=true`) — zero violações
- **KtLint** — zero erros de formatação
- **JaCoCo** — ≥ 97% de cobertura de instruções por módulo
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

Daemon, toolchain e runtime usam o **mesmo JDK 25** (ADR-0024 — o antigo pin de Java 21 era
limitação do Detekt 1.23.8, removida no Detekt 2.x). Use `sdk env` na raiz do repositório.

```bash
# Verificar versão atual do daemon
java -version          # deve mostrar 25.x
./gradlew --version    # confirma JVM do Gradle
```

---

## Troubleshooting

| Sintoma | Causa | Solução |
|---|---|---|
| `401 Unauthorized` | JWT ausente ou inválido | Usar dev token ou token válido de produção |
| `/health/ready` retorna `503` | DB indisponível | Verificar `DATABASE_URL`, `DATABASE_USER`, `DATABASE_PASSWORD` |
| Falhas KtLint | Drift de formatação | Executar `./gradlew ktlintFormat` |
| Coverage gate falha | Testes insuficientes | Adicionar testes; não reduzir threshold |
| Falha de build Gradle | Java ≠ 25 no daemon | `sdk env` na raiz (usa o `.sdkmanrc`, JDK 25 via SDKMAN) |
| Detekt violation | Novo código viola regra | Corrigir código — nunca editar `detekt.yml` |