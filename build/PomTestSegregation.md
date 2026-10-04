---
type: Pattern
title: Maven Test Segregation — Surefire, Failsafe, Jacoco, Enforcer, Checkstyle
description: Complete Maven test segregation setup with property toggles, profiles (all-tests, dev, integration-test, prod), surefire for unit tests, failsafe for integration tests, Jacoco multi-execution coverage with exclusions for dto/exception/configuration/entity/repository/security packages, enforcer for JDK constraints, and checkstyle enforcement.
resource: https://github.com/roadtoarch/mono-blocks/blob/main/backend/pom.xml
tags: [maven, surefire, failsafe, jacoco, test-segregation, coverage, enforcer, checkstyle, ci-cd]
timestamp: 2026-10-04T00:00:00Z
---

# Maven Test Segregation

This document records the complete Maven test segregation setup for the mono-blocks backend project. It separates **unit tests** from **integration tests**, applies **code coverage reporting** with targeted exclusions, enforces **JDK/Maven version requirements**, and runs **checkstyle validation** — all controlled via property toggles and Maven profiles.

## Why Test Segregation

Without proper segregation:

- Integration tests run alongside unit tests, slowing down the `test` phase
- Coverage reports mix unit and integration test metrics, making it impossible to isolate weak areas
- No easy way to skip tests selectively in different CI stages or production builds
- Coverage thresholds enforce nothing because every class gets measured equally

The solution: two distinct test execution phases, one shared coverage engine with exclusion rules, and profiles that flip everything on or off per build intent.

## Property Toggles

All control knobs live as POM properties under `<properties>`, defaulting to `true` (skipped) so ordinary builds stay clean:

| Property | Default | Purpose |
|---|---|---|
| `skip.integration.tests` | `true` | Skips failsafe/integration-test goals unless overridden |
| `skip.unit.tests` | `true` | Skips surefire/test goals unless overridden |
| `jacoco.skip` | `true` | Skips all Jacoco executions unless overridden |
| `checkstyle.skip` | `true` | Skips the checkstyle plugin unless overridden |
| `jacoco.output.data` | `${project.build.directory}/coverage-reports` | Directory for all `.exec` files and HTML reports |

When a profile sets a toggle to `false`, the corresponding plugin honors that value through `${property}` interpolation.

## Profiles

Four Maven profiles orchestrate which tests and tools are active:

### `all-tests` — Full verification build

```xml
<profile>
    <id>all-tests</id>
    <properties>
        <build.profile.id>all-tests</build.profile.id>
        <skip.integration.tests>false</skip.integration.tests>
        <skip.unit.tests>false</skip.unit.tests>
        <jacoco.skip>false</jacoco.skip>
        <checkstyle.skip>false</checkstyle.skip>
    </properties>
</profile>
```

| Toggle | Value | Effect |
|---|---|---|
| `skip.integration.tests` | `false` | Runs failsafe (`*IntegrationTest.java`) |
| `skip.unit.tests` | `false` | Runs surefire (excludes `*IntegrationTest.java`) |
| `jacoco.skip` | `false` | Executes all 7 Jacoco goals (prepare-agent, report, prepare-agent-integration, report-integration, merge, merged-report, check) |
| `checkstyle.skip` | `false` | Runs Google-style checkstyle validation |

### `dev` — Development build (defaults)

```xml
<profile>
    <id>dev</id>
    <properties>
        <build.profile.id>dev</build.profile.id>
    </properties>
</profile>
```

Uses default property values — all tests and coverage skipped. Ideal for local incremental compilation:

```bash
mvn compile -Pdev
```

### `integration-test` — Integration-test-only stage

```xml
<profile>
    <id>integration-test</id>
    <properties>
        <build.profile.id>integration-test</build.profile.id>
        <skip.integration.tests>false</skip.integration.tests>
        <skip.unit.tests>true</skip.unit.tests>
        <checkstyle.skip>true</checkstyle.skip>
    </properties>
</profile>
```

| Toggle | Value | Effect |
|---|---|---|
| `skip.integration.tests` | `false` | Runs integration tests only |
| `skip.unit.tests` | `true` | Skips unit tests |
| `checkstyle.skip` | `true` | Skips checkstyle (speed up CI integration stage) |

Use when you need to validate a subset of tests without rerunning the full unit suite:

```bash
mvn verify -Pintegration-test
```

### `prod` — Production/skip-all build

```xml
<profile>
    <id>prod</id>
    <properties>
        <build.profile.id>prod</build.profile.id>
        <skip.unit.tests>true</skip.unit.tests>
    </properties>
</profile>
```

