---
type: Pattern
title: Maven Resource Filtering for Build Metadata
description: Maven resource filtering setup that bakes version and build timestamp into JAR at compile time using @...@ delimiter syntax, replacing runtime env-var fallback chains.
resource: https://github.com/roadtoarch/mono-blocks/blob/main/backend/pom.xml
tags: [maven, resource-filtering, build-metadata, versioning, docker]
timestamp: 2026-10-04T00:00:00Z
---

# Maven Resource Filtering for Build Metadata

This document records the complete Maven resource filtering setup that bakes version and build-time metadata into the application JAR at compile time, replacing the previous runtime environment-variable fallback approach.

## Why Maven Filtering Instead of Runtime Defaults

**Before (runtime fallback):**

```yaml
info:
  app:
    version: ${APP_VERSION:0.0.1-SNAPSHOT}
```

Problems with this approach:

- Requires explicit `APP_VERSION` env var injection in containers
- Falls back gracefully with `"0.0.1-SNAPSHOT"` string even in production builds — misleading
- Inconsistent metadata across environments (dev shows one value, prod another)
- No audit trail of exactly which build produced which artifact

**After (Maven filtered):**

Version embedded directly into the artifact during Maven build, always accurate regardless of container deployment configuration. The version is immutable per-JAR.

## Files Changed

### 1. pom.xml

File path: `/backend/pom.xml`

#### Properties Added

Added after `<lombok-mapstruct-binding.version>` in the `<properties>` section:

```xml
<timestamp>${maven.build.timestamp}</timestamp>
<maven.build.timestamp.format>yyyy-MM-dd HH:mm:ss</maven.build.timestamp.format>
<oci.revision>${project.version}</oci.revision>
```

| Property | Purpose | Example Value |
|---|---|---|
| `<timestamp>` | Wraps Maven's internal `maven.build.timestamp` so it survives POM reference resolution quirks | `2026-10-04 14:30:00` |
| `<maven.build.timestamp.format>` | Defines the date format applied to the timestamp | ISO-like datetime string |
| `<oci.revision>` | Image revision label for OCI/container image metadata | `0.0.1-SNAPSHOT` |

**Why wrap `maven.build.timestamp`:** Older Maven versions have a known quirk where `${maven.build.timestamp}` is not always accessible directly inside POM properties. Solution: wrap it in an intermediate property (`<timestamp>${maven.build.timestamp}</timestamp>`), then reference the wrapped property in resource files as `@timestamp@`.

#### Plugin Block Added

Added BEFORE the closing `</plugins>` tag:

```xml
<plugin>
    <groupId>org.apache.maven.plugins</groupId>
    <artifactId>maven-resources-plugin</artifactId>
    <configuration>
        <delimiters>
            <delimiter>@</delimiter>
        </delimiters>
        <resources>
            <resource>
                <directory>${project.basedir}/src/main/resources</directory>
                <filtering>true</filtering>
            </resource>
        </resources>
    </configuration>
</plugin>
```

#### Each Element Explained

**`<delimiter>@</delimiter>`**

Custom delimiter syntax allowing `@variable@` pattern instead of Maven default `${variable}`. This avoids conflict with Spring Boot's own `${...}` property placeholders used throughout `application.yml`. Without this custom delimiter, Maven would attempt to substitute Spring expressions like `${spring.application.name}` before Spring sees them, breaking YAML property resolution.

**`<filtering>true</filtering>`**

Tells Maven to scan resource files in `src/main/resources/` and replace any `@property-name@` patterns with corresponding POM properties before copying to `target/classes/`. Every file processed gets substitution applied.

**`<resources><resource>` scope**

Targets only files under `${project.basedir}/src/main/resources` (the backend module resources directory). Not broader than needed — does not affect test resources or other modules unless explicitly configured.

**Note:** This plugin configuration replaces any previous global configuration if one existed. If another plugin already configured delimiters or filters, this will override them. Verify no existing resource filtering conflicts exist before applying to other projects.

### 2. New File: application.properties

Full content at `/backend/src/main/resources/application.properties`:

```properties
# Build-time metadata — filled by Maven resource filtering (@...@ placeholders).
# Immutable per-JAR: /actuator/info always shows the exact built version and timestamp.
info.app.build=@timestamp@
info.app.version=@project.version@
```

#### Substitution Walkthrough

When Maven processes this file during the `process-resources` phase:

| Placeholder | Resolves To | Source | Example Output |
|---|---|---|---|
| `@timestamp@` | Value of `<timestamp>` property → formatted date string | `<timestamp>${maven.build.timestamp}</timestamp>` | `"2026-10-04 14:30:00"` |
| `@project.version@` | Value of `${project.version}` from POM | Root POM `<version>` element | `"0.0.1-SNAPSHOT"` (would show actual deployed version in released builds) |

Both values are baked into `target/classes/application.properties` inside the final JAR. **Immutable** — cannot be overridden by environment variables after build. These values become available via Spring Boot's `/actuator/info` endpoint under the `info.app.*` keys.

