---
type: Index
title: Routing Documentation Index
description: Index of the mono-blocks routing documentation baseline — overview, conventions guide, current inventories, reference inventory, migration guide, and planned features
last_updated: '2026-10-12'
---

# Routing Documentation

The routing baseline for mono-blocks: one convention set across the codebase,
what exists today, what the nr-waste-plus reference app provides, how to
migrate it into `frontend_old`, and one stub per planned feature. Start with
[Routing Overview](Routing-Overview).

## Overview and Guides

| Entry | Description |
|---|---|
| [Routing Overview](Routing-Overview) | One routing system, two consumers, single-target doctrine |
| [File-Based Routing](File-Based-Routing) | Conventions: file naming, codegen, typed navigation, per-route APIs |

## Current Feature Inventory

| Entry | Description |
|---|---|
| [Routing Inventory — frontend_old](Routing-Inventory-Frontend-Old) | Implementation target: guard layout, redirect storage, auth-aware 404, tenant flags |
| [Routing Inventory — frontend](Routing-Inventory-Frontend) | Secondary consumer: route tree, router setup, static nav — current state only |

## Reference and Migration

| Entry | Description |
|---|---|
| [Routing Reference Inventory](Routing-Reference-Inventory) | nr-waste-plus feature catalog and non-compliance list |
| [Routing Migration Guide](Routing-Migration-Guide) | Code-based → file-based conversion targeting `frontend_old` |

## Planned Features

| Entry | Description |
|---|---|
| [Planned Features Index](Routing-Planned-Index) | RBAC, redirect hardening, route loaders, error components, head/doc-title sync, feature flags, validateSearch, catch-all 404, side-nav registry, scroll restoration, breadcrumbs, intent preloading, view transitions, route telemetry, and offline/PWA route gating — all fifteen planned features implemented; the post-plan NR route devtools dock (#16) shipped on top of the completed series; none remaining planned. The series landed entirely in `frontend_old` |
