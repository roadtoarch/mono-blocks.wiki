---
type: Pattern
title: Container-Aware Responsive Layout
description: Use ResizeObserver to drive React rendering from a container's width instead of the viewport, so side nav push and other container shrinkage triggers the correct layout.
last_updated: '2026-09-15'
---

# Container-Aware Responsive Layout

Viewport media queries cannot see when a component's own container shrinks. In mono-blocks, `.mb-main` narrows whenever the push side nav opens, but the browser window stays the same size. A container-aware pattern observes the element that actually holds the content and switches the React tree based on that width.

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

## Example: EntityTable

[EntityTable](EntityTable) uses the hook to choose between a Carbon `Table` at `md`/`lg` and a stacked `Tile` card layout at `sm`:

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

The outer `div` receives the ref and becomes the measured container. The component does not care about the viewport; it cares about the width of the element the table is actually rendered inside.

## Styling notes

The narrow card layout uses the following classes from `components.scss`:

| Class | Purpose |
|---|---|
| `.mb-entity-cards` | Grid wrapper for the card list |
| `.mb-entity-card` | Individual Carbon `Tile` card |
| `.mb-entity-card__header` | Card title link |
| `.mb-entity-card__fields` | Definition list of field values |
| `.mb-entity-card__label` | Field label |
| `.mb-entity-card__actions` | Edit / delete action buttons |
| `.mb-entity-card__sort-bar` | Inline sort button bar |
| `.mb-entity-card__sort-button` | Sort toggle |

All values use Carbon v11 `--cds-*` tokens (spacing, color, typography) so the cards respond to tenant theme and light/dark mode automatically.

## Constraints and gotchas

- **Initial width is zero.** `width` starts at `0` and `breakpoint` starts at `sm` until the first observation. Render something safe for `sm` or use a skeleton.
- **Attach the ref to the same element that defines the container width.** Wrapping the measured element in extra `div`s can measure the wrong box.
- **Do not use the hook for purely visual changes.** If the DOM structure does not change, use CSS container queries to avoid extra renders.
- **ResizeObserver fires after layout.** The hook reads the initial size with `getBoundingClientRect` and then observes subsequent changes.
- **SSR is not a concern for the browser-only `ResizeObserver`.** The hook is client-side only; server renders will see the initial `0`/`sm` state.
- **Cleanup is handled.** The observer disconnects when the component unmounts or the thresholds change.

## Related

- [useContainerWidth](useContainerWidth) — the hook that implements the pattern
- [EntityTable](EntityTable) — the component that applies it
- [Design System](Design-System) — Carbon v11 token usage

## Metadata for tooling

| Key | Value |
|---|---|
| `source_files` | `frontend/src/hooks/useContainerWidth.ts`, `frontend/src/components/EntityTable.tsx`, `frontend/src/styles/components.scss` |
| `exported_symbols` | `useContainerWidth`, `EntityTable`, `SkeletonTable` |
| `default_breakpoints` | `sm: < 320px`, `md: 320px–671px`, `lg: >= 672px` |
| `related_scss_classes` | `.mb-entity-cards`, `.mb-entity-card`, `.mb-entity-card__header`, `.mb-entity-card__fields`, `.mb-entity-card__label`, `.mb-entity-card__actions`, `.mb-entity-card__sort-bar`, `.mb-entity-card__sort-button` |
| `convention` | Container-aware React rendering via `ResizeObserver`; prefer CSS container queries for purely visual changes |
