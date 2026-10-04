---
type: Pattern
title: Micrometrics Configuration via YAML
description: Complete approach to Micrometer metrics configuration using purely YAML-driven settings under management.metrics.*, replacing the previous Java-based HrsMetricConfiguration class.
resource: https://github.com/roadtoarch/mono-blocks/blob/main/backend/src/main/resources/application.yml
tags: [micrometer, metrics, actuator, prometheus, configuration, yaml]
timestamp: 2026-10-04T00:00:00Z
---

# Micrometrics Configuration via YAML

This document records the complete approach to Micrometer metrics configuration in this project — moving from a Java `@Configuration` class (`HrsMetricConfiguration`) to purely YAML-driven configuration under `management.metrics.*`.

## Background Context

The original approach used a dedicated Java `@Configuration` class named `HrsMetricConfiguration`, adapted from code originally written for a WebFlux project (package `ca.bc.gov.nrs.hrs.configuration`). This design contained three bean methods and two supporting filter methods:

| Method | Type | Purpose |
|---|---|---|
| `metricsCommonTags()` | Bean method returning `MeterRegistryCustomizer<CompositeMeterRegistry>` | Applied common tags (version, app name, zone) to every meter emitted by the application |
| `prometheusConfiguration()` | Bean method returning `Consumer<MeterRegistry>` | Stub doing nothing — returned `MeterRegistry::config` as identity function |
| `timedAspect()` | Bean method returning `TimedAspect` | Provided explicit `TimedAspect` bean for `@Timed` annotation processing |
| `ignoreTag()` | Private helper | Built anonymous `MeterFilter` calling `MeterFilter.ignoreTags("type")` |
| `distribution()` | Private helper | Built anonymous `MeterFilter` subclass overriding `configure(Meter.Id, DistributionStatisticConfig)` with percentiles and SLO histogram objectives |

This design came from adapting WebFlux-specific instrumentation that did not apply to this webmvc / Spring MVC stack.

### What Was Removed

**`timedAspect()` bean** — Auto-configured by Spring Boot when `spring-boot-starter-actuator` is on the classpath (since Spring Boot 2.2+). Explicitly defining it again was harmless but unnecessary. Users can still annotate methods with `@Timed` and the annotation processor works via autoconfigured proxy. No replacement needed; removal is purely cleanup.

**`prometheusConfiguration()` bean** — Returned `MeterRegistry::config` as the customizer function — an identity function that did nothing. Pure no-op stub. Removing it has zero functional impact.

**`ignoreTag()` filter** — `MeterFilter.ignoreTags("type")` was added to suppress noisy `"type"` tags introduced by WebFlux Micrometer instrumentation. For webmvc (Spring MVC), those noisy tags do not exist, making this filter useless. Must verify no meters actually emit a `"type"` tag before removing; if some do and they are genuinely noisy, keep it — but for this project, no relevant `"type"` tags exist.

**`distribution()` method** — Percentile calculation (0.5, 0.95, 0.99) and SLO histogram objectives previously defined as an anonymous `MeterFilter` subclass overriding `configure(Meter.Id, DistributionStatisticConfig)`. Replaced entirely by YAML under `management.metrics.distribution.*`.

### What Is Configured in application.yml

All metric configuration now lives in `/backend/src/main/resources/application.yml` under the `management.metrics:` block (lines approximately 103–116):

```yaml
  metrics:
    export:
      prometheus:
        enabled: true
    distribution:
      percentiles-histogram:
        all: true           # Enables histogram-style percentile calc for ALL timers
      percentiles: 0.5, 0.95, 0.99   # Actual fixed-percentile buckets
      sla:
        all: 100ms, 250ms, 500ms, 1s, 2s, 5s, 15s, 30s, 1m  # SLO histogram boundaries
    tags:
      version: ${info.app.version}    # Resolved from filtered application.properties
      app: ${spring.application.name} # Always "demo-blocks-backend"
      zone: ${APP_ZONE:local}         # Env-var driven, defaults to "local"
```

#### Each Key Explained

**`management.metrics.export.prometheus.enabled: true`**

Enables the Prometheus-compatible `MeterRegistry` bean and exposes metrics at `/actuator/metrics` (mapped from `/actuator/prometheus` via `management.endpoints.web.path-mapping.prometheus`). When set, Micrometer registers a `PrometheusMeterRegistry` that serves HTTP-formatted scrape data.

**`management.metrics.distribution.percentiles-histogram.all: true`**