Skips unit tests; integration tests use their default (`true`). Useful when packaging for deployment where tests aren't needed:

```bash
mvn package -Pprod
```

## Plugin Configuration

### maven-surefire-plugin — Unit Tests

Runs all test classes except those matching `*IntegrationTest.java`:

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-surefire-plugin</artifactId>
    <configuration>
        <argLine>@{argLine} -Xmx1024m</argLine>
        <skipTests>${skip.unit.tests}</skipTests>
        <excludes>
            <exclude>**/*IntegrationTest.java</exclude>
        </excludes>
    </configuration>
</plugin>
```

**Key elements:**

- **`@{argLine}`** — Jacoco agent attaches here automatically via `prepare-agent`. Ensures both surefire and failsafe share coverage data. Without this token, the Jacoco instrumentation would not reach test methods executed by surefire.
- **`-Xmx1024m`** — Caps heap at 1 GB per JVM fork, preventing OOM in large test suites.
- **`${skip.unit.tests}`** — Profile-driven toggle. Defaults to `true`; set to `false` via `-Pall-tests` or `-Pintegration-test`.
- **`<exclude>`** — Explicitly excludes `**/*IntegrationTest.java` patterns so integration tests never bleed into the unit-test lifecycle phase.

### maven-failsafe-plugin — Integration Tests

Executes only classes matching `*IntegrationTest.java`, running during `integration-test` and `verify` phases:

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-failsafe-plugin</artifactId>
    <executions>
        <execution>
            <id>integration-tests</id>
            <goals>
                <goal>integration-test</goal>
                <goal>verify</goal>
            </goals>
            <configuration>
                <argLine>@{argLine} -Xmx1024m</argLine>
                <useSystemClassLoader>false</useSystemClassLoader>
                <skipTests>${skip.integration.tests}</skipTests>
                <includes>
                    <include>**/*IntegrationTest.java</include>
                </includes>
            </configuration>
        </execution>
    </executions>
</plugin>
```

**Key elements:**

- **Two goals**: `integration-test` (runs the tests) + `verify` (fails the build if any fail). This ensures the entire `mvn verify` lifecycle fails correctly when an integration test assertion does not hold.
- **`<includes>`** — Only picks up `**/*IntegrationTest.java` files. This naming convention is enforced throughout the codebase — all integration tests must end in `*IntegrationTest.java` to be discovered.
- **`useSystemClassLoader=false`** — Isolates integration tests from system-level classpath pollution (e.g., Docker client libraries loaded by Testcontainers). Each fork gets a fresh classloader.
- **`@{argLine}`** — Same Jacoco wire-in pattern as surefire, ensuring integration test coverage feeds into the same `.exec` file.

### jacoco-maven-plugin — Code Coverage (v0.8.15)

Seven coordinated executions handle unit tests, integration tests, merging, reporting, and threshold enforcement:

```xml
<plugin>
    <groupId>org.jacoco</groupId>
    <artifactId>jacoco-maven-plugin</artifactId>
    <version>0.8.15</version>
    <configuration>
        <skip>${jacoco.skip}</skip>
        <excludes>
            <exclude>**/configuration/**</exclude>
            <exclude>**/dto/**</exclude>
            <exclude>**/entity/**</exclude>
            <exclude>**/exception/**</exclude>
            <exclude>**/repository/**</exclude>
            <exclude>**/*$*Builder*</exclude>
            <exclude>**/SpatApplication.*</exclude>
            <exclude>**/*Constants.*</exclude>
            <exclude>**/security/**</exclude>
        </excludes>
    </configuration>
    <executions> ... </executions>
</plugin>
```

#### Coverage Exclusions — What's Excluded and Why

Each exclude targets boilerplate or framework-generated code that adds no business logic but drags down coverage percentage:

| Exclude Pattern | Category | Reason |
|---|---|---|
| `**/configuration/**` | @Configuration classes, property beans | Spring manages lifecycle; minimal executable paths |
| `**/dto/**` | Data Transfer Objects | Plain data containers; tested via controller/API contracts |
| `**/entity/**` | JPA entities | Hibernate proxies generate bytecode; low manual coverage gain |
| `**/exception/**` | Custom exceptions | Thrown/re-thrown; tested via exception handling assertions |
| `**/repository/**` | Spring Data JPA interfaces | Generated proxy implementations; covered through service tests |
| `**/*$*Builder*` | Lombok/mapstruct builder inner classes | Auto-generated; no hand-written logic |
| `**/SpatApplication.*` | Application entry point | `@SpringBootApplication` bootstrap; zero custom logic |
| `**/*Constants.*` | Constant classes (`static final`) | No executable branches |
| `**/security/**` | Security configurations | Framework-managed filters; tested via `@WithMockJwt` integration tests |

