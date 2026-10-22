---
type: Index
title: Backend Knowledge Base
description: Index of the backend build and troubleshooting fix guides that live in this wiki
last_updated: '2026-10-21'
---

# Backend Knowledge Base

Human-facing index for backend troubleshooting and implementation notes.

## Documents

| Document | Description |
| --- | --- |
| [CycloneDX Maven Plugin Spurious Draft-4 Validator Warnings](cyclonedx-maven-plugin-schema-version-fix) | `mvn clean compile` prints `Unknown keyword meta:enum` and `Unknown keyword deprecated` — the plugin emits CycloneDX 1.6 (JSON Schema Draft 2020-12) while the bundled validator only understands Draft 4. |
| [Lombok sun.misc.Unsafe Deprecation Warning on Java 21+](lombok-sun.misc-unsafe-deprecation-warning) | `mvn clean compile` prints four `sun.misc.Unsafe has been called` warnings during annotation processing — Lombok below 1.18.30 still calls `Unsafe.objectFieldOffset`, deprecated for removal by JEP 446. |

Four further backend documents are **not** part of this wiki — they live in the upstream `nr-waste-plus` repository, so they are listed here by name only:

- Correlation-ID Audit Trigger — Deferred Binding and Test Hygiene
- Database Trigger Audit Process
- District Average Parity Fixtures
- Spring Boot Tracing in Integration Tests