Tells Micrometer to emit histogram buckets alongside standard counters and timers. Applied globally to all distributions. Without this, percentiles are estimated from limited statistics. With it, you get actual bucket counts enabling accurate percentile computation. The `all:` key scopes the setting to every timer/distribution meter type — you can scope per-meter-type if needed.

**`management.metrics.distribution.percentiles`**

Fixed percentile values to compute: 50th (median), 95th, and 99th percentile. These are exact (not approximated) because combined with histogram enabled above. Format is comma-separated list in YAML. Values: `0.5, 0.95, 0.99`.

**`management.metrics.distribution.sla.all`**

Service Level Objective histogram objectives — boundary values expressed as ISO 8601 durations. Each timer or sampler value is bucketed into one of these ranges:

| Bucket Boundary | Description |
|---|---|
| ≤ 100ms | Sub-100ms response threshold |
| ≤ 250ms | Quarter-second threshold |
| ≤ 500ms | Half-second threshold |
| ≤ 1s | One-second threshold |
| ≤ 2s | Two-second threshold |
| ≤ 5s | Five-second threshold |
| ≤ 15s | Fifteen-second threshold |
| ≤ 30s | Thirty-second threshold |
| ≤ 1m | One-minute threshold |

Useful for SLA dashboards showing percentage of requests meeting thresholds. Applies to ALL meters via the `all:` key.

**`management.metrics.tags`**

Map of key-value pairs applied as common tags to every meter emitted by the application. Spring resolves `${...}` expressions automatically here. Three tags:

| Tag | Source | Value Example | Notes |
|---|---|---|---|
| `version` | `${info.app.version}` | `0.0.1-SNAPSHOT` | Comes from Maven-filtered `application.properties` (`info.app.version=@project.version@`). Immutable per-JAR build. |
| `app` | `${spring.application.name}` | `demo-blocks-backend` | Always available from Spring. Constant for this service. |
| `zone` | `${APP_ZONE:local}` | `local` (dev), `container` (prod) | Environment variable driven, defaults to `"local"` for dev environments. Overridden at deploy time via env var injection in CI/CD manifests. |

### Why YAML Instead of Java Config

**Reason 1 — All three supported mechanisms compared:** Three approaches exist for adding common tags: `MeterRegistryCustomizer` (Java), `management.metrics.tags` (YAML), and programmatic `MeterFilter`. YAML is simplest and most maintainable — no recompilation needed to tweak tag values.

**Reason 2 — Distribution configuration has no Java equivalent:** Configuration of `percentiles`, `SLO`, and `histogram` has no Java config alternative outside a custom `MeterFilter` bean. YAML `management.metrics.distribution.*` is the canonical way.

**Reason 3 — Per-environment tuning:** YAML allows different threshold values per Spring profile (dev, container, prod) using Spring's YAML multi-document separator `---`. Java constants require recompilation for any change.

**Reason 4 — Single source of truth:** One place (`application.yml`) for all metric behavior versus scattered Java config classes plus YAML property files. Reduces cognitive load and maintenance surface.

### Verification

After applying, verify by running the app and curling endpoints:

```bash
curl http://localhost:8080/actuator/prometheus | grep -E "http_server_requests_seconds_bucket|application_build_count"
```

Expected output:

- Buckets with `le` labels matching the SLO values (100, 250, 500, 1000, ...).
- Tags `version="..."`, `app="demo-blocks-backend"`, `zone="local"` on every metric line.
- Histogram summary lines (e.g., `http_server_requests_seconds_sum{...}`).

### Common Pitfalls

**Cardinality explosion from `version` tag.** Adding `version` creates a new dimension in your metrics store. If deploying frequently (hotfixes, multiple builds), this increases cardinality. Acceptable for release-cycle deployments; consider stripping for CI-test deploys.

**`ignoreTags("type")` may accidentally remove useful diagnostic tags.** Only apply if profiling confirms the `"type"` tag exists AND is genuinely noisy. For webmvc/Spring Boot stacks, the WebFlux-originated `"type"` noise does not appear.

---

## Citations

[1] [Micrometer Metrics Documentation](https://docs.micrometer.io/micrometer/)

[2] [Spring Boot Actuator Reference](https://docs.spring.io/spring-boot/reference/features/actuator.html)

[3] [Micrometer Distribution Statistics](https://docs.micrometer.io/mic_reference/reference/distributions-and-percentiles.html)