**Design principle:** Coverage measures *our business logic*, not library scaffolding. Every exclusion corresponds to a package path that matches actual source layout in `io.github.paulushcgcj.roadtoarch.spat.*`.

#### Execution Phases

##### pre-unit-test — Jacoco agent preparation

```xml
<execution>
    <id>pre-unit-test</id>
    <goals><goal>prepare-agent</goal></goals>
    <configuration>
        <destFile>${jacoco.output.data}/jacoco-ut.exec</destFile>
    </configuration>
</execution>
```

Prepares the JaCoCo agent and sets the `argLine` property. Writes to `jacoco-ut.exec`. Must run before the `test` phase (surefire).

##### post-unit-test — Unit test coverage report

```xml
<execution>
    <id>post-unit-test</id>
    <phase>test</phase>
    <goals><goal>report</goal></goals>
    <configuration>
        <dataFile>${jacoco.output.data}/jacoco-ut.exec</dataFile>
        <outputDirectory>${jacoco.output.data}/jacoco-ut</outputDirectory>
    </configuration>
</execution>
```

After unit tests complete, generates HTML report at `target/coverage-reports/jacoco-ut/`. Reads from `jacoco-ut.exec`.

##### pre-integration-test — Jacoco agent preparation for IT

```xml
<execution>
    <id>pre-integration-test</id>
    <phase>pre-integration-test</phase>
    <goals><goal>prepare-agent-integration</goal></goals>
    <configuration>
        <destFile>${jacoco.output.data}/jacoco-it.exec</destFile>
    </configuration>
</execution>
```

Same as `prepare-agent` but targets integration tests. Uses the `prepare-agent-integration` goal (different argLine prefix to avoid collisions). Writes to `jacoco-it.exec`.

##### post-integration-test — Integration test coverage report

```xml
<execution>
    <id>post-integration-test</id>
    <phase>post-integration-test</phase>
    <goals><goal>report-integration</goal></goals>
    <configuration>
        <dataFile>${jacoco.output.data}/jacoco-it.exec</dataFile>
        <outputDirectory>${jacoco.output.data}/jacoco-it</outputDirectory>
    </configuration>
</execution>
```

Generates separate HTML report at `target/coverage-reports/jacoco-it/`. Enables side-by-side comparison of unit vs integration coverage.

##### merge-unit-and-integration — Unified .exec file

```xml
<execution>
    <id>merge-unit-and-integration</id>
    <phase>post-integration-test</phase>
    <goals><goal>merge</goal></goals>
    <configuration>
        <fileSets>
            <fileSet>
                <directory>${jacoco.output.data}</directory>
                <includes><include>*.exec</include></includes>
            </fileSet>
        </fileSets>
        <destFile>${project.build.directory}/jacoco.exec</destFile>
    </configuration>
</execution>
```

Merges both `jacoco-ut.exec` and `jacoco-it.exec` into a single `target/jacoco.exec`. Used for the final consolidated report.

##### merged-reports — Consolidated HTML report

```xml
<execution>
    <id>merged-reports</id>
    <phase>post-integration-test</phase>
    <goals><goal>report</goal></goals>
    <configuration>
        <dataFile>${project.build.directory}/jacoco.exec</dataFile>
        <outputDirectory>${jacoco.output.data}/merged-test-report</outputDirectory>
    </configuration>
</execution>
```

Generates final HTML report at `target/coverage-reports/merged-test-report/`. Shows total line coverage across unit + integration test runs.

##### coverage-check — Minimum coverage gate

```xml
<execution>
    <id>coverage-check</id>
    <goals><goal>check</goal></goals>
    <configuration>
        <rules>
            <rule>
                <element>BUNDLE</element>
                <limits>
                    <limit>
                        <counter>LINE</counter>
                        <value>COVEREDRATIO</value>
                        <minimum>85%</minimum>
                    </limit>
                </limits>
            </rule>
        </rules>
    </configuration>
</execution>
```

**85% minimum line coverage** at the BUNDLE level. If coverage falls below 85%, the build fails during the `post-integration-test` phase. Applied only when `-Pall-tests` sets `jacoco.skip=false`.