### 3. application.yml Change

Removed the `version: ${APP_VERSION:0.0.1-SNAPSHOT}` line from the `info.app:` section (approximately line 208 in `application.yml`).

The remaining `info.app:` block now contains only:

```yaml
info:
  app:
    name: ${spring.application.name}
    zone: ${APP_ZONE:local}
```

This removes the redundant definition. Spring Boot merges all property sources — `application.properties` provides `info.app.version` and `info.app.build`, while `application.yml` continues providing `info.app.name` and `info.app.zone` via env-var resolution. The result is identical metadata available through both routes, but the version now comes from the immutable Maven-filtered value.

## Property Resolution Order

Spring Boot loads property sources in this order (earlier can be overridden by later):

1. Profile-specific `.properties` files
2. `application.properties` from classpath root (**our filtered file** — `info.app.version` set here)
3. `application.yml` from classpath root (provides other properties not duplicated above)
4. Environment variables and system properties

Since `application.properties` loads before `application.yml` for same-key overrides, our Maven-filtered `info.app.version` takes precedence over any `info.app.version` defined in YAML. This ensures the compiled-in value is authoritative.

## Timing and Lifecycle

```
Maven Lifecycle Phases (relevant sections):

validate → initialize → generate-sources → process-sources → 
compile → process-resources → package ←── @...@ substitution happens HERE
         → verify → install → deploy
```

`maven-resources-plugin` runs during the `process-resources` lifecycle phase — before `compile`, before `package`, before `spring-boot-maven-plugin:repackage`. By the time the final JAR is assembled, all `@...@` substitutions have already been applied to every file in `src/main/resources/`.

Dependency chain:

1. `maven-resources-plugin:resources` — scans `src/main/resources/`, substitutes `@...@` patterns
2. `maven-compiler-plugin:compile` — compiles Java sources (reads filtered resources if needed)
3. `maven-jar-plugin:jar` — packages compiled classes + filtered resources into JAR
4. `spring-boot-maven-plugin:repackage` — repackages JAR with executable wrapper

## Caveats

**Caveat 1 — `maven.build.timestamp` quirk:** Older Maven versions do not always expose `${maven.build.timestamp}` directly in POM properties. Always use the intermediate wrapper pattern shown above (`<timestamp>${maven.build.timestamp}</timestamp>`) then reference `@timestamp@` in resource files.

**Caveat 2 — All files get processed:** Every file in `src/main/resources/` gets scanned during filtering. If you have non-YAML/non-properties files that happen to contain `@...@` syntax, they will also be modified. Ensure no such false-positive patterns exist in your resource directory.

**Caveat 3 — Test resource filtering:** Examine `target/classes/application.properties` after running `mvn process-resources -X` to verify correct substitution. Debug output will show each property being substituted.

**Caveat 4 — CI env var compatibility:** While Maven filtering eliminates most env var needs, ensure `APP_VERSION` env var is still correctly injected in CI pipelines if any remaining `${APP_VERSION:...}` fallback chains exist elsewhere in `application.yml`. The CI system should pass the actual desired version string; the POM version serves as fallback when CI does not set it.

## CI/CD Integration

In CI pipelines, ensure `APP_VERSION` env var is correctly injected so any remaining `${APP_VERSION:default}` fallback chains work consistently. The CI system should pass the actual desired version string; the POM version serves as fallback when CI does not set it.

For Docker integration: the `_JAVA_OPTIONS` memory flags mentioned in the Dockerfile documentation (e.g., `-Xmx4g -XX:+UseParallelGC`) are separate from Maven resource filtering. Both run during the same CI build pipeline but serve different purposes.

## Replication Checklist for Other Projects

To replicate Maven resource filtering in another Spring Boot project:

1. Add `<timestamp>`, `<maven.build.timestamp.format>`, and optionally `<oci.revision>` to POM `<properties>` section
2. Add `maven-resources-plugin` with `<delimiter>@</delimiter>` and `<filtering>true</filtering>`
3. Create `src/main/resources/application.properties` with `info.app.build=@timestamp@` and `info.app.version=@project.version@`
4. Remove conflicting version definition from `application.yml` `info.app:` block
5. Optionally remove any runtime `${APP_VERSION:...}` fallback chains in `application.yml` — replaced by filtered value
6. Verify output in `target/classes/application.properties` after running `mvn process-resources`

## Verification

After building:

```bash
cd backend
mvn clean package -DskipTests
unzip -p target/demo-blocks-backend-*.jar BOOT-INF/classes/application.properties
```

Expected output should show substituted values, not `@...@` placeholders:

```properties
info.app.build=2026-10-04 14:30:00
info.app.version=0.0.1-SNAPSHOT
```

---

## Citations

[1] [Apache Maven Resources Plugin Documentation](https://maven.apache.org/plugins/maven-resources-plugin/)

[2] [Spring Boot Externalized Configuration](https://docs.spring.io/spring-boot/reference/features/configuration-externalized.html)
