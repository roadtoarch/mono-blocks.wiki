---
type: Code
title: useContainerWidth Hook
description: ResizeObserver-based React hook that returns a ref, the container width, and a Carbon-style breakpoint bucket.
last_updated: '2026-10-21'
---

# useContainerWidth Hook

Observes the width of a DOM element with `ResizeObserver` and returns both the raw pixel width and a breakpoint bucket. This lets a component react to the size of its own container rather than the browser viewport.

> **Status: shipped, not yet wired.** The hook lives at `frontend/src/hooks/useContainerWidth/index.ts` and is **not** on the `frontend/src/hooks/index.ts` barrel — that barrel exports only `useDashboard`, `useEntityDetail`, `useEntityList`, `useNav`, `useTheme`, and `useToasts`. A consumer therefore imports the hook directly (`import { useContainerWidth } from '@/hooks/useContainerWidth'`), the same way the app imports `@/hooks/useEntityDetail` and `@/hooks/useDashboard`. **No tracked component consumes it** — `useContainerWidth` appears nowhere in `frontend/src` outside its own file. The tracked app drives its container-aware behaviour with **CSS container queries** instead (`container-name: main` on `.mb-main`, `container-name: table` on `.mb-table-wrapper`, `container-name: kpi-grid` on `.mb-kpi-grid`, with `@container` rules at the bottom of `frontend/src/styles/components.scss`). Reach for the hook only when the React tree must change, not for a purely visual change.

## Public interface

```ts
export type ContainerBreakpoint = 'sm' | 'md' | 'lg';

export interface UseContainerWidthOptions {
  breakpoints?: { sm: number; md: number };
}

export interface UseContainerWidthResult {
  ref: React.RefObject<HTMLDivElement | null>;
  width: number;
  breakpoint: ContainerBreakpoint;
}

export const useContainerWidth = (
  options?: UseContainerWidthOptions,
): UseContainerWidthResult;
```

## Return shape

| Property | Type | Description |
|---|---|---|
| `ref` | `React.RefObject<HTMLDivElement \| null>` | Attach this ref to the element whose width should be observed. |
| `width` | `number` | Current width in pixels. Starts at `0` before the first observation. |
| `breakpoint` | `ContainerBreakpoint` | Current bucket: `sm`, `md`, or `lg`. |

## Default breakpoints

| Breakpoint | Width range |
|---|---|
| `sm` | `< 320px` |
| `md` | `320px` – `671px` |
| `lg` | `>= 672px` |

The defaults are intentionally smaller than Carbon's viewport grid because they describe the space inside `.mb-main`, not the full viewport.

## Customization

Pass an object with `sm` and `md` thresholds:

```ts
const { ref, width, breakpoint } = useContainerWidth({
  breakpoints: { sm: 240, md: 480 },
});
```

`md` is the upper bound of the `md` bucket; anything `>= md` becomes `lg`. `sm` is the upper bound of the `sm` bucket.

## Example

```tsx
import { useContainerWidth } from '@/hooks/useContainerWidth';

export function ResponsivePanel() {
  const { ref, width, breakpoint } = useContainerWidth();

  return (
    <div ref={ref}>
      <p>Width: {width}px</p>
      <p>Breakpoint: {breakpoint}</p>
      {breakpoint === 'sm' ? <CompactView /> : <FullView />}
    </div>
  );
}
```

## Gotchas

- **Initial state is `width: 0`, `breakpoint: 'sm'`.** Render a `sm`-safe fallback or skeleton on first paint.
- **Attach `ref` to the element that defines the width you care about.** Extra wrappers can measure the wrong box.
- **Not for purely visual changes.** Use CSS container queries if the React tree does not need to change.
- **Client-side only.** `ResizeObserver` does not exist outside the browser.

## Related

- [Container-Aware Responsive Layout](Container-Aware-Responsive-Layout) — the pattern this hook implements
- [EntityTable](EntityTable) — the upstream nr-waste-plus component that consumed the hook

## Metadata for tooling

| Key | Value |
|---|---|
| `source_file` | `frontend/src/hooks/useContainerWidth/index.ts` |
| `exported_symbols` | `useContainerWidth`, `ContainerBreakpoint`, `UseContainerWidthOptions`, `UseContainerWidthResult` |
| `default_breakpoints` | `sm: < 320px`, `md: 320px–671px`, `lg: >= 672px` |
| `related_scss_classes` | `.mb-main` (`container-name: main`), `.mb-table-wrapper` (`container-name: table`), `.mb-kpi-grid` (`container-name: kpi-grid`) |
| `convention` | Return `{ ref, width, breakpoint }`; thresholds overridable via `breakpoints` option |
