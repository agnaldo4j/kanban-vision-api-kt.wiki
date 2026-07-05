# Security — Supply Chain (SBOM + SCA)

> Decisão: [ADR-0025](https://github.com/agnaldo4j/kanban-vision-api-kt/blob/main/adr/ADR-0025-supply-chain-sca-sbom.md) · Entrega: GAP-AO (PRs [#216](https://github.com/agnaldo4j/kanban-vision-api-kt/pull/216), [#217](https://github.com/agnaldo4j/kanban-vision-api-kt/pull/217)) · Ciclo P6

Todo PR e push em `main` gera um **SBOM** (inventário de dependências) e o escaneia contra a base [OSV.dev](https://osv.dev) com **gate bloqueante**: nenhuma imagem é publicada no GHCR com CVE conhecida não tratada nas dependências JVM.

---

## Como funciona

```mermaid
flowchart LR
    PR[Push / PR] --> BOM["./gradlew cyclonedxBom\nSBOM CycloneDX (runtimeClasspath)"]
    BOM --> Artifact[Artifact sbom-cyclonedx\n14 dias]
    BOM --> Scan["osv-scanner v2\nscan do bom.json vs OSV.dev"]
    Scan -->|0 CVEs| Green[Job supply-chain ✅]
    Scan -->|CVE conhecida| Red[Job supply-chain ❌\nimagem NÃO é publicada]
    Green --> Build[Job build\nDocker → GHCR]
```

- **SBOM**: plugin Gradle `org.cyclonedx.bom` (raiz) agrega o `runtimeClasspath` de todos os módulos em `build/reports/cyclonedx/bom.json` (CycloneDX 1.6, ~215 componentes). Dependências de teste e tooling de build ficam **fora** — o gate cobre o artefato publicado.
- **SCA**: action `google/osv-scanner-action@v2.3.8` escaneia o SBOM; exit code ≠ 0 falha o job.
- **Gate**: o job `build` (imagem Docker) exige `needs: [quality, supply-chain]`.
- **Report**: comentário **Supply Chain Report** em cada PR (componentes, exceções ativas, tabela de findings) — publicado inclusive quando o gate falha.

## Escopo (importante)

O gate cobre o **grafo de dependências JVM resolvido pelo Gradle**. Ficam fora (dívida consciente registrada na ADR-0025):

- Camadas da imagem Docker (base Alpine/Temurin);
- `opentelemetry-javaagent.jar` baixado no build.

Scan de imagem (Trivy/Grype) é candidato a gap futuro.

## Política de exceções — `osv-scanner.toml`

Fail closed: exceção **nunca** desliga o gate; cada entrada exige `id`, `reason` com justificativa, data e critério de remoção. PR com ignore sem justificativa é rejeitado em review.

```toml
[[IgnoredVulns]]
id = "GHSA-xxxx-xxxx-xxxx"
reason = """<data>: <por que não é explorável aqui>; <critério objetivo de remoção>."""
```

Estado atual: 1 exceção (GHSA-5jmj-h7xm-6q6v, jackson-databind — fix ainda não publicado no Maven Central; remover quando a versão resolvida for 2.21.5+ ou ≥ 2.22.1 — **2.22.0 ainda é vulnerável**).

## O que fazer quando o gate ficar vermelho

1. Ler o **Supply Chain Report** no PR (pacote, versão, fix disponível).
2. **Fix publicado?** Preferir upgrade — transitivas sobem via `constraints {}` no `build.gradle.kts` do módulo (ex.: `http_api` tem constraints para `jackson-databind` e `rhino`), com `because("GHSA-... corrigida em X")`.
3. **Sem fix publicado?** Exceção documentada no `osv-scanner.toml` com critério de remoção — e atenção aos ranges do advisory (consultar `https://api.osv.dev/v1/vulns/<GHSA-id>`: versões podem ser reintroduzidas, como rhino 1.7.15).
4. Nunca reduzir o escopo do scan nem remover o `needs` do job `build`.

## Rodando localmente

```bash
./gradlew cyclonedxBom                       # gera build/reports/cyclonedx/bom.json (~4s quente)
brew install osv-scanner                     # uma vez
osv-scanner scan source --config=osv-scanner.toml -L build/reports/cyclonedx/bom.json
```

## Demais controles de segurança

| Controle | Onde |
|---|---|
| OWASP Top 10 (2025) — regras de código | `.claude/rules/security.md` (carregada para todo `*.kt`) |
| JWT Bearer + rate limiting + fail closed | [Architecture HTTP API](Architecture-HTTP-API) |
| Dependabot (atualização semanal, grupos) | `.github/dependabot.yml` |
| Segredos nunca hardcoded | hook `guard-security.sh` + review |
