---
type: Pattern
title: Container-Aware Responsive Layout
description: Use ResizeObserver to drive React rendering from a container's width instead of the viewport, so side nav push and other container shrinkage triggers the correct layout.
last_updated: '2026-10-21'
---

# Container-Aware Responsive Layout

Viewport media queries cannot see when a component's own container shrinks. In mono-blocks, `.mb-main` narrows whenever the push side nav opens, but the browser window stays the same size. A container-aware pattern observes the element that actually holds the content and switches the React tree based on that width.

> **Known gap in the tracked `frontend/`.** The hook ships — `frontend/src/hooks/useContainerWidth/index.ts` — but **no tracked component consumes it**: `useContainerWidth` appears nowhere in `frontend/src` outside its own file. The tracked app implements container-aware behaviour the other way, with **CSS container queries**: `frontend/src/styles/shell.scss` declares `.mb-main` as `container-type: inline-size; container-name: main`, `frontend/src/styles/components.scss` declares `.mb-table-wrapper` as `container-name: table` and `.mb-kpi-grid` as `container-name: kpi-grid`, and the responsive rules at the bottom of `components.scss` are `@container main (min-width: …)` / `@container table (…)` blocks. Use the CSS route for a purely visual change; reach for the hook only when the **React tree** has to change.

## When to use

- A component lives inside a resizable container (side nav push, split pane, dashboard tile, dialog).
- The same component must render differently at small and large widths.
- CSS container queries are enough for visual tweaks, but the component needs a different React structure (for example, a table versus cards).

## When not to use

- The layout change is purely visual. Prefer CSS container queries or `@container` rules in Sass.
- The component is always full viewport width. A normal viewport media query is simpler.
- The value is needed outside a single component. Lift the measurement up or use a context.

## How it works

[useContainerWidth](useContainerWidth) creates a `ResizeObserver` on the element you attach its ref to. It returns the raw pixel width and a breakpoint bucket:

```ts
const { ref, width, breakpoint } = useContainerWidth();
```

Default breakpoints mirror Carbon's grid but are tuned to a container context:

| Breakpoint | Width range |
|---|---|
| `sm` | `< 320px` |
| `md` | `320px` – `671px` |
| `lg` | `>= 672px` |

You can override the `sm` and `md` thresholds by passing a `breakpoints` option.

## Example: switching the React tree on a container breakpoint

The hook is the mechanism for a component that must render a **different React tree** at a container breakpoint. The pattern is generic — attach the ref to the element that defines the container width, and branch on the bucket:

```tsx
export function ResponsiveTable(props: TableProps) {
  const { ref, breakpoint } = useContainerWidth();

  return (
    <div ref={ref} className="mb-responsive-table">
      {breakpoint === 'sm' ? <NarrowCards {...props} /> : <WideTable {...props} />}
    </div>
  );
}
```

The outer `div` receives the ref and becomes the measured container. The component does not care about the viewport; it cares about the width of the element the table is actually rendered inside.

**There is no `EntityTable` component in mono-blocks.** The `EntityTable` that used this pattern — a Carbon `Table` at `md`/`lg` switching to stacked Carbon `Tile` cards at `sm` — belongs to the upstream **nr-waste-plus** reference repo, and it no longer exists in this codebase either. Its job is done here by the generic `TableResource` in `frontend/src/components/TableResource/`, driven by the schema rather than by a breakpoint bucket, and by the CSS container queries in `frontend/src/styles/components.scss` for the column-hiding rules. See [EntityTable](EntityTable) for the upstream component's contract.

## Styling notes

The upstream `EntityTable` styled its card layout with classes that have **no counterpart in this repository** — `.mb-entity-cards`, `.mb-entity-card`, `.mb-entity-card__header`, `.mb-entity-card__fields`, `.mb-entity-card__label`, `.mb-entity-card__actions`, `.mb-entity-card__sort-bar`, `.mb-entity-card__sort-button` are absent from `frontend/src/styles/`. The tracked styling that does exist:

| Selector | Purpose |
|---|---|
| `.mb-main` (`shell.scss`) | `container-name: main` — the content column; the container the responsive rules query against |
| `.mb-table-wrapper` (`components.scss`) | `container-name: table` — wraps the data table; carries the `@container table (…)` column-hiding rules |
| `.mb-kpi-grid` (`components.scss`) | `container-name: kpi-grid` — the KPI tile grid; reflows to 2 and 4 columns under `@container main (min-width: …)` |

All values use Carbon v11 `--cds-*` tokens (spacing, color, typography) so the components respond to tenant theme and light/dark mode automatically.

## Constraints and gotchas

- **Initial width is zero.** `width` starts at `0` and `breakpoint` starts at `sm` until the first observation. Render something safe for `sm` or use a skeleton.
- **Attach the ref to the same element that defines the container width.** Wrapping the measured element in extra `div`s can measure the wrong box.
- **Do not use the hook for purely visual changes.** If the DOM structure does not change, use CSS container queries to avoid extra renders.
- **ResizeObserver fires after layout.** The hook reads the initial size with `getBoundingClientRect` and then observes subsequent changes.
- **SSR is not a concern for the browser-only `ResizeObserver`.** The hook is client-side only; server renders will see the initial `0`/`sm` state.
- **Cleanup is handled.** The observer disconnects when the component unmounts or the thresholds change.

## Related

- [useContainerWidth](useContainerWidth) — the hook that implements the pattern
- [EntityTable](EntityTable) — the upstream nr-waste-plus component that applied it
- [Design System](Design-System) — Carbon v11 token usage

## Metadata for tooling

| Key | Value |
|---|---|
| `source_files` | `frontend/src/hooks/useContainerWidth/index.ts`, `frontend/src/styles/shell.scss`, `frontend/src/styles/components.scss` |
| `exported_symbols` | `useContainerWidth`, `ContainerBreakpoint`, `UseContainerWidthOptions`, `UseContainerWidthResult` |
| `default_breakpoints` | `sm: < 320px`, `md: 320px–671px`, `lg: >= 672px` |
| `related_scss_classes` | `.mb-main` (`container-name: main`), `.mb-table-wrapper` (`container-name: table`), `.mb-kpi-grid` (`container-name: kpi-grid`) |
| `convention` | Container-aware React rendering via `ResizeObserver`; prefer CSS container queries for purely visual changes |
