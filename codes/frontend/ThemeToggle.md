---
type: Code
title: ThemeToggle Component
description: Light/dark mode toggle using React 19 useSyncExternalStore, Carbon IconButton, and localStorage
last_updated: '2026-09-04'
---

# ThemeToggle Component

Toggle button that switches between light and dark colour modes. Reads current theme from `document.documentElement.dataset.theme`, persists to `localStorage`, and uses Carbon's `IconButton` with Sun/Moon icons.

## Public Interface

```typescript
export function ThemeToggle(): React.ReactElement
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
<!DOCTYPE html>
<html lang="en">
  <head>
    <script>
      (function() {
        try {
          var theme = localStorage.getItem('theme-preference');
          if (theme === 'dark' || theme === 'light') {
            document.documentElement.dataset.theme = theme;
          }
        } catch (e) {}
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
// frontend/src/layouts/TopNavLayout.tsx
import { ThemeToggle } from '../components/ThemeToggle';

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
// frontend/src/layouts/SideNavLayout.tsx
import { ThemeToggle } from '../components/ThemeToggle';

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
// frontend/src/components/ThemeToggle.tsx (92 lines)
import { Moon, Sun } from '@carbon/icons-react';
import { IconButton } from '@carbon/react';
import { useCallback, useSyncExternalStore } from 'react';

export function ThemeToggle(): React.ReactElement {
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
}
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