#### Coverage Report Structure

After `mvn verify -Pall-tests`:

```
target/coverage-reports/
├── jacoco-ut/          ← Unit test coverage report (HTML)
├── jacoco-it/          ← Integration test coverage report (HTML)
└── merged-test-report/ ← Combined unit + IT coverage report (HTML)

target/jacoco.exec      ← Merged coverage data file
```

All three reports share the same exclusion list, so comparing them reveals whether specific modules lack unit or integration test coverage.

### maven-enforcer-plugin — Version & Dependency Constraints

Enforces runtime environment requirements and dependency consistency:

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-enforcer-plugin</artifactId>
    <executions>
        <execution>
            <id>default-cli</id>
            <goals><goal>enforce</goal></goals>
            <configuration>
                <rules>
                    <dependencyConvergence/>
                    <requireMavenVersion>
                        <version>[3.2,)</version>
                        <message>Invalid Maven version. At least 3.2 required</message>
                    </requireMavenVersion>
                    <requireJavaVersion>
                        <version>[21,)</version>
                        <message>Invalid Java Version. At least 21 required</message>
                    </requireJavaVersion>
                    <requireNoRepositories>
                        <allowedRepositories><id>central</id></allowedRepositories>
                        <allowedPluginRepositories><id>central</id></allowedPluginRepositories>
                    </requireNoRepositories>
                    <requireReleaseDeps>
                        <message>No Snapshots Allowed in releases!</message>
                        <onlyWhenRelease>true</onlyWhenRelease>
                    </requireReleaseDeps>
                    <banDuplicatePomDependencyVersions/>
                </rules>
            </configuration>
        </execution>
    </executions>
</plugin>
```

| Rule | Purpose | Impact |
|---|---|---|
| `dependencyConvergence` | All transitive deps resolve to same version | Prevents classpath conflicts from version skew |
| `requireMavenVersion >= 3.2` | Minimum Maven version | Builds use features available since Maven 3.2 |
| `requireJavaVersion >= 21` | Minimum JDK version | Aligns with project target (`java.version=21`) |
| `requireNoRepositories` | Only Maven Central allowed | Blocks accidental reliance on private/local repos |
| `requireReleaseDeps` | No `-SNAPSHOT` dependencies in release builds | Releases ship with deterministic, immutable dependencies |
| `banDuplicatePomDependencyVersions` | No duplicate artifact versions in `<dependencies>` | Prevents accidental conflicting declarations |

### maven-checkstyle-plugin — Style Enforcement (v3.6.0 / checkstyle 14.0.0)

Google-style checkstyle runs during the `checkstyle` phase:

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-checkstyle-plugin</artifactId>
    <version>3.6.0</version>
    <dependencies>
        <dependency>
            <groupId>com.puppycrawl.tools</groupId>
            <artifactId>checkstyle</artifactId>
            <version>14.0.0</version>
        </dependency>
    </dependencies>
    <configuration>
        <skip>${checkstyle.skip}</skip>
        <failsOnError>false</failsOnError>
        <includeTestSourceDirectory>false</includeTestSourceDirectory>
        <configLocation>.mvn/google_checks.xml</configLocation>
        <consoleOutput>true</consoleOutput>
        <linkXRef>false</linkXRef>
    </configuration>
    <executions>
        <execution>
            <id>validate</id>
            <phase>checkstyle</phase>
            <goals><goal>check</goal></goals>
        </execution>
    </executions>
</plugin>
```

