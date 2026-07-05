# Architecture Fitness Functions (Konsist)

> Decisão: [ADR-0026](https://github.com/agnaldo4j/kanban-vision-api-kt/blob/main/adr/ADR-0026-fitness-functions-konsist.md) · Entrega: GAP-AQ (PRs [#220](https://github.com/agnaldo4j/kanban-vision-api-kt/pull/220), [#221](https://github.com/agnaldo4j/kanban-vision-api-kt/pull/221)) · Ciclo P6

As invariantes da arquitetura hexagonal são **testes executáveis** (Konsist 0.17.3 + JUnit 5) no módulo test-only `architecture/`. Elas rodam dentro do `testAll` — violação estrutural **falha o CI**, não depende mais de revisão humana.

---

## As 8 fitness functions

| # | Regra | Suite |
|---|---|---|
| 1 | `domain` não depende de nenhuma outra camada | `HexagonalArchitectureTest` |
| 2 | `usecases` depende somente de `domain` | `HexagonalArchitectureTest` |
| 3 | `persistence` depende somente de `domain` + `usecases` | `HexagonalArchitectureTest` |
| 4 | `httpApi` é a camada mais externa (pode depender das internas; ninguém depende dela) | `HexagonalArchitectureTest` |
| 5 | `domain/src/main` não importa frameworks/infra (ktor, koin, exposed, java.sql, javax/jakarta, slf4j, kotlinx.serialization, hikari, flyway, micrometer) | `DomainPurityTest` |
| 6 | Toda `interface *Repository` reside em `com.kanbanvision.usecases.repositories` (ports **nunca** no domain) | `PortsPlacementTest` |
| 7 | Toda `class *Repository` reside em `com.kanbanvision.persistence.repositories` | `PortsPlacementTest` |
| 8 | Toda implementação `*Repository` implementa um **port real** (interface de `usecases.repositories` — nome parecido não basta) | `PortsPlacementTest` |

A direção única das dependências (regras 1–4) também garante **ausência de ciclos entre camadas**. A exceção `http_api → sql_persistence` (wiring de DI no `AppModule`) é permitida na camada e restringida em granularidade de classe pelo Detekt `ForbiddenImport`.

## Como rodar

```bash
./gradlew :architecture:test    # só as fitness functions (~3s)
./gradlew testAll               # inclui :architecture:check
```

Cada PR recebe o comentário **Architecture Fitness Report** com a tabela regra-a-regra (publicado inclusive quando o gate quebra).

## Detalhes de implementação que importam

- **Escopo por fontes, não classpath**: `Konsist.scopeFromProduction()` varre os `src/main` do projeto inteiro por path — por isso o módulo `architecture/` não precisa depender dos demais. `assertTrue` lança exceção em lista vazia: escopo vazio nunca passa em silêncio.
- **Correção de cache (requisito da ADR-0026)**: os `src/main` analisados são declarados como `inputs` da task `test` no `architecture/build.gradle.kts`. Sem isso, um PR que só muda `domain/` reutilizaria um resultado verde stale do build cache.
- **JUnit Platform**: o Konsist requisita Platform 1.x (linha JUnit 5); o `junit-platform-launcher:6.1.1` explícito alinha o classpath (sem ele: `Failed to load JUnit Platform`).
- **Dockerfile**: o módulo não entra na imagem, mas o `settings.gradle.kts` o inclui — o `COPY architecture/build.gradle.kts` existe só para a fase de configuração do Gradle.

## Como adicionar uma nova regra

1. Escreva o teste em `architecture/src/test/kotlin/com/kanbanvision/architecture/` (arquivo novo se a suite passar de ~200 linhas — Detekt `LargeClass`).
2. **Sanity negativo obrigatório**: sabote a regra localmente (ex.: proíba um import que existe) e confirme que o teste FALHA antes de confiar nele. Reverta.
3. Regras partem do estado real do código — fitness function não deve nascer vermelha; se o estado atual viola a regra desejada, abra um gap para corrigir o código primeiro.
4. Mudança de camadas/regra estrutural → nova ADR (a ADR-0026 cobre o mecanismo, não congela o conjunto de regras).

## Referências

- [Konsist docs](https://docs.konsist.lemonappdev.com/) · [Architecture](Architecture) (Regra de Dependência) · `.claude/rules/architecture.md`
