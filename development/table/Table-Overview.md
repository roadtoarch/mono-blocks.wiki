---
type: Architecture
title: Table Overview
description: TableResource architecture in the mono-blocks frontend — typed config-opt-in table with Carbon chrome over TanStack Table v9, the report-only doctrine, and the controlled sort-state mirror
last_updated: '2026-10-12'
---

# Table Overview

**Status: Implemented** in `frontend/` — every part named on this page is
shipped code, verified against the working tree on 2026-10-12 (`main`, HEAD
`3c0aa54`). The TableResource, ListPage, and EmptySection suites pass
**150/150** (11 files). Feature detail lives on
[Table Features](Table-Features); the primary consumer's wiring on
[ListPage Integration](Table-ListPage-Integration); open problems on
[Table Known Issues](Table-Known-Issues).

`TableResource` is the codebase's **typed, config-opt-in table**: Carbon
chrome (container, toolbar, zebra table) over a
[TanStack Table](https://tanstack.com/table) v9 core (`@tanstack/react-table`
`^9.2.4`, installed 9.2.4). A bare `{columns, rows, getRowId, status}`
renders a plain table; each config block unlocks exactly one feature. The
public name is long-standing — the barrel exports `TableResourceView as
TableResource` (the chunk-10 flip, `e70d838`) — and the component replaced
the legacy schema-driven [EntityTable](EntityTable), which no longer exists
in source (its wiki page is a stale snapshot). All paths below are under
`frontend/src/` unless stated otherwise.

## Report-Only Doctrine

**The table never reorders, slices, or mutates `rows`.** Sorting, paging,
and filtering stay with the consumer; the component reports intent through
callbacks and nothing else. The wiring proves it
(`components/TableResource/TableResourceView.tsx`):

- `manualSorting: true` — the source comment reads "Sorting is reported,
  never applied: the consumer owns the ordered rows."
- Single-column deterministic cycle: `enableMultiSort: false`,
  `enableSortingRemoval: true`, `sortDescFirst: false` → asc → desc →
  cleared.
- Every row model is manual (`features.ts`): one `tableFeatures({
  rowSortingFeature, rowPaginationFeature, rowExpandingFeature,
  columnVisibilityFeature, columnOrderingFeature })` set declared once so
  the adapter, the table instance, and consumers agree on a single
  `TFeatures` type.
- `rows` arrives "already filtered/sorted/paged by the consumer"
  (`types/config.ts`).

## Layers

```text
ListPage / DashboardPage            consumers (full config / bare config)
└─ index.ts (barrel)                exports TableResourceView as TableResource
   └─ TableResourceView.tsx         Carbon chrome + state machine + feature wiring
      ├─ features.ts                one TanStack v9 feature set (manual row models)
      ├─ toColumnDef.ts             TableResourceColumn → TanStack ColumnDef
      ├─ viewState.ts               deriveViewState(status, rowCount)
      ├─ renderCell.ts              cell-content precedence
      ├─ registry.ts                column-type registry (builtins + augmented)
      ├─ columnPreferences.ts       mb.table.<persistKey>.* localStorage
      └─ state + feature components Initial/Loading/Empty/Error bodies, column
                                    menu, expansion, actions, editing renderers
```

TanStack v9 stays **internal**. The only adapter is `toColumnDef.ts`, which
gives TanStack identity, an accessor, and the sorting flag
(`enableSorting: column.sortKey !== undefined`); everything user-facing —
header content, `render`, `className`, `align`, editing — stays on the typed
column objects and is rendered by the Carbon parts. Swapping or upgrading
the core touches the adapter and `features.ts`, not consumers.

## Config-Opt-In Surface

