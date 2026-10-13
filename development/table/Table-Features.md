---
type: Reference
title: Table Features
description: Shipped TableResource features with status lines — controlled sorting, 1-based pagination, the isRefetching affordance, the Edit-columns menu, EmptySection states, expansion, row actions, and inline cell editing
last_updated: '2026-10-12'
---

# Table Features

**Status: Implemented** — every feature on this page is shipped in
`frontend/` and pinned by colocated unit tests; the TableResource, ListPage,
and EmptySection suites pass **150/150** (11 files, verified 2026-10-12).
Per the routing precedent, the status line is the truth: a feature flips
here only when code and tests land. Architecture context lives on
[Table Overview](Table-Overview); all paths below are under
`frontend/src/components/TableResource/` unless stated otherwise.

## Sorting

**Status: Implemented** — internal toggles since `025c2df`; the controlled
echo since `efeae77` (Batch A1).

Single-column, report-only, deterministic **asc → desc → cleared** cycle
(`enableMultiSort: false`, `enableSortingRemoval: true`, `sortDescFirst:
false`). Each click reports through `sorting.onChange` with
`{ key, direction: 'ASC' | 'DESC' }` — where `key` is the column's `sortKey`
falling back to `String(key)` — or `null` when the cycle cleared. Sorting is
never applied to `rows` (`manualSorting: true`); the consumer owns ordering.

**Controlled mode** (`sorting.sort`): when the echo prop is present —
including explicit `null` for "cleared" — header arrows follow the echoed
value instead of internal state, clicks cycle from the echo and report
without writing TanStack state, and a key no column claims lights no
header. This is the controlled-echo foundation described on
[Table Overview](Table-Overview); ListPage drives it from
`schema.defaultSort`, and the URL-driven search decision
([Table Known Issues](Table-Known-Issues), issue b) names the toolbar select
and URL params as future drivers. Omitting `sort` keeps the internal-toggle
behavior unchanged.

Server round-trip (ListPage path): `normalizeSort` in
`frontend/src/api/resources/crud-resource.ts` converts the schema sort to
Spring's `field,dir` form and **drops keys outside `SORTABLE_COLUMNS`**
(`frontend/src/api/types.ts` lines 89–95: `name`, `status`, `description`,
`createdAt`, `updatedAt` — the JPA properties the backend can sort by;
attributes live in JSONB, not as JPA properties). Schema fields opt in with
`sortable: true` ("Server-backed sortable column — the backend can only sort
JPA columns", `frontend/src/schema/types.ts` lines 32–33). Determinism
across page boundaries is an open backend issue — see
[Table Known Issues](Table-Known-Issues), issue c.

## Pagination

**Status: Implemented** — `025c2df` (view assembly), consumed by ListPage
since `9f38d12`.

Carbon `Pagination` renders below the table when the `pagination` config is
set — in every view state, per the report-only doctrine. The edge is
**1-based** (`page?: number` — "Current 1-based page", `types/config.ts`);
`onChange(page, pageSize)` reports 1-based values, and the consumer converts
to the API's **0-based** pages (ListPage: `page: page + 1` down,
`setPage(nextPage - 1)` up). Details:

- `pageSize` defaults to 10; `toPageSizes` builds the selector as
  `[...new Set([10, 20, 30, pageSize ?? 10])].sort(asc)` so a controlled
  `pageSize` always has a matching option.
- `totalItems` enables page-count reporting; when it is `undefined` the
  pager switches to `pagesUnknown`.
- Test hooks: `data-testid="pagination"` plus the `.tb-resource-pg` class.

## Refetch affordance (`isRefetching`)

**Status: Implemented** — `f6f279f` ("soften list refetch", Batch A3).

Keep-previous-data refetches never swap to a skeleton. ListPage's
`useEntityList` sets `placeholderData: keepPreviousData`, so rows stay
visible while a new query key fetches; `isRefetching` gives that window a
subtle affordance instead:

- `aria-busy` on the Carbon `Table` — `isBusy = status === 'loading' ||
  isRefetching === true`.
- A visually hidden `role="status"` span announcing `Loading…` or
  `Loading page N…` while busy, empty otherwise.
- A **2px sweep** on the container's top edge:
  `.mb-table-resource__fetching-rule` (aria-hidden, `block-size: 2px`,
  `overflow: hidden`) whose `::after` — 40% width,
  `var(--cds-border-interactive)` — runs the `mb-table-fetching-sweep`
  keyframe (`translateX(-100%)` → `translateX(350%)`) at 1.1s with
  `var(--cds-easing-standard-productive)`, infinite. Rendered only when
  `isRefetching === true && status !== 'loading'`.
