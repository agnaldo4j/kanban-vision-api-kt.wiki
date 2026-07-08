# Security — Supply Chain (SBOM + SCA)

> Decision: [ADR-0025](https://github.com/agnaldo4j/kanban-vision-api-kt/blob/main/adr/ADR-0025-supply-chain-sca-sbom.md).

Every PR and push to `main` generates an **SBOM** (dependency inventory) and scans it against [OSV.dev](https://osv.dev) with a **blocking gate**: no image is published to GHCR with a known, untreated CVE in the JVM dependencies.

---

## How it works

```mermaid
flowchart LR
    PR[Push / PR] --> BOM["./gradlew cyclonedxBom\nCycloneDX SBOM (runtimeClasspath)"]
    BOM --> Artifact[sbom-cyclonedx artifact]
    BOM --> Scan["osv-scanner v2\nbom.json vs OSV.dev"]
    Scan -->|0 CVEs| Green[supply-chain ✅]
    Scan -->|known CVE| Red[supply-chain ❌\nimage NOT published]
    Green --> Build[build job → GHCR]
```

- **SBOM** — the Gradle `org.cyclonedx.bom` plugin (root) aggregates the `runtimeClasspath` of all modules into `build/reports/cyclonedx/bom.json` (CycloneDX 1.6). Test and build-tooling deps are **out** — the gate covers the published artifact.
- **SCA** — `google/osv-scanner-action@v2.3.8` scans the SBOM; a non-zero exit fails the job.
- **Gate** — the `build` job (Docker image) declares `needs: [quality, supply-chain]`.
- **Report** — a **Supply Chain Report** PR comment (components, active exceptions, findings), posted even when the gate breaks.

## Scope

The gate covers the **Gradle-resolved JVM dependency graph**. Out of scope (conscious debt, ADR-0025): the Docker base image layers (Oracle Linux 9 slim). Container-image scanning (Trivy/Grype) is a candidate future gap. There is no javaagent to scan anymore — tracing is the OTel SDK (ADR-0031).

## Exception policy — `osv-scanner.toml`

Fail closed: an exception **never** disables the gate; each entry needs `id`, a `reason` with justification, date and a removal criterion. An ignore without justification is rejected in review.

```toml
[[IgnoredVulns]]
id = "GHSA-xxxx-xxxx-xxxx"
reason = """<date>: <why it isn't exploitable here>; <objective removal criterion>."""
```

**Current state:** one exception — `GHSA-5jmj-h7xm-6q6v` (jackson-databind, Medium 5.3, mass-assignment). Not reachable: the app uses kotlinx.serialization; jackson is transitive of java-jwt/swagger-parser.

> **Removal criterion (updated 2026-07-08):** the OSV advisory was **revised on 2026-06-30 and no longer lists a fixed version** — all ranges have only `introduced` (2.8.0+, 2.19.0+, 2.22.0+, 3.1.0+), so the previous ">= 2.22.1" criterion is obsolete (2.22.1 is still flagged). New criterion: OSV publishes a `fixed` event and the resolved `runtimeClasspath` version is ≥ that fix. Always verify a removal with the local scanner before dropping the entry.

## When the gate goes red

1. Read the **Supply Chain Report** (package, version, available fix).
2. **Fix published?** Prefer an upgrade — bump transitives via `constraints {}` in the module's `build.gradle.kts` (e.g. `http_api` pins `jackson-databind:2.22.1` and `org.mozilla:rhino:1.9.1`) with a `because("GHSA-… fixed in X")`.
3. **No fix?** Add a documented exception with a removal criterion — and check the advisory ranges (`https://api.osv.dev/v1/vulns/<GHSA-id>`); versions can be reintroduced, and advisories can be revised.
4. Never shrink the scan scope or remove the `needs` on the `build` job.

## Running locally

```bash
./gradlew cyclonedxBom
brew install osv-scanner   # once
osv-scanner --config=osv-scanner.toml --sbom=build/reports/cyclonedx/bom.json
```

## Other security controls

| Control | Where |
|---|---|
| OWASP Top 10 (2025) code rules | `.claude/rules/security.md` (loaded for every `*.kt`) |
| Forbidden imports (`ObjectInputStream`, `MessageDigest`) | Detekt `ForbiddenImport` (ADR-0028) |
| Security headers (CSP, X-Frame-Options, nosniff, …) | `plugins/SecurityHeaders.kt` (ADR-0019) |
| JWT Bearer + rate limiting + fail-closed | [Architecture HTTP API](Architecture-HTTP-API) |
| Dependabot (weekly, grouped) | `.github/dependabot.yml` |
| No hardcoded secrets | `guard-security.sh` hook + review |

## References

[Operations](Operations) · [Architecture HTTP API](Architecture-HTTP-API) · [Architecture Fitness Functions](Architecture-Fitness-Functions) · ADR-0019 · ADR-0025 · ADR-0028