`types/config.ts` states the rule: "Everything is opt-in: a bare `{columns,
rows, getRowId, status}` renders a plain table, and each config unlocks one
feature."

| Prop | Unlocks |
|---|---|
| `sorting` | Sortable headers; report-only, with an optional controlled echo |
| `pagination` | Carbon pager below the table (1-based at the edge) |
| `expansion` | Leading spacer column + expandable row pairs |
| `editing` | In-cell editors on columns marked `editable: true` |
| `actions` | Trailing Actions column, one OverflowMenu per row |
| `columnMenu` | Edit-columns trigger presentation (enablement stays derived) |
| `persistKey` | Visibility/order persistence under `mb.table.<key>.*` |
| `columnVisibility` / `columnOrder` | Controlled visibility/order slices |
| `initialState` | Initial visibility/order for the uncontrolled slices |
| `toolbar` | Extra toolbar content above the table, rendered in every state |
| `emptyState`, `error` + `onRetry`, `isRefetching`, `hasActiveFilters`, `skeletonRowCount` | State-body inputs |

The Edit-columns menu enablement is **derived, not configured**: it renders
when any of `persistKey`, `columnVisibility`, `columnOrder`, or the
`initialState` slices is set — and only when there is more than one column
(`columnMenuEnabled && columns.length > 1` in the view).

## The Sort-State Mirror — Controlled-Echo Foundation

The controlled-sorting seam (Batch A1, commit `efeae77`) is the
architectural piece the rest of the sorting behavior rests on. `sorting.sort`
is an optional **echo** of the consumer's current sort; when present —
including explicit `null` for "cleared" — the header arrows follow it
instead of the table's internal toggles:

```ts
// TableResourceView.tsx — state injection
state: {
  columnVisibility: visibility,
  columnOrder: columnOrderList,
  ...(sorting?.sort !== undefined
    ? { sorting: toControlledSorting(columns, sorting.sort) }
    : {}),
},
```

`toControlledSorting` is a pure inverse map: `null` → `[]`; otherwise the
column whose `sortKey ?? String(key)` equals the echoed key becomes
`[{ id, desc: direction === 'DESC' }]`; a key no column claims lights no
header. In controlled mode the click handler cycles **from the echoed
value** (asc → desc → cleared → asc), reports through `sorting.onChange`,
and writes no TanStack state — the arrow moves only once the parent writes
the echo back. Omit `sort` and the internal-toggle behavior is unchanged
(`tanColumn.toggleSorting()` plus the report).

Why it matters: any external control — the toolbar sort select, a URL
search param, a schema default — can drive the header arrows through one
prop. ListPage uses it today to track `schema.defaultSort`; the URL-driven
search proposal ([Table Known Issues](Table-Known-Issues), issue b) would
plug into the same seam.

## Typed Column Layer

`TableResourceColumn<TRow>` (`types/column.ts`): `key: keyof TRow` and
`header` are required; `render?`, `type?`, `options?`, `sortKey?`,
`className?`, `align?`, `editable?`, and `accessor?` are optional.
`ColumnTypeMap` is **augmentable by declaration merge** — every non-builtin
key must then be registered at runtime via `defineColumnTypes`, which
rejects builtin keys. Builtins: `text {trim?}`, `number {locale?,
decimalPlaces?}`, `date` (`format` required so display is never
locale-implicit), and `boolean {trueLabel?, falseLabel?}`. Registered
renderers receive a raw, non-null value; the cell layer applies the null
policy and precedence before calling them.

Cell-content precedence (`renderCell.ts`): `render(row, index)` wins even
for nullish values; otherwise a nullish value short-circuits to `—`, then
the registered type renderer runs, then plain text. Registry lookup is
partial — a missing registration falls back to text.

## View-State Machine

`deriveViewState(status, rowCount)` (`viewState.ts`) maps the parent's fetch
lifecycle plus row count onto a discriminated union —
`initial | loading | empty | error | data`. Only `success` consults the row
count; every other status is status-driven; an `assertNever` exhaustiveness
helper fails the build when a new status arrives without a branch.
**Toolbar, header row, and pagination render in every state.** Each state
body is a single full-width row: `colSpan` = visible leaf columns + 1
expansion spacer + 1 actions column, as configured.

## Column Preferences Persistence

`columnPreferences.ts` reads and writes the
`mb.table.<persistKey>.visibility` and `mb.table.<persistKey>.order`
localStorage keys, guarded against unavailable storage and malformed JSON;
`saveColumnPreferences` is the only localStorage writer. Hydration is
synchronous (a `useState` initializer calls `loadColumnPreferences`) so the
first paint already reflects stored preferences and the persistence effect
can never clobber them. Effective-slice precedence: **controlled prop >
persisted > initialState > default** — visibility defaults to shown
(absent keys are visible; explicit `false` hides), and order keys not listed
keep their relative order, last.

## Two Consumers

| Consumer | Config in use | Notes |
|---|---|---|
| `pages/ListPage` | `sorting` (controlled echo), `pagination`, `persistKey` `list.<type>`, `emptyState` overrides, `isRefetching`, `error` + `onRetry` | Full integration — see [ListPage Integration](Table-ListPage-Integration) |
| `pages/DashboardPage` | None — `{columns, rows, getRowId, status: 'success'}` | The "Recent work orders" bare table (`recentColumns` from `pages/DashboardPage/constants.tsx`) |

## Commit Lineage

All SHAs verified in the mono repo on 2026-10-12. Batch/chunk labels match
the source comments they annotate.

| Commit | Subject |
|---|---|
| `c0dc6b2` | feat(frontend): add TableResource and use it on the dashboard |
| `96dd560` | feat(table): add typed column layer, registry and column defs |
| `13b3a75` | feat(table): add view state derivation and state components |
| `a262498` | feat(table): add cell rendering precedence helper |
| `119cb07` | feat(table): add column visibility menu and persistence |
| `3b28d36` | feat(table): add expandable row renderer |
| `49f0e09` | feat(table): add row actions overflow renderer |
| `58364ee` | feat(table): add inline cell editing |
| `025c2df` | feat(table): assemble typed table view with feature wiring |
| `e70d838` | refactor(table): flip public barrel and migrate dashboard |
| `a32b5eb` | docs(table): add tableresource cheat-sheet readme |
| `efeae77` | feat(table): add controlled sort echo to table headers (Batch A1) |
| `9f38d12` | feat(list): migrate list page onto tableresource |
| `5a6ddd4` | style(table): remove custom sort color and dead list sass |
| `f6f279f` | feat(table): soften list refetch and refine column menu (Batch A3) |
| `9235c9f` | feat(table): label the edit-columns trigger (Batch A4) |
| `f852d5b` | style(table): widen the column-menu panel and drop its tooltip (Batch A5) |
| `3c0aa54` | feat(table): render error and empty states as empty sections (Batch A6) |

## Source Files

| File | Key symbols |
|---|---|
| `components/TableResource/index.ts` | Public barrel — `TableResourceView as TableResource`, `ColumnTypeRegistryProvider`, `builtinColumnTypes`, `defineColumnTypes`, `useColumnTypeRegistry`, `export type * from './types'` |
| `components/TableResource/TableResourceView.tsx` | `TableResourceView`, `toHeaderSortState`, `toSortChange`, `toControlledSorting`, `toPageSizes`, the `useTable` wiring, controlled click cycle |
| `components/TableResource/features.ts` | `tableResourceFeatures` — the single v9 feature set |
| `components/TableResource/toColumnDef.ts` | `toColumnDef` — the adapter boundary |
| `components/TableResource/viewState.ts` | `TableResourceViewState`, `deriveViewState`, `assertNever` |
| `components/TableResource/types/config.ts` | `TableResourceProps`, `TableResourceStatus`, all config interfaces |
| `components/TableResource/types/column.ts` | `TableResourceColumn`, `ColumnTypeMap`, builtin option types |
| `components/TableResource/columnPreferences.ts` | `loadColumnPreferences`, `saveColumnPreferences`, `isColumnVisible`, `orderColumns`, `mb.table.*` key builders |
| `components/TableResource/README.md` | In-repo cheat sheet (`a32b5eb`) — quick start, prop tables, legacy mapping, test hooks |

### Pending `// Wiki:` pointers

