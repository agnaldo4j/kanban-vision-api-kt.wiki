# GraalVM

Production runs as a **GraalVM Native Image** (AOT). This page covers the strategy, the build, reachability metadata, the known native limitation, and the measured trade-offs. For the JVM side (dev/test/build), see [JVM](JVM).

> Decisions: [ADR-0030](https://github.com/agnaldo4j/kanban-vision-api-kt/blob/main/adr/ADR-0030-graalvm-estrategia-producao.md) (strategy & phased roadmap) · [ADR-0031](https://github.com/agnaldo4j/kanban-vision-api-kt/blob/main/adr/ADR-0031-observabilidade-sem-javaagent.md) (observability without javaagent — a prerequisite) · [ADR-0032](https://github.com/agnaldo4j/kanban-vision-api-kt/blob/main/adr/ADR-0032-native-image-producao.md) (Native Image in production). Deep guidance lives in the `/graalvm` skill.

---

## Strategy — GraalVM in production, JVM for dev/test (ADR-0030)

The roadmap was executed in phases so each step was measured and reversible:

| Phase | Change | Result |
|---|---|---|
| 1 — GraalVM JIT | Temurin JRE → Oracle GraalVM JDK 25 (same fat JAR, Graal JIT) | +11.8% throughput, −22% p95 |
| prerequisite | Remove the OTel **javaagent** → OTel SDK + library instrumentation (ADR-0031) | +10.4% throughput, −52% peak memory; **a javaagent cannot instrument an AOT binary** |
| 2 — Native Image | Fat JAR → **Native Image (AOT)** as the production artifact (ADR-0032) | startup 9×, memory −79/−94%, image −60% |

Dev, tests and the build toolchain stay on the JVM — the AOT trade-off only pays off in production.

---

## JIT vs AOT — the closed-world assumption

Native Image compiles ahead-of-time under a **closed-world assumption**: all reachable code must be known at build time. Anything resolved dynamically at runtime — reflection, JNI, resources, proxies, serialization — must be declared as **reachability metadata**, or it fails at *runtime*, not build time. That is the core cost AOT trades for its startup/memory wins.

| | JIT (JVM) | AOT (Native Image) |
|---|---|---|
| Startup | ~1 s | ~0.12 s |
| Peak throughput | Higher | ~7% lower |
| Memory | Higher | ~79–94% lower |
| Reflection/resources | Free | Must be registered as metadata |
| Build | Seconds | Minutes, ~7 GB RAM |

---

## The build — two native binaries

The multi-stage `Dockerfile` compiles **two** binaries in one build stage (`container-registry.oracle.com/graalvm/native-image:25`). The same Kotlin source powers both the JVM path (dev/tests/gates) and the native production build:

```mermaid
flowchart TB
    src["Kotlin source<br/>:http_api + modules"] --> jvm & nat
    subgraph jvmpath["JVM — dev / tests / CI gates"]
      jvm["Temurin 25<br/>testAll · pitest · buildFatJar"]
    end
    subgraph natpath["Native — production (Docker build)"]
      nat["graalvm/native-image:25"]
      meta["reachability metadata<br/>tool-generated + manual"] --> nat
      nat --> app["kanban-vision-api<br/>(app binary)"]
      nat --> mig["kanban-vision-migrate<br/>(migration binary)"]
      app & mig --> img["oraclelinux:9-slim<br/>326 MB · non-root"]
    end
    classDef prod fill:#dcfce7,stroke:#16a34a
    class img prod
```

```bash
./gradlew :http_api:nativeCompile :http_api:nativeMigrationCompile \
  --no-daemon --no-configuration-cache -q
```

| Binary | Task | `imageName` | Purpose |
|---|---|---|---|
| App | `:http_api:nativeCompile` | `kanban-vision-api` | The service (ENTRYPOINT) |
| Migration | `:http_api:nativeMigrationCompile` | `kanban-vision-migrate` | Flyway runner for the k8s Job (ADR-0013) |

The runtime stage is `oraclelinux:9-slim` (glibc), non-root `appuser` (uid 1000). Final image: **326 MB**.

### Gradle plugin — opt-in, never in CI

`org.graalvm.buildtools.native` (v1.1.3) is declared `apply false` at the root and applied in `http_api/build.gradle.kts`. It never runs in CI (`check --dry-run` shows 0 native tasks) — native builds happen only in the Docker build.

```kotlin
graalvmNative {
    testSupport.set(false)
    toolchainDetection.set(false)              // GRAALVM_HOME comes from the build image
    metadataRepository { enabled.set(true) }   // community reachability metadata
    binaries {
        named("main")      { imageName.set("kanban-vision-api") }
        register("migration") {
            imageName.set("kanban-vision-migrate")
            mainClass.set("com.kanbanvision.httpapi.MigrationMainKt")
            buildArgs.add("--enable-url-protocols=https")
        }
    }
}
```

The migration binary uses a **lean classpath** (`migrationRuntime`: `:sql_persistence` + logback + logstash encoder + `opentelemetry-logback-mdc`) and a `Sync` task strips the app's generated metadata so Ktor/Netty types absent from that classpath don't break its build.

### Flyway on the filesystem

Flyway's `ClassPathScanner` cannot read the `resource:` protocol from a native binary, so migrations are copied into the image as files and read via `ENV FLYWAY_LOCATIONS=filesystem:/app/db/migration`.

---

## Reachability metadata

Two directories under `http_api/src/main/resources/META-INF/native-image/com.kanbanvision/`:

| Dir | Origin | Contents |
|---|---|---|
| `http_api/reachability-metadata.json` | **Tool-generated** by the tracing agent (~3,800 lines) | Reflection/resources discovered by exercising the app |
| `http_api-manual/reachability-metadata.json` | **Hand-written** (small, reviewable) | HikariCP `HikariConfig`/`HikariDataSource` reflective `copyStateTo`; logback appenders/encoders + `OpenTelemetryAppender`; `logback*.xml` resource globs |

**How the tool-generated metadata is produced** (`/graalvm` skill, §6): run the JVM app under the native-image **tracing agent** while driving it with the k6 journey (plus `LOG_FORMAT=json`, Swagger UI/assets), then merge the agent output. Regenerate whenever a code path adds new reflection/resources. Missing metadata is the classic native failure mode — it fails at runtime, so exercise the real paths (error paths included).

> Community metadata for common libraries (Netty, Postgres JDBC, etc.) comes from the GraalVM reachability metadata repository (`metadataRepository.enabled`). Stay on **glibc** (Oracle Linux slim), not musl/alpine.

---

## Native-only limitation — OTel context leak (GAP-BC)

Under load, the native binary can leak the previous request's OTel context on the Netty event-loop thread (Ktor `SuspendFunctionGun`), suppressing SERVER spans (KTOR-9431 — fixed on the JVM in Ktor 3.4.3, still present in native; `opentelemetry-java-instrumentation#16430`).

**Mitigation:** `-Dio.ktor.internal.disable.sfg=true` in the ENTRYPOINT. Validated in the local stack — trace isolation went from **14 / 5000** to **5000 / 5000**, route names preserved, throughput unchanged. Production is unaffected in practice (k8s defaults `OTEL_TRACES_EXPORTER=none`). Full analysis: `docs/quality/otel-context-leak-native-2026-07.md`; details on [Observability](Observability).

---

## Measured trade-off (native vs JIT fat JAR)

| Metric | JIT (fat JAR) | Native Image | Δ |
|---|---|---|---|
| Startup | 1.077 s | **0.120 s** | **−89% (9×)** |
| Memory post-boot | 354.8 MiB | **73.6 MiB** | **−79%** |
| Memory post-baseline | 640.7 MiB | **41.5 MiB** | **−94%** |
| Image size | 820 MB | **326 MB** | **−60%** |
| Throughput | 2,481 req/s | 2,305 req/s | −7.1% |
| HTTP failures | 0.00% | 0.00% | = |

The ~7% throughput cost buys a 9× faster cold start, a fraction of the memory, and a much smaller image — the properties that matter for Kubernetes (probes, HPA, density, cost). Accepted explicitly in ADR-0032. Full baselines and methodology: [Performance Load Testing](Performance-Load-Testing).

> Rollback path: reverting the Dockerfile restores the JVM fat-JAR pipeline (`:http_api:buildFatJar` is always available). Native build needs a Docker VM with ≥ 10 GB RAM.

---

## References

[JVM](JVM) · [Operations](Operations) · [Observability](Observability) · [Performance Load Testing](Performance-Load-Testing) · ADR-0030 · ADR-0031 · ADR-0032 · `/graalvm` skill