- **Reduced motion respected**: under `prefers-reduced-motion: reduce` the
  sweep becomes a static full-width bar (`animation: none !important;
  inline-size: 100%`). The `!important` is load-bearing — `tokens.scss`
  collapses durations to 0.01ms globally, and the override keeps a visible
  static bar rather than a frozen sliver (styles in
  `frontend/src/styles/components.scss`, "TableResource fetch affordance
  (batch A3)" block).

## Column menu ("Edit columns")

**Status: Implemented** — visibility + persistence since `119cb07`; reorder
gutter and refetch polish `f6f279f` (A3); labelled trigger `9235c9f` (A4);
panel widening + tooltip suppression `f852d5b` (A5).

The config-gated toolbar menu (legacy parity with nr-waste-plus's
`ColumnCustomizationMenu`; the legacy `table-action-menu*` class hooks are
kept so copied artifacts pick up nr-waste-plus styles). One checkbox per
column toggles visibility; move up/down buttons reorder — the user's chosen
stand-in for drag and drop, no new dependency. Enablement is derived (see
[Table Overview](Table-Overview)), and presentation is configurable via
`columnMenu`:

- **Trigger display** — `config.display` defaults to **`'icon+text'`**: a
  text + `Column`-icon flex node through `renderIcon` (nr-waste-plus
  parity). `'icon-only'` keeps the bare Carbon icon; `'text-only'` drops
  the icon. `config.label` defaults to `'Edit columns'` and serves as
  trigger text and `iconDescription` (the accessible name in every mode).
- **Panel sizing** (A5) — Carbon shrink-fits the abs-positioned panel to
  the trigger and pins rows with `align-items: flex-start`, so labels
  spilled past the panel background. The override
  (`.cds--overflow-menu-options.table-search-action-menu-option` in
  `frontend/src/styles/components.scss`) sets a content-driven box:
  `inline-size: max-content` with a **16rem floor** (`min-inline-size`) and
  a **cap of `min(22rem, 100vw - 2rem)`** (`max-inline-size`); rows stretch
  on a 40px rhythm; helper text "Select the columns you want to see" with a
  divider; internal scrolling past ~9 rows (`max-block-size: 25rem`). At
  the cap the label — never the control gutter — shrinks and ellipsises
  (the row's `title` attribute exposes the full text).
- **Tooltip suppression** (A5) — the trigger tooltip duplicated the
  now-visible label. `wrapperClasses="mb-table-resource__menu-trigger-tooltip"`
  lands on the Tooltip container, and the compound rule
  `.cds--icon-tooltip.mb-table-resource__menu-trigger-tooltip .cds--popover
  { display: none; }` ties Carbon's open-state display rule at (0,3,0) and
  wins on source order — bubble and caret hidden in one stroke, verified
  live on hover + focus.
- **Reorder ergonomics** (A3) — the move group leads each row (a stable
  control gutter before the label). Rows re-key on reorder and the browser
  drops focus to `<body>`, so a `queueMicrotask` restores focus to the
  same-direction button when it still accepts input, else its sibling.

## Column visibility/order persistence

**Status: Implemented** — `119cb07`.

`persistKey` opts a table into localStorage persistence under
`mb.table.<persistKey>.visibility` and `mb.table.<persistKey>.order`
(`columnPreferences.ts` — guarded reads, `saveColumnPreferences` the only
writer, synchronous hydration). Precedence: **controlled prop > persisted >
`initialState` > default**. ListPage uses `persistKey={`list.${type}`}` →
keys like `mb.table.list.customer.visibility`. Show = drop the explicit
`false` entry (absent means visible); saved order keys not present in the
current columns keep relative order, last.

## View states (initial / loading / empty / error / data)

**Status: Implemented** — derivation and state components `13b3a75`; the
EmptySection restyle `3c0aa54` (Batch A6).

`deriveViewState(status, rowCount)` picks the body; toolbar, header row,
and pagination render in every state. Each body is one full-width row.

- **Initial** (`TableResourceInitialState`) — the parent has not fetched
  yet, "so the table says so instead of pretending it is empty."
- **Loading** (`TableResourceLoadingState`) — one Carbon `SkeletonText`
  whose line count is `skeletonRowCount ?? pageSize ?? 10`, so the shimmer
  roughly matches the page about to appear.
- **Error** (`TableResourceErrorState`) — an `EmptySection` leading with
  the **Summit** pictogram, title "Something went wrong!", the parent's
  `error` node (fallback "The data could not be loaded.") as the
  description, and a **Retry** button (`.mb-empty-section__action`) when
  `onRetry` is set.
- **Empty** (`TableResourceEmptyState`) — an `EmptySection` whose lead and
  copy switch on `hasActiveFilters`: filtered → **UserSearch** pictogram,
  "No results" / "No results match the current filters."; plain →
  **Summit**, "Nothing to show yet" / "No data available." An explicit
  `emptyState` node **overrides the whole section** and renders verbatim —
  including `null` for a blank body (ListPage uses the override for its
  CTA-bearing empty states).

`EmptySection` (`frontend/src/components/EmptySection/index.tsx`) is the A6
replica of nr-waste-plus's core component: centered pictogram-or-icon lead
at **3rem × 3rem (48px)** (`.mb-empty-section__icon`, colored
`var(--cds-border-interactive)`), heading-02 title, body-compact-02
description, and a children slot under the copy for actions. Pictograms come
from `@carbon/pictograms-react` (`^11.111.0`, `frontend/package.json` line
21); a pictogram wins over an icon when both are given. Adapted to this
repo: cds tokens, hand-assembled class string (the reference's template
literal leaked a literal "undefined" className), and the `whiteLayer` option
paints `--cds-layer-02`.

## Row expansion

**Status: Implemented** — `3b28d36` (chunk 7).

Config-gated: `expansion={{ ariaLabel, render }}` adds a leading spacer
column (`TableExpandHeader` + per-row control) and renders each data row as
an `ExpandableRowRenderer` pair — Carbon `TableExpandRow` (summary cells +
expand/collapse control) plus the conditional `TableExpandedRow` panel.
Mirrors nr-waste-plus's `TableResourceExpandRow`, except the panel renders
only while expanded and takes **synchronous content** (the approved
`expansion.render(row, index)` callback) instead of an async skeleton
placeholder. `ariaLabel` is required — the accessible name of the
expand/collapse control. Rows carry no `subRows`; `getRowCanExpand` unlocks
toggles only while the config is set.

## Row actions

**Status: Implemented** — `49f0e09` (chunk 8).

Config-gated: `actions={{ items, header? }}` adds a trailing Actions column
(header default `'Actions'`) with one `RowActionsRenderer` cell per row — a
Carbon `OverflowMenu` holding that row's `TableResourceAction` entries
(`id`, `label`, optional `icon`, `disabled`, `onClick(row)`). Legacy parity
with nr-waste-plus's `TableResourceActions`, except every action lands in
the menu — the approved config has no `maxInlineRowActions`, so there is no
inline-button split. Test hook: menu items are `role="menuitem"` inside
`role="menu"` (jsdom queries need `{ hidden: true }`). ListPage deliberately
does **not** use this config — it renders inline Edit/Delete buttons in a
synthetic column per product decision (see
[ListPage Integration](Table-ListPage-Integration)).

## Inline cell editing

**Status: Implemented** — `58364ee` (chunk 9).

Config-gated: `editing={{ onSave }}` activates in-cell editors on columns
marked `editable: true`. The editor (`EditableCellRenderer`) is MRT-style
with no pencil icon: Enter or blur saves the input's text, Escape cancels,
and `pending` disables the input while a save is in flight. The contract:

- `onSave(rowId, patch)` receives the row id plus a **one-key
  `Partial<TRow>` patch** (`cellEditing.ts` — `seedCellText` seeds from the
  raw value, `coerceCellText` coerces editor text against the cell's
  current runtime shape: numbers parse, booleans accept `'true'`
  trimmed/case-insensitive, everything else passes through as raw text;
  `buildCellPatch` constructs the patch).
- **Rejecting** the returned promise keeps the editor open with Carbon's
  invalid styling; **resolving** returns the cell to read-only **without
  local echo** — the parent's data refresh is the only source of the new
  value.
- `hooks/useCellEditing.ts` keeps exactly one open cell, a synchronous lock
  around in-flight saves, and the pending-row id the view uses to keep that
  row's cells inert.

## Source Files

| File | Key symbols |
|---|---|
| `TableResourceView.tsx` | `useTable` wiring, controlled click cycle, `toPageSizes`, `isBusy`, the fetching rule, `Pagination` block |
| `TableResourceColumnMenu.tsx` | `TableResourceColumnMenu` — trigger display variants, reorder gutter, focus restore, `wrapperClasses` hook |
| `columnPreferences.ts` | `loadColumnPreferences`, `saveColumnPreferences`, `isColumnVisible`, `orderColumns` |
| `TableResourceInitialState.tsx` | Pre-fetch body row |
| `TableResourceLoadingState.tsx` | Skeleton body — `skeletonRowCount ?? pageSize ?? 10` lines |
| `TableResourceEmptyState.tsx` | `hasActiveFilters` lead switch, `emptyState` override |
| `TableResourceErrorState.tsx` | Summit error body, Retry action |
| `../EmptySection/index.tsx` | `EmptySection` — pictogram lead, title, description, children slot |
| `ExpandableRowRenderer.tsx` | `TableExpandRow` + `TableExpandedRow` pair |
| `RowActionsRenderer.tsx` | Per-row `OverflowMenu` cell |
| `EditableCellRenderer.tsx` | In-cell editor — Enter/blur save, Escape cancel |
| `cellEditing.ts` | `seedCellText`, `coerceCellText`, `buildCellPatch` |
| `hooks/useCellEditing.ts` | `CellEditTarget`, one-open-cell state, save lock |
| `renderCell.ts` / `registry.ts` | Cell precedence; builtin renderers and `defineColumnTypes` |
| `frontend/src/styles/components.scss` | Fetching-rule sweep + reduced-motion block, column-menu panel, `.mb-empty-section*` |
| `frontend/src/api/types.ts` | `SORTABLE_COLUMNS`, `DEFAULT_PAGE_SIZE` (10), `MAX_PAGE_SIZE` (100) |

### Pending `// Wiki:` pointers

For a future code session (no `frontend/` source file carries one yet):

```text
TableResourceColumnMenu.tsx
// Wiki: development/table/Table-Features.md — Edit-columns menu: display config, reorder gutter with focus restore, panel sizing, tooltip suppression.

columnPreferences.ts
// Wiki: development/table/Table-Features.md — mb.table.<persistKey>.* localStorage keys and the precedence chain.

TableResourceEmptyState.tsx
// Wiki: development/table/Table-Features.md — empty body: UserSearch/Summit leads and the emptyState override.

TableResourceErrorState.tsx
// Wiki: development/table/Table-Features.md — error body: Summit lead, message fallback, Retry action.

TableResourceLoadingState.tsx
// Wiki: development/table/Table-Features.md — skeleton body and the skeletonRowCount ?? pageSize ?? 10 rule.

TableResourceInitialState.tsx
// Wiki: development/table/Table-Features.md — pre-fetch body row.

ExpandableRowRenderer.tsx
// Wiki: development/table/Table-Features.md — expandable row pair with synchronous panel content.

RowActionsRenderer.tsx
// Wiki: development/table/Table-Features.md — per-row OverflowMenu actions cell.

EditableCellRenderer.tsx
// Wiki: development/table/Table-Features.md — in-cell editor: Enter/blur save, Escape cancel, pending lock.

cellEditing.ts
// Wiki: development/table/Table-Features.md — seed/coerce/patch helpers for the onSave contract.

hooks/useCellEditing.ts
// Wiki: development/table/Table-Features.md — one-open-cell state, save lock, pending-row id.

renderCell.ts
// Wiki: development/table/Table-Features.md — cell-content precedence: render, nullish em dash, type renderer, text.

registry.ts
// Wiki: development/table/Table-Features.md — builtin column-type renderers and defineColumnTypes registration.

frontend/src/components/EmptySection/index.tsx
// Wiki: development/table/Table-Features.md — EmptySection replica: 3rem pictogram lead, title, description, action slot.
```

## Related Pages

- [Table Overview](Table-Overview) — architecture, doctrine, and the
  sort-state mirror these features sit on
- [ListPage Integration](Table-ListPage-Integration) — how the primary
  consumer wires sorting, pagination, persistence, and empty states
- [Table Known Issues](Table-Known-Issues) — sort determinism (issue c) and
  the dead-CSS removal (issue d) touch features documented here

## References

- In-repo cheat sheet: `frontend/src/components/TableResource/README.md` —
  quick start, feature configs, legacy → new mapping, test hooks
- [TanStack Table](https://tanstack.com/table) — v9 core (`useTable`,
  `functionalUpdate`, feature set)
- [Carbon for React](https://carbondesignsystem.com/) — `Pagination`,
  `TableToolbarMenu`, `TableExpandRow`, `OverflowMenu`, `SkeletonText`
