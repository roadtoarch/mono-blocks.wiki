---
type: Code
title: ThemeToggle Component
description: Light/dark mode toggle using React 19 useSyncExternalStore, Carbon IconButton, and localStorage
last_updated: '2026-10-21'
---

# ThemeToggle Component

Toggle button that switches between light and dark colour modes. Reads current theme from `document.documentElement.dataset.theme`, persists to `localStorage`, and uses Carbon's `IconButton` with Sun/Moon icons.

> **Where this component lives.** `ThemeToggle` ships in the **`frontend_old`** app, at `frontend_old/src/components/ThemeToggle/index.tsx` (92 lines). The tracked `frontend/` app has **no** `ThemeToggle` component and no `data-theme` attribute — it uses a different mechanism entirely: a Carbon theme/skin store in `frontend/src/stores/theme.ts` that writes `data-carbon-theme` (`white` | `g100`) and `data-mb-skin` (`cornerstone` | `mono` | `ember`) and persists them under the `localStorage` keys `mb-theme` and `mb-skin`, exposed through the `useTheme` hook at `frontend/src/hooks/useTheme/index.ts`. This page documents the `frontend_old` component; the tracked app's light/dark behaviour is covered by [Light/Dark Mode and System Preference](Light-Dark-Mode-and-System-Preference).

## Public Interface

```typescript
export const ThemeToggle = (): React.ReactElement;
```

**Returns:** A Carbon `IconButton` component with Sun or Moon icon depending on current theme.

## Dependencies

| Dependency | Version | Purpose |
|---|---|---|
| `@carbon/react` | 11.x | `IconButton` component |
| `@carbon/icons-react` | 11.x | `Sun`, `Moon` icons |
| `react` | 19.2 | `useSyncExternalStore`, `useCallback` |

## State Management

Uses React 19's `useSyncExternalStore` hook instead of `useState` + `useEffect`. This avoids the flash of incorrect theme on initial render and keeps the store trivially testable.

### External Store Implementation

```typescript
type Theme = 'light' | 'dark';
type Listener = () => void;

const listeners = new Set<Listener>();

function subscribe(listener: Listener): () => void {
  listeners.add(listener);
  return () => {
    listeners.delete(listener);
  };
}

function getSnapshot(): Theme {
  return document.documentElement.dataset.theme === 'dark' ? 'dark' : 'light';
}

function setTheme(theme: Theme): void {
  if (theme === getTheme()) return;
  applyTheme(theme);
  listeners.forEach((fn) => {
    fn();
  });
}
```

The store reads from `document.documentElement.dataset.theme` (the source of truth) and notifies listeners when the theme changes. No React state is involved.

## Persistence

Stores the user's preference in `localStorage` under the key `"theme-preference"`.

```typescript
const THEME_STORAGE_KEY = 'theme-preference';

function applyTheme(theme: Theme): void {
  document.documentElement.dataset.theme = theme;
  try {
    globalThis.localStorage.setItem(THEME_STORAGE_KEY, theme);
  } catch {
    /* localStorage may be unavailable (private browsing, quota). Ignore. */
  }
}
```

The `try/catch` handles cases where `localStorage` is unavailable (private browsing, quota exceeded).

## Flash Prevention

A blocking inline `<script>` in `index.html` restores the saved theme before React mounts:

```html
<!-- frontend_old/index.html -->
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <link rel="icon" type="image/svg+xml" href="/favicon.svg" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>frontend</title>

    <!-- Inline script: restore saved colour-mode before first paint to
         avoid a flash of wrong-theme content. -->
    <script>
      (function () {
        try {
          var t = localStorage.getItem('theme-preference');
          if (t === 'light' || t === 'dark') {
            document.documentElement.dataset.theme = t;
          }
        } catch (_) {}
      })();
    </script>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.tsx"></script>
  </body>
</html>
```

This prevents the flash of incorrect theme that would occur if React had to mount first.

## Integration Points

### TopNavLayout

```tsx
// frontend_old/src/components/layouts/TopNavLayout.tsx
import { ThemeToggle } from '../ThemeToggle';

export function TopNavLayout({ children }: { children: React.ReactNode }) {
  return (
    <Header>
      {/* ... */}
      <HeaderGlobalBar>
        <ThemeToggle />
        {/* ... */}
      </HeaderGlobalBar>
    </Header>
  );
}
```

### SideNavLayout

```tsx
// frontend_old/src/components/layouts/SideNavLayout.tsx
import { ThemeToggle } from '../ThemeToggle';

export function SideNavLayout({ children }: { children: React.ReactNode }) {
  return (
    <>
      <Header>
        <HeaderGlobalBar>
          <ThemeToggle />
        </HeaderGlobalBar>
      </Header>
      <SideNav>{/* ... */}</SideNav>
      <main>{children}</main>
    </>
  );
}
```

Both layouts place `ThemeToggle` within `HeaderGlobalBar`, which positions it in the application header's right side.

## Accessibility

- **Keyboard navigation:** `IconButton` is focusable and activates on Enter/Space
- **ARIA labels:** `label` prop provides screen reader text ("Switch to light mode" / "Switch to dark mode")
- **Icon contrast:** Sun/Moon icons inherit `--cds-icon-primary` token (WCAG AA compliant)
- **Focus indicator:** `--cds-focus` token provides visible focus ring (primary.600 in light mode, primary.400 in dark mode)

## Constraints

- **Requires inline script in `index.html`** — without the blocking script, users see a flash of the default theme (light) before React mounts and reads `localStorage`
- **localStorage must be available** — if `localStorage` is disabled (private browsing, quota exceeded), the theme preference is not persisted across page loads. The component still works within the current session.
- **Carbon v11 required** — uses `IconButton` and icon components from `@carbon/react` and `@carbon/icons-react`

## Implementation Details

### Component Source

```typescript
// frontend_old/src/components/ThemeToggle/index.tsx (92 lines)
import { Moon, Sun } from '@carbon/icons-react';
import { IconButton } from '@carbon/react';
import { useCallback, useSyncExternalStore } from 'react';

export const ThemeToggle = (): React.ReactElement => {
  const theme = useSyncExternalStore(subscribe, getSnapshot);

  const handleToggle = useCallback(() => {
    setTheme(getTheme() === 'light' ? 'dark' : 'light');
  }, []);

  const isDark = theme === 'dark';

  return (
    <IconButton
      label={isDark ? 'Switch to light mode' : 'Switch to dark mode'}
      kind="ghost"
      onClick={handleToggle}
      size="lg"
    >
      {isDark ? <Sun size={20} /> : <Moon size={20} />}
    </IconButton>
  );
};
```

### Helper Functions

```typescript
function getTheme(): Theme {
  return document.documentElement.dataset.theme === 'dark' ? 'dark' : 'light';
}

function applyTheme(theme: Theme): void {
  document.documentElement.dataset.theme = theme;
  try {
    globalThis.localStorage.setItem(THEME_STORAGE_KEY, theme);
  } catch {
    /* localStorage may be unavailable (private browsing, quota). Ignore. */
  }
}
```

## Related

- [Design System Overview](Design-System-Overview) — System boundary and data flow
- [OKLCH Token System](OKLCH-Token-System) — Light/dark mode token mapping
- [applyTheme Module](applyTheme) — Runtime tenant theme application
