# JVM

How the project uses the JVM for **development, testing and the build toolchain**. Production ships as a [GraalVM Native Image](GraalVM); everything else runs on a single Java 25 JDK.

---

## One JDK everywhere — Java 25 LTS (ADR-0024)

Since [ADR-0024](https://github.com/agnaldo4j/kanban-vision-api-kt/blob/main/adr/ADR-0024-detekt2-configuration-cache.md), a **single Java 25 LTS** JDK serves the Gradle daemon, the Kotlin toolchain, static analysis, and the runtime. This unified the build after Detekt 2.x removed the old constraint — Detekt 1.23.8's embedded Kotlin compiler used to abort on a Java 25 daemon, which had forced a Java 21 daemon pin.

- `.sdkmanrc` pins `java=25.0.3-tem` (Temurin). Run `sdk env` at the repo root to select it.
- `gradle.properties` intentionally does **not** hardcode `org.gradle.java.home` — the daemon uses whatever `sdk env` selected. (The Dockerfile strips any such line before the native build.)
- On macOS, do **not** use `/usr/libexec/java_home` — the JDK 25 lives in SDKMAN, not the JVM registry (only Corretto 17/8 are registered there).

```bash
sdk env
java -version        # 25.x
./gradlew --version  # confirms the Gradle JVM
```

---

## Gradle 9.6.1 & the convention plugin

The wrapper pins **Gradle 9.6.1**. `gradle.properties` enables the full performance set:

```properties
org.gradle.parallel=true
org.gradle.caching=true
org.gradle.configuration-cache=true
kotlin.code.style=official
```

All five modules share one convention plugin — `buildSrc/src/main/kotlin/kanban.kotlin-common.gradle.kts` — which applies `org.jetbrains.kotlin.jvm`, `dev.detekt`, `org.jlleitschuh.gradle.ktlint`, and `jacoco`, and sets:

- `kotlin { jvmToolchain(25); compilerOptions { freeCompilerArgs.add("-Xjsr305=strict") } }`. The toolchain is auto-provisioned by the Foojay resolver (`org.gradle.toolchains.foojay-resolver-convention` in `settings.gradle.kts`).
- Detekt: `config/detekt/detekt.yml`, `buildUponDefaultConfig = true`, `checkstyle` + `sarif` reports.
- KtLint `1.5.0`.
- Tests: `useJUnitPlatform()`, `finalizedBy jacocoTestReport`.
- JaCoCo coverage gate: `minimum = "0.98"` (ADR-0029). `check` also depends on `jacocoTestCoverageVerification` and `detektTest`.

`buildSrc` versions: Kotlin + serialization `2.4.10`, Detekt `2.0.0-alpha.5`, ktlint-gradle `14.2.0`, PITest gradle plugin `1.19.0`.

See [Development Guide](Development-Guide) for the day-to-day commands and [Quality Analysis](Quality-Analysis) for the gates.

---

## Running & packaging on the JVM

`http_api/build.gradle.kts` sets `application { mainClass.set("com.kanbanvision.httpapi.MainKt") }` and a Ktor `fatJar` block:

| Task | Result |
|---|---|
| `./gradlew :http_api:run` | Runs the app on the JVM (needs a reachable PostgreSQL — see Development Guide §3) |
| `./gradlew :http_api:buildFatJar` | Produces `kanban-vision-api.jar` |

> **Shadow 9 workaround:** the fat JAR sets `duplicatesStrategy = INCLUDE` + `mergeServiceFiles()` — without merged service files, Flyway 12's `PluginRegister` throws an NPE at startup (KTOR-8987 / GAP-AR).

The fat JAR remains the JVM artifact for local runs and experiments; the **production container is native** and does not contain a JVM.

---

## JIT: HotSpot vs the Graal compiler

Two JIT tiers appeared during the GraalVM roadmap (Phase 1, ADR-0030), before the move to AOT:

| Runtime | JIT compiler | Role |
|---|---|---|
| Temurin JRE | HotSpot C2 | Original dev/test/prod JVM |
| Oracle GraalVM JDK 25 | Graal compiler (JIT) | Phase 1 — same fat JAR, faster JIT |

Swapping Temurin's C2 for the Graal JIT (same bytecode, no AOT) already gave **+11.8% throughput and −22% p95** ([Performance Load Testing](Performance-Load-Testing) baseline #2). That validated GraalVM as a runtime before committing to Native Image, whose startup/memory wins required the AOT step in Phase 2.

---

## JIT vs AOT — when the JVM is the right tool

| | JVM (JIT) | Native Image (AOT) |
|---|---|---|
| Startup | ~1 s | ~0.12 s |
| Peak throughput | Higher (warm C2/Graal) | ~7% lower |
| Memory | Higher | ~79–94% lower |
| Build time | Seconds | Minutes (needs ~7 GB RAM) |
| Reflection/dynamic | Free | Needs reachability metadata |
| Best for | **Dev inner loop, tests, experiments** | **Production: fast cold start, density, small image** |

Dev and CI stay on the JVM because the inner loop and the test suite value fast, dynamic builds; production takes the AOT trade-off. Details on the native side: [GraalVM](GraalVM).

---

## References

[GraalVM](GraalVM) · [Development Guide](Development-Guide) · [Quality Analysis](Quality-Analysis) · [Performance Load Testing](Performance-Load-Testing) · ADR-0024 · ADR-0030
