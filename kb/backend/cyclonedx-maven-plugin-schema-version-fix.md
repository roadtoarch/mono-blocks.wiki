---
title: "CycloneDX Maven Plugin Spurious Draft-4 Validator Warnings"
type: fix-guide
domain: build
framework: maven
component: cyclonedx-maven-plugin
library: "org.cyclonedx:cyclonedx-core-java"
tags: [cyclonedx, maven, json-schema, draft-2020-12, validator, sbom]
created: 2026-10-03
updated: 2026-10-03
---

# CycloneDX Maven Plugin Spurious Draft-4 Validator Warnings

## Symptom

During `mvn clean compile` the cyclonedx-maven-plugin emits:

```
[WARNING] Unknown keyword meta:enum - you should define your own Meta Schema. If the keyword is irrelevant for validation, just use a NonValidationKeyword or if it should generate annotations AnnotationKeyword
[WARNING] Unknown keyword deprecated - you should define your own Meta Schema...
```

These warnings appear for every project depending on Spring Boot's managed cyclonedx-maven-plugin v2.x (which bundles cyclonedx-core-java with a Draft-4-only JSON Schema validator).

## Root Cause

The plugin defaults to generating CycloneDX BOMs conforming to spec version **1.6**. CycloneDX 1.6 uses **JSON Schema Draft 2020-12** constructs (`meta:enum`, `deprecated`, `prefixItems`). The built-in `JsonSchemaValidator` in cyclonedx-core-java supports only **Draft 4**, so when it encounters the newer keywords during validation it logs spurious "Unknown keyword" warnings. The build still succeeds — the BOM is written correctly; the warnings are purely cosmetic noise from validator mismatch.

Note: Setting `<strict>false</strict>` is NOT a valid config option for this plugin and itself triggers its own warning.

## Fix

Add an explicit `schemaVersion` in the plugin configuration block in `pom.xml`:

```xml
<plugin>
    <groupId>org.cyclonedx</groupId>
    <artifactId>cyclonedx-maven-plugin</artifactId>
    <configuration>
        <!-- CycloneDX 1.4 uses Draft-7 JSON Schema — fully understood by the default
             Draft-4-compatible validator, eliminating spurious "Unknown keyword" warnings. -->
        <schemaVersion>1.4</schemaVersion>
    </configuration>
</plugin>
```

After this change, `mvn clean compile` shows zero cycloneDX-related warnings.

## Trade-off

BOM output changes from CycloneDX spec **1.6** → **1.4**. This drops minor features (multi-classification components, etc.) but remains widely compatible with SBOM consumer tools. For most projects this trade-off is acceptable. If strict 1.6 conformance is required, monitor upstream cyclonedx-core-java for JsonNodeValidator adoption or consider patching cyclonedx-core-java directly.

## Context

Applied to backend project `mono-blocks` (SPAT module) on 2026-10-03 after migration from hand-written EntityMapper → MapStruct-generated mappers (unrelated refactor). Verified: `mvn clean compile` produces `BUILD SUCCESS` with no `[WARNING]` lines referencing `cyclonedx`.

Plugin version: **2.9.3** (managed by Spring Boot dependency management via `${cyclonedx-maven-plugin.version}` property).
Cannot override the validator class through Maven config alone — the validator selection happens internally in cyclonedx-core-java.