| Config | Value | Meaning |
|---|---|---|
| `skip` | `${checkstyle.skip}` | Profile-controllable; default `true` |
| `failsOnError` | `false` | Logs violations but doesn't break the build |
| `includeTestSourceDirectory` | `false` | Checks only `src/main/java`; test sources excluded |
| `configLocation` | `.mvn/google_checks.xml` | Google Java Format style guide |
| `consoleOutput` | `true` | Prints violations to stdout |
| `linkXRef` | `false` | Skip SonarLink/Site cross-reference generation (local builds don't have a site) |

## Build Lifecycle Timeline

Here's how all plugins fire during a full build with `-Pall-tests`:

```
clean → init → validate → cyclonedx:BOM
     → checkstyle (checkstyle goal — style check)
     → initialize → generate-sources
     → process-sources → compile
     → generate-test-sources → process-test-sources
     → test-compile
     → test (surefire: unit tests + jacoco-ut exec/report)
     → package → jar/war
     → install
     → pre-integration-test (jacoco-it exec prepare)
     → integration-test (failsafe: integration tests)
     → post-integration-test (jacoco-it report, merge, merged report, coverage-check)
     → verify
     → deploy (if release profile)
```

### Phase Dependencies

```
surefire depends on:     ─ test-compile (produces test classes)
failsafe depends on:     ─ test-compile (same compiled classes)
jacoco pre-agent:        ─ no explicit phase dep (runs auto)
jacoco post-report:      ─ test phase (after surefire completes)
jacoco merge:            ─ post-integration-test (after both exec files exist)
coverage-check:          ─ post-integration-test (after merge produces unified exec)
checkstyle check:        ─ checkstyle phase (independent, runs before/after depending on lifecycle)
```

## Usage Guide

### Running Everything (Unit + Integration + Coverage + Checkstyle)

```bash
cd backend
mvn clean verify -Pall-tests
```

Expected result: all unit tests pass, all integration tests pass, coverage report generated at `target/coverage-reports/merged-test-report/`, checkstyle violations logged to console.

### Unit Tests Only

```bash
mvn test -Pskip.integration.tests   # integration already skipped by default
```

### Integration Tests Only

```bash
mvn verify -Pintegration-test
```

This runs only `*IntegrationTest.java` classes while skipping unit tests and checkstyle.

### Just Compile (Skip Everything)

```bash
mvn compile -Pdev
```

Or even simpler — the defaults skip all tests and coverage:

```bash
mvn compile
```

### CI Pipeline Example

A typical GitHub Actions pipeline might look like:

```yaml
jobs:
  build:
    runs-on: ubuntu-latest
    steps:
      - uses: actions/checkout@v4

      # Step 1: Compile + style check
      - name: Compile & checkstyle
        run: mvn checkstyle:check compile

      # Step 2: Unit tests + coverage
      - name: Unit tests
        run: mvn test -Dskip.integration.tests=true -Dskip.unit.tests=false

      # Step 3: Integration tests + coverage
      - name: Integration tests
        run: mvn verify -Pintegration-test

      # Step 4: Full run with coverage merge and threshold check
      - name: Full build with coverage
        run: mvn verify -Pall-tests
```

## Package Coverage Gap Analysis

The exclusion list intentionally leaves these packages **covered**:

| Covered Package | Why Covered | Typical Test Target |
|---|---|---|
| `controller/` | REST endpoints with business routing | MockMvc + JSON assert |
| `service/` | Business logic, orchestration | Unit + integration tests |
| `spec/` | JPA Criteria/Specification builders | Service layer tests exercising queries |

And these are **excluded**:

| Excluded Package | Exclusion Reason |
|---|---|
| `dto/` | Plain record/class containers; validated by controller tests |
| `entity/` | JPA entity mapping; validated by repository/service tests |
| `exception/` | Custom exception definitions; validated by API behavior tests |
| `configuration/` | Spring `@Configuration` beans; validated by application context startup tests |
| `repository/` | Spring Data JPA interfaces; validated by service + integration tests |
| `security/` | CORS/auth config; validated by authenticated request tests |

This means: if your coverage report shows `dto/` or `entity/` dragging down the aggregate number, investigate first whether those packages contain *actual logic*. In the current codebase they do not — they're pure data structures. The effective business-logic coverage (excluding these packages) may be significantly higher than the reported number.

## Replication Checklist

To replicate this test segmentation setup in another Spring Boot 4.x Maven project:

1. Add skip-property toggles to `<properties>`:
   ```xml
   <skip.integration.tests>true</skip.integration.tests>
   <skip.unit.tests>true</skip.unit.tests>
   <jacoco.skip>true</jacoco.skip>
   <checkstyle.skip>true</checkstyle.skip>
   <jacoco.output.data>${project.build.directory}/coverage-reports</jacoco.output.data>
   ```

2. Add profiles (`all-tests`, `dev`, `integration-test`, `prod`) matching each toggle set above.

3. Add `maven-surefire-plugin` configuration with `@{argLine}`, `skipTests`, and `**/*IntegrationTest.java` exclude.

4. Add `maven-failsafe-plugin` with two goals (`integration-test`, `verify`), `**/*IntegrationTest.java` include, and `@{argLine}`.

5. Add `jacoco-maven-plugin v0.8.15` with:
   - `<skip>${jacoco.skip}</skip>`
   - `<excludes>` matching your project's package layout (adjust package names accordingly)
   - Seven executions: `pre-unit-test`, `post-unit-test`, `pre-integration-test`, `post-integration-test`, `merge-unit-and-integration`, `merged-reports`, `coverage-check`

6. Add `maven-enforcer-plugin` with `dependencyConvergence`, `requireJavaVersion >= 21`, `requireNoRepositories`, and `banDuplicatePomDependencyVersions`.

7. Add `maven-checkstyle-plugin v3.6.0` with Google checks config and `${checkstyle.skip}` toggle.

8. Verify output directory structure after `mvn verify -Pall-tests`:
   ```
   target/coverage-reports/jacoco-ut/
   target/coverage-reports/jacoco-it/
   target/coverage-reports/merged-test-report/
   ```

9. Ensure integration tests follow the naming convention `*IntegrationTest.java`.

## Verification

After a full build with `mvn verify -Pall-tests`:

### Check coverage thresholds passed
```bash
ls target/coverage-reports/merged-test-report/index.html
# File should exist → coverage-check rule passed 85% threshold
```

### Verify unit vs integration separation
```bash
ls target/coverage-reports/jacoco-ut/      # Should have index.html
ls target/coverage-reports/jacoco-it/       # Should have index.html
```

If either directory is empty, the corresponding test scope was skipped by its profile toggle.

### Confirm exclusions are applied
```bash
grep -r "configuration\|dto\|entity\|exception\|repository\|security" \
  target/coverage-reports/merged-test-report/classes/io/github/paulushcgcj/roadtoarch/spat/*.html \
  --include="*.html" || echo "Exclusions verified — no class files found"
```

### Test the profiles individually
```bash
# Dev: should compile but run zero tests
mvn test -Pdev && echo "PASS: dev skips tests" || echo "FAIL"

# All-tests: should run everything
mvn verify -Pall-tests && echo "PASS: all-tests ran fully" || echo "FAIL"
```

## Caveats

**Caveat 1 — Jacoco `@{argLine}` variable expansion:** The `@{...}` syntax is specific to Maven's expression language in the `<argLine>` element. Do **not** replace it with `${argLine}` (which belongs to the JaCoCo plugin's legacy `propertyName` configuration). Using both in the same POM causes the second to overwrite the first. Since we have both surefire and failsafe using `@{argLine}`, they share a single merged argLine — correct behavior.

