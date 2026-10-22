---
type: Code
title: EntityTable Component
description: Schema-driven data table that switches between a Carbon Table and a stacked Tile card layout based on container width.
last_updated: '2026-10-21'
---

# EntityTable Component

> **Status: this page documents an upstream nr-waste-plus component, not mono-blocks code.** `EntityTable` does not exist in this repository — not in the tracked `frontend/` app, not in `frontend_old/`. It came from the upstream **nr-waste-plus** reference repo, where it was the schema-driven table that switched between a Carbon `Table` and a stacked Carbon `Tile` card layout on container width.
>
> **Mono-blocks' equivalent** is the generic `TableResource` in `frontend/src/components/TableResource/`, driven by the entity schema rather than by a breakpoint bucket, and rendered by the generic `ListPage` in `frontend/src/pages/ListPage/`. The tracked app also does its container-aware column hiding with **CSS container queries** (`container-name: table` on `.mb-table-wrapper` in `frontend/src/styles/components.scss`) instead of a `ResizeObserver` hook. The `useContainerWidth` hook the upstream component used does ship here, at `frontend/src/hooks/useContainerWidth/index.ts`, but no tracked component consumes it.
>
> The rest of this page records the upstream contract for reference. Do not treat it as a file to edit — the equivalent mono-blocks work is in [ListPage Integration](Table-ListPage-Integration) and [Table Overview](Table-Overview).

Renders a list of entity records. At `md` and `lg` container widths it shows a Carbon `Table`; at `sm` it falls back to a stacked card layout built from Carbon `Tile`. The switch is driven by [useContainerWidth](useContainerWidth), so it responds to the table's own container rather than the viewport.

## Public interface

```ts
export interface EntityTableProps {
  type: EntityType;
  schema: EntityConfig;
  records: EntityRecord[];
  refCaches: Record<string, Record<string, string>>;
  sort: SortDef;
  onSort: (sort: SortDef) => void;
}

export function EntityTable(props: EntityTableProps): React.ReactElement;
export function SkeletonTable({ colCount, rowCount }: { colCount: number; rowCount: number }): React.ReactElement;
```

## Props

| Prop | Type | Description |
|---|---|---|
| `type` | `EntityType` | Entity type used for routing and title resolution. |
| `schema` | `EntityConfig` | Field schema; drives visible columns and cell formatting. |
| `records` | `EntityRecord[]` | Records to render. |
| `refCaches` | `Record<string, Record<string, string>>` | Lookup caches for reference fields. |
| `sort` | `SortDef` | Current sort state. |
| `onSort` | `(sort: SortDef) => void` | Called when a user toggles a column sort. |

## Layout switching

The component attaches the `useContainerWidth` ref to its outer wrapper. When the breakpoint is `sm`, it renders `NarrowCards`; otherwise it renders `WideTable`.

```tsx
export function EntityTable(props: EntityTableProps) {
  const { ref, breakpoint } = useContainerWidth();

  return (
    <div ref={ref} className="mb-entity-table">
      {breakpoint === 'sm' ? <NarrowCards {...props} /> : <WideTable {...props} />}
    </div>
  );
}
```

Both layouts share `resolveCellValue` for formatting dates, numbers, tags, and reference lookups, so the cell rendering stays consistent.

## Wide table layout

`WideTable` renders a Carbon `Table`, `TableHead`, sortable `TableHeader` cells, and per-row action links. Numeric columns use `mb-table__cell--numeric`; the first column links to the detail page.

## Narrow card layout

`NarrowCards` maps each record to a Carbon `Tile` with:

- A header linking to the detail view.
- A definition list of remaining fields.
- Edit and delete action buttons.
- A floating `SortButtonBar` for ordering cards on small screens.

## Styling

The card layout is styled by classes in `components.scss`:

| Class | Purpose |
|---|---|
| `.mb-entity-cards` | Grid wrapper for the card list |
| `.mb-entity-card` | Carbon `Tile` card container |
| `.mb-entity-card__header` | Card title / detail link |
| `.mb-entity-card__fields` | Definition list wrapper |
| `.mb-entity-card__label` | Field label |
| `.mb-entity-card__actions` | Edit / delete buttons |
| `.mb-entity-card__sort-bar` | Inline sort button bar |
| `.mb-entity-card__sort-button` | Individual sort toggle |

All visual values come from Carbon v11 `--cds-*` tokens, so cards inherit tenant themes and light/dark mode.

## Constraints

- **Requires the container to be measurable.** The outer wrapper must have a layout box; `width: 100%` or equivalent is usually enough.
- **First render uses the `sm` layout.** Because `useContainerWidth` starts at `sm`, avoid fetching data or running side effects that assume the final breakpoint.
- **Sort state is controlled from the parent.** `EntityTable` does not own sort state; it receives `sort` and `onSort`.

## Related

- [useContainerWidth](useContainerWidth) — the hook the upstream component used
- [Container-Aware Responsive Layout](Container-Aware-Responsive-Layout) — the pattern

## Metadata for tooling

| Key | Value |
|---|---|
| `source_file` | upstream nr-waste-plus — no mono-blocks equivalent file; see the status note above |
| `mono_blocks_equivalent` | `frontend/src/components/TableResource/` + `frontend/src/pages/ListPage/` + `frontend/src/hooks/useContainerWidth/index.ts` |
| `exported_symbols` | `EntityTable`, `SkeletonTable`, `EntityTableProps` (upstream) |
| `default_breakpoints_consumed` | `sm: < 320px`, `md: 320px–671px`, `lg: >= 672px` |
| `related_scss_classes` | upstream only — `.mb-entity-table`, `.mb-entity-cards`, `.mb-entity-card*`; none of these exist in `frontend/src/styles/` |
| `convention` | Container-aware render switch via `useContainerWidth`; shared cell formatting in `resolveCellValue` |
