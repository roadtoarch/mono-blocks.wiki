---
type: Index
title: Table Documentation Index
description: Index of the mono-blocks table documentation baseline — architecture overview, shipped-feature reference, ListPage integration guide, and known issues with status lines
last_updated: '2026-10-12'
---

# Table Documentation

The TableResource baseline for mono-blocks: the typed config-opt-in table
in `frontend/` — Carbon chrome over TanStack Table v9 — what each shipped
feature does, how ListPage wires it, and the open issues tracked with
status lines. Start with [Table Overview](Table-Overview).

## Architecture

| Entry | Description |
|---|---|
| [Table Overview](Table-Overview) | Typed config-opt-in table: report-only doctrine, TanStack v9 behind the `toColumnDef` boundary, the controlled sort-state mirror, view-state machine, persistence |

## Feature Reference

| Entry | Description |
|---|---|
| [Table Features](Table-Features) | Shipped features with status lines: controlled sorting (`sorting.sort`, null = cleared), 1-based pagination, the `isRefetching` affordance, the Edit-columns menu, EmptySection states, expansion, row actions, inline editing |

## Integration

| Entry | Description |
|---|---|
| [ListPage Integration](Table-ListPage-Integration) | The schema-to-columns builder, per-entity sortable fields, controlled sorting, 1-based edge / 0-based API pagination, `mb.table.list.<type>.*` persistence, and the unmounted toolbar with its search chain |

## Known Issues

| Entry | Description |
|---|---|
| [Table Known Issues](Table-Known-Issues) | Four documented issues with status lines: the undefined `--cds-layer-selected-hover` token (OPEN), stale SearchBar defaults plus the URL-search decision (OPEN), sort determinism on `/api/entities` (OPEN), dead `.mb-table*` CSS removal (PENDING) |