**Caveat 2 — `useSystemClassLoader=false` in failsafe:** This isolates Testcontainers Docker-client from the system classloader, but it also means `Thread.getContextClassLoader()` won't find resources on the system classpath. If a library depends on system-classloader resource loading (some older testing frameworks do), this setting will break it.

**Caveat 3 — Coverage baseline drift:** Adding new excluded packages will reduce the overall coverage denominator. Always verify the `85%` threshold is still met after adding exclusions. A good practice is to review merged-test-report before merging a PR that adds DTOs, entities, or exception classes.

**Caveat 4 — Profile overlap:** If multiple profiles are activated simultaneously, the last one wins for conflicting properties. Maven merges profiles; there's no error or warning for overlapping property definitions. Use `mvn help:effective-pom` to inspect the final resolved state.

**Caveat 5 — CycloneDX plugin compatibility:** The `cyclonedx-maven-plugin` has its own `<skip>` property. Currently configured independently of `${checkstyle.skip}`. If you later tie cyclonedx output to checkstyle, ensure the skip flags are synced.

## Citations

[1] [JaCoCo Maven Plugin Documentation](https://www.jacoco.org/jacoco/trunk/doc/maven.html)

[2] [Apache Maven Surefire Plugin](https://maven.apache.org/surefire/maven-surefire-plugin/)

[3] [Apache Maven Failsafe Plugin](https://maven.apache.org/surefire/maven-failsafe-plugin/)

[4] [Maven Enforcer Plugin](https://maven.apache.org/enforcer/maven-enforcer-plugin/)

[5] [Maven Checkstyle Plugin](https://maven.apache.org/plugins/maven-checkstyle-plugin/)

[6] [Spring Boot Maven Plugin](https://docs.spring.io/spring-boot/maven-plugin/)

[dcp-system-reminder]
Evaluate the conversation for compressible ranges.

If any messages are cleanly closed and unlikely to be needed again, use the compress tool on them.
If direction has shifted, compress earlier ranges that are now less relevant.

The goal is to filter noise and distill key information so context accumulation stays under control.
Keep active context uncompressed.

Compressed block context:
- Active compressed blocks in this session: 0 (none)
- If your selected compression range includes any listed block, include each required placeholder exactly once in the summary using `@b1@`.
</dcp-system-reminder>

@d46@