No source file in `frontend/` carries a `// Wiki:` header yet (the 59
existing pointer lines across 53 files all live in `frontend_old/`). A
future code session should add these lines verbatim at the top of each
file, per the routing doctrine:

```text
components/TableResource/index.ts
// Wiki: development/table/Table-Overview.md — public barrel; the TableResourceView-as-TableResource flip and the exported type layer.

components/TableResource/TableResourceView.tsx
// Wiki: development/table/Table-Overview.md — typed config-opt-in assembly, report-only doctrine, and the controlled sort-state mirror.

components/TableResource/features.ts
// Wiki: development/table/Table-Overview.md — the single TanStack Table v9 feature set; all row models manual.

components/TableResource/toColumnDef.ts
// Wiki: development/table/Table-Overview.md — the adapter boundary keeping TanStack v9 internal.

components/TableResource/viewState.ts
// Wiki: development/table/Table-Overview.md — deriveViewState: status + row count to body view, with assertNever exhaustiveness.

components/TableResource/types/config.ts
// Wiki: development/table/Table-Overview.md — the opt-in props surface; one config unlocks one feature.

components/TableResource/types/column.ts
// Wiki: development/table/Table-Overview.md — the augmentable ColumnTypeMap contract and column shape.
```

## Related Pages

- [Table Features](Table-Features) — every shipped feature with its status
  line, mechanism, and commits
- [ListPage Integration](Table-ListPage-Integration) — the primary
  consumer's full wiring, including the unmounted toolbar
- [Table Known Issues](Table-Known-Issues) — the four documented issues
- [EntityTable](EntityTable) — the legacy component this table replaced
  (stale snapshot; the component is gone from source)
- [Routing Overview](Routing-Overview) — the sibling documentation baseline
  whose conventions this folder mirrors

## References

- [TanStack Table](https://tanstack.com/table) — the v9 core behind the
  adapter (`@tanstack/react-table` ^9.2.4, installed 9.2.4 per
  `frontend/package.json` line 26 and `node_modules`)
- In-repo cheat sheet: `frontend/src/components/TableResource/README.md`
  (commit `a32b5eb`)
