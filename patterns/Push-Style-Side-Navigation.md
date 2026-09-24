# Push-Style Side Navigation with Carbon `SideNav`

How to build a "push" side-navigation pattern with the Carbon Design System `SideNav` component. In this pattern, the left-hand menu stays in the document flow; when it opens, it pushes the main content to the right instead of floating above it.

The implementation lives in the MonoBlocks React + TypeScript + Vite frontend.

---

## Table of contents

- [Conceptual overview](#conceptual-overview)
  - [Overlay sidebars](#overlay-sidebars)
  - [Push sidebars](#push-sidebars)
  - [When a push sidebar makes sense](#when-a-push-sidebar-makes-sense)
- [Carbon's default `SideNav` behavior](#carbons-default-sidenav-behavior)
  - [Key classes and dimensions from the Carbon source](#key-classes-and-dimensions-from-the-carbon-source)
  - [Important props](#important-props)
- [This project's custom push implementation](#this-projects-custom-push-implementation)
  - [Layout: CSS grid in the shell](#layout-css-grid-in-the-shell)
  - [Nav state: store, hook, and `data-nav`](#nav-state-store-hook-and-data-nav)
  - [Persistence](#persistence)
  - [Transitions and reduced motion](#transitions-and-reduced-motion)
  - [Accessibility notes](#accessibility-notes)
- [Step-by-step replication guide](#step-by-step-replication-guide)
- [Common pitfalls and gotchas](#common-pitfalls-and-gotchas)
- [References](#references)

---

## Conceptual overview

### Overlay sidebars

An overlay sidebar is taken out of the normal document flow. It sits on top of the page, usually with a backdrop, and the main content stays the same size underneath. This is the default behavior of many off-canvas menus, including Carbon's `SideNav` before any overrides.

Pros:

- The content area width never changes, so components do not need to reflow.
- Simple to implement with `position: fixed` and a high `z-index`.

Cons:

- On large screens it wastes horizontal space because the menu covers content instead of sharing it.
- Users cannot see both the menu and the full page at the same time.

### Push sidebars

A push sidebar stays in the document flow. When it opens, it reserves space on the left and the main content shrinks to fit. When it closes, the content expands to fill the screen.

Pros:

- The full width of the screen is always used by either the menu or the content.
- Users can keep the menu open while still reading and interacting with the page.
- Content can adapt to the available width with container queries.

Cons:

- Content must reflow when the sidebar toggles, so components need to be container-query aware.
- You must override the component library's default overlay styles.

### When a push sidebar makes sense

Use a push sidebar when:

- The navigation contains links users want to keep visible while working (dashboards, CRUD apps, admin consoles).
- Screen real estate is limited and you want the menu to share space rather than cover it.
- You want content to reflow responsively based on the remaining width after the menu opens.

Avoid a push sidebar when:

- The menu is only a temporary overlay (mobile off-canvas menus are usually better as overlays).
- Reflowing the main content would break critical layouts or cause expensive re-renders.

---

## Carbon's default `SideNav` behavior

Carbon's `SideNav` is designed as an overlay navigation panel by default. The key source files are:

- `/frontend/node_modules/@carbon/react/es/components/UIShell/SideNav.js`
- `/frontend/node_modules/@carbon/styles/scss/components/ui-shell/side-nav/_side-nav.scss`

### Default styling

From `_side-nav.scss`:

```scss
.#{$prefix}--side-nav {
  position: fixed;
  z-index: z("header");
  overflow: hidden;
  inline-size: mini-units(6); // 48px collapsed rail
  inset-block: 0;
  inset-inline-start: 0;
  max-inline-size: mini-units(32); // 256px expanded
  transition:
    inline-size 0.11s cubic-bezier(0.2, 0, 1, 0.9),
    transform 0.11s cubic-bezier(0.2, 0, 1, 0.9);
  will-change: inline-size;
}

.#{$prefix}--side-nav--ux {
  inline-size: mini-units(32);
  inset-block-start: $spacing-09; // offset below the 48px header

  @include breakpoint-down("lg") {
    inline-size: 0;
  }
}
```

The component uses `position: fixed` and `inline-size` transitions. When expanded, the side nav is `256px` wide and sits above the content. Carbon also renders an overlay element that captures clicks and dims the rest of the page on small screens:

```scss
.#{$prefix}--side-nav__overlay {
  position: fixed;
  background-color: transparent;
  opacity: 0;
  transition: opacity...;
}

.#{$prefix}--side-nav__overlay-active {
  @include breakpoint-down("lg") {
    z-index: z("overlay");
    background-color: $overlay;
    block-size: 100vh;
    inline-size: 100vw;
    opacity: 1;
  }
}
```

### Key classes and dimensions from the Carbon source

| Class / state              | Meaning                                                                                                |
| -------------------------- | ------------------------------------------------------------------------------------------------------ |
| `cds--side-nav`            | The nav panel itself. `position: fixed`, `inline-size: 48px` rail, `max-inline-size: 256px`.           |
| `cds--side-nav--ux`        | Applied when the side nav is a child of the `Header`. Sets `inline-size: 256px` and top offset `48px`. |
| `cds--side-nav--expanded`  | Applied when open. Sets `inline-size: 256px`.                                                          |
| `cds--side-nav--collapsed` | Applied when `isFixedNav` is true and collapsed.                                                       |
| `cds--side-nav--rail`      | Rail variant, `inline-size: 48px`.                                                                     |
| `cds--side-nav__overlay`   | Click-catch overlay. Active only below the `lg` breakpoint in default Carbon.                          |
| `mini-units(32)`           | `256px` — the standard expanded width.                                                                 |
| `mini-units(6)`            | `48px` — the standard header height and rail width.                                                    |

### Important props

From `SideNav.js`:

| Prop              | Purpose                                                                           |
| ----------------- | --------------------------------------------------------------------------------- |
| `expanded`        | Controlled open/closed state. Makes the component controlled.                     |
| `isRail`          | Renders the nav as a narrow rail that expands on hover/focus.                     |
| `isFixedNav`      | Renders a persistent, non-overlay nav.                                            |
| `isPersistent`    | Controls whether the nav stays visible above the `lg` breakpoint. Default `true`. |
| `onToggle`        | Callback fired when an internal toggle event happens. Receives `(event, value)`.  |
| `defaultExpanded` | Initial open state for uncontrolled usage.                                        |

In a standard Carbon app, `SideNav` is used like this:

```tsx
<SideNav
  aria-label="Main navigation"
  expanded={isExpanded}
  onToggle={(_, value) => setIsExpanded(value)}
>
  <SideNavItems>{...}</SideNavItems>
</SideNav>
```

To turn this into a push sidebar, the `position: fixed` and overlay behavior must be overridden so the nav participates in a CSS grid.

---

## This project's custom push implementation

The custom implementation is split across four areas:

1. `AppShell` — wraps `SideNav` and `<main>` in a CSS grid.
2. `shell.scss` — overrides Carbon's `position: fixed`, defines grid tracks, and handles animation.
3. `stores/nav.ts` — vanilla state store with `localStorage` persistence.
4. `hooks/useNav/index.ts` — React hook that observes the DOM attribute and re-renders.

### Layout: CSS grid in the shell

See `frontend/src/components/AppShell/index.tsx`.

The shell renders the `Header`, then an `.mb-app` wrapper containing both the `SideNav` and the `<main>` content:

```tsx
<div ref={appRef} className="mb-app" data-nav={isOpen ? 'open' : 'closed'}>
  <SideNav className="mb-sidenav" aria-label="Main navigation" expanded={isOpen} onToggle={...}>
    <div className="mb-sidenav__label">Navigation</div>
    <SideNavItems>{...}</SideNavItems>
  </SideNav>

  <main id="main-content" className="app-shell__main" tabIndex={-1}>
    <Outlet />
  </main>
</div>
```

The `.mb-app` wrapper is a two-column grid. In `frontend/src/styles/shell.scss`:

```scss
.mb-app {
  display: grid;
  grid-template-columns: 0 1fr;
  margin-block-start: var(--cds-header-height);
  min-height: calc(100vh - var(--cds-header-height));
  transition: grid-template-columns var(--cds-duration-moderate-02)
    var(--cds-easing-standard-productive);
}

.mb-app[data-nav="open"] {
  grid-template-columns: var(--cds-sidenav-width) minmax(
      var(--cds-main-min-width),
      1fr
    );
}

@media (min-width: 672px) {
  .mb-app[data-nav="open"] {
    grid-template-columns: var(--cds-sidenav-width) 1fr;
  }
}
```

The first grid track starts at `0`. When `[data-nav='open']` is set, it grows to `var(--cds-sidenav-width)` (`256px`). The second track takes the remaining space, but never shrinks below `var(--cds-main-min-width)` (`320px`) so the content does not crush.

### Pulling the side nav out of overlay mode

Carbon's `.cds--side-nav` has `position: fixed`. The custom `.mb-sidenav` class overrides it and places the nav into the first grid cell:

```scss
.mb-sidenav {
  position: static !important; /* override Carbon's .cds--side-nav--ux position:fixed */
  grid-column: 1;
  z-index: var(--cds-z-nav);
  width: var(--cds-sidenav-width);
  min-width: 0; /* allow shrinking in 0px grid track */
  overflow: hidden;
  visibility: visible;
  transition: visibility var(--cds-duration-none) var(--cds-duration-none);
  background-color: var(--cds-shell-bg);
  color: var(--cds-shell-text);
}
```

Key points:

- `position: static !important` removes the nav from the fixed positioning context.
- `grid-column: 1` puts it in the first grid track.
- `min-width: 0` is required so the element can shrink inside a `0px` grid track.
- `overflow: hidden` clips the contents when the track is narrower than the nav's fixed width.

When the nav is closed, the first track is `0px` wide. The nav element itself is still `256px` wide, but `overflow: hidden` hides the part that extends past the track.

### Keeping the nav visible during the collapse animation

When the grid track collapses from `256px` to `0px`, the nav would normally be clipped immediately. To keep it visible for the duration of the transition, the closed state uses `visibility: hidden` with a delayed transition:

```scss
.mb-app:not([data-nav="open"]) .mb-sidenav {
  visibility: hidden;
  transition-delay: var(--cds-duration-moderate-02);
}
```

The delay matches the grid transition duration, so the nav stays visible until the slide-out finishes. The open state sets `visibility: visible` immediately.

### Making main content respond to available width

The main content area is declared as a container so child components can use container queries:

```scss
.mb-main,
.app-shell__main {
  grid-column: 2;
  container-type: inline-size;
  container-name: main;
  min-width: 0;
  padding: var(--cds-spacing-05);
  background-color: var(--cds-background);
  color: var(--cds-text-primary);
}
```

With `container-type: inline-size`, a child component can write:

```scss
@container main (min-width: 600px) {
  .my-component { ... }
}
```

This responds to the actual content width, which changes whenever the side nav opens or closes.

### Nav state: store, hook, and `data-nav`

`frontend/src/stores/nav.ts` is a small vanilla store:

```ts
const NAV_KEY = "mb-nav";

export type NavState = "open" | "closed";

let appEl: HTMLElement | null = null;

function getAppEl(): HTMLElement | null {
  appEl ??= document.querySelector(".mb-app");
  return appEl;
}

export const getNavState = (): NavState => {
  // Prefer the live DOM attribute (source of truth for the hook).
  const el = getAppEl();
  if (el) {
    const attr = el.getAttribute("data-nav");
    if (attr === "open" || attr === "closed") return attr;
  }
  try {
    const stored = globalThis.localStorage.getItem(NAV_KEY);
    if (stored === "open" || stored === "closed") return stored;
  } catch {
    // storage unavailable
  }
  return "closed";
};

export const setNavState = (state: NavState): void => {
  const el = getAppEl();
  if (el) {
    el.setAttribute("data-nav", state);
  }
  try {
    globalThis.localStorage.setItem(NAV_KEY, state);
  } catch {
    // storage unavailable — state still applies for this session
  }
};

export const toggleNav = (): NavState => {
  const next = getNavState() === "open" ? "closed" : "open";
  setNavState(next);
  return next;
};
```

`frontend/src/hooks/useNav/index.ts` exposes this to React:

```ts
import { useCallback } from "react";
import { useSyncExternalStore } from "react";
import {
  setNavState as applyNavState,
  toggleNav as toggleNavFn,
  NavState,
} from "@/stores/nav";

let appEl: HTMLElement | null = null;

function getAppEl(): HTMLElement | null {
  appEl ??= document.querySelector(".mb-app");
  return appEl;
}

function subscribe(cb: () => void): () => void {
  const el = getAppEl();
  if (!el) return () => undefined;

  const observer = new MutationObserver(() => cb());
  observer.observe(el, { attributes: true, attributeFilter: ["data-nav"] });

  return () => observer.disconnect();
}

function getSnapshot(): NavState {
  const attr = getAppEl()?.getAttribute("data-nav");
  return attr === "open" || attr === "closed" ? attr : "closed";
}

function getServerSnapshot(): NavState {
  return "closed";
}

export const useNav = () => {
  const navState = useSyncExternalStore(
    subscribe,
    getSnapshot,
    getServerSnapshot,
  );
  const isOpen = navState === "open";

  const setNavState = useCallback((s: NavState) => applyNavState(s), []);
  const toggleNav = useCallback(() => toggleNavFn(), []);

  return { navState, isOpen, setNavState, toggleNav };
};
```

Why a `MutationObserver` instead of a simple event emitter? The store writes the state to the DOM (`data-nav`) and `localStorage`. The hook observes the DOM, so any code path that updates the DOM attribute automatically triggers a React re-render. This keeps the store framework-agnostic while still integrating with React.

### Persistence

The nav state is persisted under the `localStorage` key `mb-nav`. The value is either `'open'` or `'closed'`. On the next visit, `getNavState()` reads it back and the `AppShell` initializes `isOpen` from `useNav()`. If `localStorage` is unavailable (private browsing, storage quota), the store falls back to the default `closed` state.

### Transitions and reduced motion

The grid column transition is driven by:

```scss
.mb-app {
  transition: grid-template-columns var(--cds-duration-moderate-02)
    var(--cds-easing-standard-productive);
}
```

This animates the first track from `0` to `256px` and back. The `prefers-reduced-motion` media query turns it off:

```scss
@media (prefers-reduced-motion: reduce) {
  .mb-app {
    transition-duration: var(--cds-duration-none);
  }

  .mb-app:not([data-nav="open"]) .mb-sidenav {
    transition-delay: var(--cds-duration-none);
  }
}
```

### Accessibility notes

- **Skip link**: `SkipToContent` links to `#main-content`.
- **Focus management**: The `main` element has `tabIndex={-1}` so the skip link can send focus there.
- **ARIA labels**: The hamburger button and the nav have explicit `aria-label` values that update based on `isOpen`.
- **Keyboard**: Carbon's `SideNav` already handles `Escape` to collapse when focus is inside the nav.

---

## Step-by-step replication guide

This guide reproduces the same push-style side nav from scratch in a React + Vite + Carbon project.

### 1. Add the custom dimensions to your tokens

```scss
:root {
  --cds-sidenav-width: 256px;
  --cds-main-min-width: 320px;
  --cds-header-height: 48px;
  --cds-z-header: 6000;
  --cds-z-nav: 6000;
}
```

### 2. Create the nav store

```ts
// stores/nav.ts
const NAV_KEY = "my-app-nav";
export type NavState = "open" | "closed";

let appEl: HTMLElement | null = null;
function getAppEl() {
  appEl ??= document.querySelector(".mb-app");
  return appEl;
}

export const getNavState = (): NavState => {
  const el = getAppEl();
  if (el) {
    const attr = el.getAttribute("data-nav");
    if (attr === "open" || attr === "closed") return attr;
  }
  try {
    const stored = globalThis.localStorage.getItem(NAV_KEY);
    if (stored === "open" || stored === "closed") return stored;
  } catch {}
  return "closed";
};

export const setNavState = (state: NavState): void => {
  getAppEl()?.setAttribute("data-nav", state);
  try {
    globalThis.localStorage.setItem(NAV_KEY, state);
  } catch {}
};

export const toggleNav = (): NavState => {
  const next = getNavState() === "open" ? "closed" : "open";
  setNavState(next);
  return next;
};
```

### 3. Create the `useNav` hook

```ts
// hooks/useNav.ts
import { useCallback } from "react";
import { useSyncExternalStore } from "react";
import {
  setNavState as applyNavState,
  toggleNav as toggleNavFn,
  type NavState,
} from "@/stores/nav";

let appEl: HTMLElement | null = null;
function getAppEl() {
  appEl ??= document.querySelector(".mb-app");
  return appEl;
}

function subscribe(cb: () => void): () => void {
  const el = getAppEl();
  if (!el) return () => undefined;
  const observer = new MutationObserver(() => cb());
  observer.observe(el, { attributes: true, attributeFilter: ["data-nav"] });
  return () => observer.disconnect();
}

function getSnapshot(): NavState {
  const attr = getAppEl()?.getAttribute("data-nav");
  return attr === "open" || attr === "closed" ? attr : "closed";
}

function getServerSnapshot(): NavState {
  return "closed";
}

export const useNav = () => {
  const navState = useSyncExternalStore(
    subscribe,
    getSnapshot,
    getServerSnapshot,
  );
  const isOpen = navState === "open";
  const setNavState = useCallback((s: NavState) => applyNavState(s), []);
  const toggleNav = useCallback(() => toggleNavFn(), []);
  return { navState, isOpen, setNavState, toggleNav };
};
```

### 4. Build the AppShell component

```tsx
// components/AppShell.tsx
import { useRef, useEffect } from "react";
import {
  Header,
  HeaderMenuButton,
  HeaderName,
  SideNav,
  SideNavItems,
  SideNavLink,
  SkipToContent,
} from "@carbon/react";
import { Outlet, useLocation } from "@tanstack/react-router";
import { useNav } from "@/hooks/useNav";

export const AppShell = () => {
  const { isOpen, toggleNav } = useNav();
  const appRef = useRef<HTMLDivElement>(null);
  const location = useLocation();

  useEffect(() => {
    appRef.current?.setAttribute("data-nav", isOpen ? "open" : "closed");
  }, [isOpen]);

  const navItems = [
    { key: "dashboard", path: "/", label: "Dashboard" },
    { key: "customers", path: "/customers", label: "Customers" },
  ];

  return (
    <>
      <SkipToContent className="mb-skip-link">
        Skip to main content
      </SkipToContent>

      <Header aria-label="My application header">
        <HeaderMenuButton
          isActive={isOpen}
          onClick={toggleNav}
          aria-label={isOpen ? "Close navigation menu" : "Open navigation menu"}
        />
        <HeaderName href="/" prefix="">
          My App
        </HeaderName>
      </Header>

      <div
        ref={appRef}
        className="mb-app"
        data-nav={isOpen ? "open" : "closed"}
      >
        <SideNav
          className="mb-sidenav"
          aria-label="Main navigation"
          expanded={isOpen}
        >
          <SideNavItems>
            {navItems.map((item) => (
              <SideNavLink
                key={item.key}
                to={item.path}
                isActive={location.pathname === item.path}
              >
                {item.label}
              </SideNavLink>
            ))}
          </SideNavItems>
        </SideNav>

        <main id="main-content" className="app-shell__main" tabIndex={-1}>
          <Outlet />
        </main>
      </div>
    </>
  );
};
```

### 5. Add the push-style styles

```scss
// styles/shell.scss

/* Fixed header */
.mb-shell-header {
  position: fixed;
  inset-block-start: 0;
  inset-inline: 0;
  z-index: var(--cds-z-header);
  height: var(--cds-header-height);
  background-color: var(--cds-shell-bg);
  color: var(--cds-shell-text);
}

/* Push-style app grid */
.mb-app {
  display: grid;
  grid-template-columns: 0 1fr;
  margin-block-start: var(--cds-header-height);
  min-height: calc(100vh - var(--cds-header-height));
  transition: grid-template-columns var(--cds-duration-moderate-02)
    var(--cds-easing-standard-productive);
}

.mb-app[data-nav="open"] {
  grid-template-columns: var(--cds-sidenav-width) minmax(
      var(--cds-main-min-width),
      1fr
    );
}

@media (min-width: 672px) {
  .mb-app[data-nav="open"] {
    grid-template-columns: var(--cds-sidenav-width) 1fr;
  }
}

/* Side nav pulled into grid flow */
.mb-sidenav {
  position: static !important;
  grid-column: 1;
  z-index: var(--cds-z-nav);
  width: var(--cds-sidenav-width);
  min-width: 0;
  overflow: hidden;
  visibility: visible;
  transition: visibility var(--cds-duration-none) var(--cds-duration-none);
  background-color: var(--cds-shell-bg);
  color: var(--cds-shell-text);
}

.mb-app:not([data-nav="open"]) .mb-sidenav {
  visibility: hidden;
  transition-delay: var(--cds-duration-moderate-02);
}

/* Main content area */
.app-shell__main {
  grid-column: 2;
  container-type: inline-size;
  container-name: main;
  min-width: 0;
  padding: var(--cds-spacing-05);
}

/* Reduced motion */
@media (prefers-reduced-motion: reduce) {
  .mb-app {
    transition-duration: var(--cds-duration-none);
  }

  .mb-app:not([data-nav="open"]) .mb-sidenav {
    transition-delay: var(--cds-duration-none);
  }
}
```

### 6. Consume the hook anywhere

```tsx
import { useNav } from "@/hooks/useNav";

export const SomeComponent = () => {
  const { isOpen, setNavState, toggleNav } = useNav();
  return <button onClick={toggleNav}>{isOpen ? "Close" : "Open"} nav</button>;
};
```

---

## Common pitfalls and gotchas

### 1. Carbon's `position: fixed` must be overridden

Carbon sets `position: fixed` on `.cds--side-nav`. If you do not override it, the nav floats above the grid and the main content will not shift. Use `position: static !important` on your custom class.

### 2. The nav needs `min-width: 0` and `overflow: hidden`

Without `min-width: 0`, a grid item refuses to shrink below its content width. Without `overflow: hidden`, the nav content will spill into the collapsed state.

### 3. Use `visibility` with `transition-delay` for the collapse animation

If you hide the nav immediately when `data-nav` changes to `closed`, the nav disappears before the grid track has finished collapsing. Delay `visibility: hidden` by the same duration as the grid transition so the slide-out animation remains visible.

### 4. Avoid z-index conflicts with the fixed header

The fixed `Header` and the side nav both need explicit `z-index` values. Keep the header above the page content but do not let the nav cover it. In this project both use `6000`, which is fine because they are in different stacking contexts.

### 5. Make child components respond with container queries

If a component uses media queries based on the viewport width, it will not know that the available content area just got smaller. Use `container-type: inline-size` on the main area and `@container main (…)` inside child components.

### 6. Be careful with `isFixedNav` and `isPersistent`

Carbon props like `isFixedNav` and `isPersistent` change class names and behavior. If you set them unintentionally, you may get a persistent rail, a collapsed state, or extra overlays that fight the push layout. Use only `expanded` and `onToggle` unless you specifically want Carbon's persistent/rail behavior.

### 7. The `onToggle` callback fires for hover in rail mode

When `isRail` is used, Carbon's `onToggle` is also triggered by mouse enter/leave. If your toggle handler does not guard against unchanged values, the state can flicker. In `AppShell` the handler checks `value !== isOpen` before calling `toggleNav()`.

---

## References

- `frontend/src/components/AppShell/index.tsx`
- `frontend/src/styles/shell.scss`
- `frontend/src/stores/nav.ts`
- `frontend/src/hooks/useNav/index.ts`
- `frontend/src/styles/tokens.scss`
- `frontend/node_modules/@carbon/react/es/components/UIShell/SideNav.js`
- `frontend/node_modules/@carbon/styles/scss/components/ui-shell/side-nav/_side-nav.scss`
