---
type: Index
title: Decisions
description: Architecture Decision Records documenting significant design choices, their rationale, and consequences
last_updated: '2026-10-21'
---

# Decisions

Architecture Decision Records documenting significant design choices, their rationale, and consequences. Understanding these decisions helps maintain architectural consistency and avoid repeating past mistakes.

| Entry | Description |
|---|---|
| [ADR-001: OKLCH Color Space](ADR-001-OKLCH-Color-Space) | Chose OKLCH over HSL/RGB for perceptual uniformity, stable hue, and wide gamut support |
| [ADR-002: Versioning Strategy for CI/CD Image Tags](ADR-002-VersioningStrategy) | Appended PR numbers to version strings so every CI/CD image tag stays unique across concurrent PRs |
| [ADR-003: Carbon Token Overrides](ADR-003-Carbon-Token-Overrides) | Runtime CSS custom property overrides instead of Sass theme customization for per-tenant branding |
| [ADR-004: HTTP Layer Contract for Ports](ADR-004-HTTP-Layer-Contract-for-Ports) | Canonical HTTP status-to-error model, `compose()` guard semantics, and the provenance rules for porting the HTTP layer into another codebase |
