---
type: Pattern
title: Light/Dark Mode and System Preference
description: How MonoBlocks implements Carbon v11 light/dark mode, persists the user choice, and respects the OS preference without a flash of un-themed content
last_updated: '2026-10-21'
---

# Light/Dark Mode and System Preference

## Overview

MonoBlocks needs a theme switcher that works in three situations:

1. A user explicitly chooses light or dark and expects that choice to persist.
2. A user has never toggled the theme and expects the application to follow the OS preference.
3. The page reloads without a flash of the wrong theme before React has mounted.

This page explains how the React + Vite + TypeScript frontend satisfies all three. It covers Carbon v11 theme mechanics, the vanilla `theme.ts` store, the `useTheme` hook, the inline `index.html` restoration script, the OKLCH token architecture in `tokens.scss`, and a complete replication guide.

> **Which app this page describes.** Everything below is the **tracked `frontend/` app**: `frontend/src/stores/theme.ts`, `frontend/src/hooks/useTheme/index.ts`, `frontend/src/components/AppShell/index.tsx`, `frontend/index.html`, and `frontend/src/styles/tokens.scss`. The theme attribute is `data-carbon-theme`, the skin attribute is `data-mb-skin`, and the persistence keys are `mb-theme` and `mb-skin`.
>
> The **`frontend_old`** app — a local, untracked scratch copy — uses a different, simpler model: a `data-theme` attribute with `light`/`dark` values and a `theme-preference` key in `localStorage`, owned by a standalone `ThemeToggle` component at `frontend_old/src/components/ThemeToggle/index.tsx`. That component is documented in [ThemeToggle Component](ThemeToggle); its `data-theme` selectors do **not** apply to the tracked app described here.

## Carbon v11 theme basics

Carbon v11 exposes its design tokens as CSS custom properties named `--cds-*`. Components read these properties, so switching a theme is usually a matter of changing which values those properties resolve to.

Carbon supports four built-in theme identifiers that map to the `data-carbon-theme` attribute on the `<html>` element:

| Theme value | Mode | MonoBlocks usage |
|-------------|------|------------------|
| `white` | Light | Yes |
| `g10` | Light (gray 10) | No |
| `g90` | Dark (gray 90) | No |
| `g100` | Dark (gray 100) | Yes |

MonoBlocks uses only `white` for light mode and `g100` for dark mode.

Carbon also ships `Theme` and `GlobalTheme` components that can set the theme via React context. MonoBlocks does not use them because:

- They add an wrapper component that is not needed when the theme can be driven by a single attribute.
- An attribute on `<html>` is available immediately, which is important for avoiding a flash of un-themed content.
- The attribute approach works the same way during SSR/hydration because the value is present in the initial HTML.

## How the app stores and applies the theme

Source file: `frontend/src/stores/theme.ts`.

```typescript
const THEME_KEY = 'mb-theme';
const SKIN_KEY = 'mb-skin';

export type CarbonTheme = 'white' | 'g100';
export type Skin = 'cornerstone' | 'mono' | 'ember';

export const getTheme = (): CarbonTheme => {
  try {
    const stored = globalThis.localStorage.getItem(THEME_KEY);
    if (stored === 'g100' || stored === 'white') return stored;
  } catch {
    // storage unavailable
  }
  return window.matchMedia('(prefers-color-scheme: dark)').matches ? 'g100' : 'white';
};

export const setTheme = (theme: CarbonTheme): void => {
  document.documentElement.setAttribute('data-carbon-theme', theme);
  try {
    globalThis.localStorage.setItem(THEME_KEY, theme);
  } catch {
    // storage unavailable — theme still applies for this session
  }
};

export const toggleTheme = (): CarbonTheme => {
  const next = getTheme() === 'g100' ? 'white' : 'g100';
  setTheme(next);
  return next;
};
```

### Key points

- `THEME_KEY = 'mb-theme'` is the `localStorage` key.
- `getTheme()` returns the stored theme if it is valid; otherwise it falls back to `prefers-color-scheme`.
- `setTheme(theme)` writes the `data-carbon-theme` attribute on `<html>` and persists the value to `localStorage`.
- `toggleTheme()` flips between `white` and `g100`.

### Related brand skin mechanism

The same file also owns `Skin` and the `mb-skin` localStorage key:

```typescript
export const getSkin = (): Skin => {
  try {
    const stored = globalThis.localStorage.getItem(SKIN_KEY);
    if (stored === 'cornerstone' || stored === 'mono' || stored === 'ember') return stored;
  } catch {
    // storage unavailable
  }
  return 'cornerstone';
};

export const setSkin = (skin: Skin): void => {
  document.documentElement.setAttribute('data-mb-skin', skin);
  try {
    globalThis.localStorage.setItem(SKIN_KEY, skin);
  } catch {
    // storage unavailable
  }
};
```

Skins override interactive colors such as `--cds-interactive` and `--cds-button-primary`. They are independent of light/dark mode, although `tokens.scss` provides combined selectors for dark-mode skin variants. The rest of this page focuses on the light/dark theme; see [Per-Tenant Theming](Per-Tenant-Theming) for more on runtime brand overrides.

## No-flash first paint

Source file: `frontend/index.html`.

Before React loads, a synchronous inline IIFE reads the saved theme and sets `data-carbon-theme` on `<html>` immediately:

```html
<script>
  (function () {
    try {
      var theme = window.localStorage.getItem('mb-theme');
      if (theme !== 'white' && theme !== 'g100') {
        theme = window.matchMedia('(prefers-color-scheme: dark)').matches ? 'g100' : 'white';
      }
      document.documentElement.setAttribute('data-carbon-theme', theme);
      var skin = window.localStorage.getItem('mb-skin');
      if (skin === 'cornerstone' || skin === 'mono' || skin === 'ember') {
        document.documentElement.setAttribute('data-mb-skin', skin);
      }
    } catch (_) {
      /* storage unavailable — defaults apply */
    }
  })();
</script>
```

Because this script is synchronous and placed before the application script, the browser sets the attribute before any page content is painted. This prevents a flash of light content when the user has chosen dark mode, or vice versa. The same script also restores the saved brand skin so that skin colors are present on first paint.

## React reactivity

Source file: `frontend/src/hooks/useTheme/index.ts`.

```typescript
import { useCallback, useSyncExternalStore } from 'react';
import type { CarbonTheme, Skin } from '@/stores/theme';
import {
  getSkin,
  getTheme,
  setSkin as applySkin,
  setTheme as applyTheme,
  toggleTheme as toggleThemeFn,
} from '@/stores/theme';

function subscribe(cb: () => void): () => void {
  const observer = new MutationObserver(() => {
    cb();
  });
  observer.observe(document.documentElement, {
    attributes: true,
    attributeFilter: ['data-carbon-theme', 'data-mb-skin'],
  });
  return () => {
    observer.disconnect();
  };
}

function getSnapshot(): string {
  const theme = document.documentElement.getAttribute('data-carbon-theme') ?? 'white';
  const skin = document.documentElement.getAttribute('data-mb-skin') ?? 'cornerstone';
  return `${theme}:${skin}`;
}

function getServerSnapshot(): string {
  return 'white:cornerstone';
}

export const useTheme = () => {
  useSyncExternalStore(subscribe, getSnapshot, getServerSnapshot);
  const theme = getTheme();
  const skin = getSkin();
  const setTheme = useCallback((t: CarbonTheme) => applyTheme(t), []);
  const toggleTheme = useCallback(() => toggleThemeFn(), []);
  const setSkin = useCallback((s: Skin) => applySkin(s), []);
  return { theme, skin, setTheme, toggleTheme, setSkin };
};
```

### Why `useSyncExternalStore` plus a `MutationObserver`?

- The theme is owned by the DOM (`data-carbon-theme` on `<html>`), not by a React state container.
- Any code path that calls `setTheme` updates the DOM; the `MutationObserver` then notifies React.
- This keeps the store framework-agnostic while still making React reactive.
- The server snapshot returns `'white:cornerstone'` so SSR does not warn about hydration mismatches.

### Usage in `AppShell`

`frontend/src/components/AppShell/index.tsx` consumes the hook to render the theme toggle:

```tsx
const { theme, skin, toggleTheme, setSkin } = useTheme();

// ...

<HeaderGlobalAction
  aria-label={theme === 'g100' ? 'Switch to light theme' : 'Switch to dark theme'}
  onClick={toggleTheme}
>
  {theme === 'g100' ? <Sun size={20} /> : <Moon size={20} />}
</HeaderGlobalAction>
```

The button shows a sun icon in dark mode (to switch to light) and a moon icon in light mode (to switch to dark), and updates its accessible label based on the current theme.

The same header carries the skin switcher: a `ColorPalette` action opens a menu of the three skins (`cornerstone`, `mono`, `ember`), each rendered as a `SkinChip` button whose swatch is `aria-hidden` and whose label is the capitalised skin name. Selecting a chip calls `setSkin`, which writes `data-mb-skin` on `<html>` and persists it under `mb-skin`.

The header wordmark uses the brand monogram, `frontend/src/components/LogoMonogram/index.tsx`. The monogram is theme-aware: its two outer bars are `currentColor` (so they follow the shell text token) and its middle bar is `var(--cds-button-primary)`, which the skin overrides redefine — the mark changes with the active skin without any JavaScript.

`LandingPage` also calls `useTheme()` so that skin-related values are observed even though the landing page does not currently render a skin switcher.

## Token architecture / how colors change

Source file: `frontend/src/styles/tokens.scss`.

### Light mode

Light mode is defined on `:root` using OKLCH primitives from the neutral palette (50–950). Surfaces use the lightest steps, and text uses the darkest steps:

```scss
:root {
  --cds-background: var(--color-neutral-50);
  --cds-layer-01: var(--color-neutral-100);
  --cds-text-primary: var(--color-neutral-950);
  --cds-text-secondary: var(--color-neutral-700);
  --cds-interactive: var(--color-primary-600);
  // ...
}
```

### Dark mode

Dark mode is defined under `[data-carbon-theme='g100']`. The same neutral palette is reused, but the mapping is reversed: surfaces use 900–950 and text uses 0–100.

```scss
[data-carbon-theme='g100'] {
  color-scheme: dark;

  --cds-background: var(--color-neutral-950);
  --cds-layer-01: var(--color-neutral-900);
  --cds-text-primary: var(--color-neutral-50);
  --cds-text-secondary: var(--color-neutral-300);
  --cds-interactive: var(--color-primary-600);
  // ...
}
```

### System preference fallback

When no explicit `data-carbon-theme` is set, the OS preference takes over. The selector guards against overriding an explicit `white` or `g90` choice:

```scss
@media (prefers-color-scheme: dark) {
  :root:not([data-carbon-theme='white']):not([data-carbon-theme='g10']):not([data-carbon-theme='g90']) {
    --cds-background: var(--color-neutral-950);
    // ...
  }
}
```

The `:not(...)` guard is important: once a user toggles the theme, `data-carbon-theme` is set to either `white` or `g100`, and the media query should not override that choice.

### Shell chrome tokens

The shell does not use hard-coded colors. It maps its own tokens to Carbon semantic tokens so the header and side navigation follow the active theme automatically:

```scss
:root {
  --cds-shell-bg: var(--cds-layer-01);
  --cds-shell-text: var(--cds-text-primary);
  --cds-shell-text-muted: var(--cds-text-secondary);
  --cds-shell-hover: var(--cds-layer-hover-01);
  --cds-shell-active: var(--cds-layer-active-01);
}
```

These custom tokens are used in `shell.scss` for the header and side navigation.

### Brand skin overrides

Brand skins override only interactive tokens. `tokens.scss` includes combined selectors for each skin in dark mode:

```scss
[data-mb-skin='mono'] {
  --cds-interactive: #37474f;
  --cds-button-primary: #37474f;
  // ...
}

[data-mb-skin='mono'][data-carbon-theme='g100'] {
  --cds-interactive: #90a4ae;
  --cds-button-primary: #546e7a;
  // ...
}

[data-mb-skin='ember'] {
  --cds-interactive: #b3432a;
  --cds-button-primary: #b3432a;
  // ...
}

[data-mb-skin='ember'][data-carbon-theme='g100'] {
  --cds-interactive: #f08a72;
  --cds-button-primary: #b3432a;
  // ...
}
```

## System preference detection details

The system preference is read in two places:

1. `frontend/index.html` inline IIFE before first paint.
2. `frontend/src/stores/theme.ts` `getTheme()` when there is no valid stored value.

In both cases the API is the same:

```javascript
window.matchMedia('(prefers-color-scheme: dark)').matches ? 'g100' : 'white';
```

The system preference is only a default. Once the user toggles the theme, the following take precedence:

1. `data-carbon-theme` attribute on `<html>`.
2. `localStorage` entry under `mb-theme`.

The CSS fallback also respects the same rule through the `:not([data-carbon-theme='white'])` guard.

## Persistence / state ownership

| Concern | Source of truth | Storage |
|---------|-----------------|---------|
| Current theme | `data-carbon-theme` attribute on `<html>` | `localStorage` under `mb-theme` |
| Current skin | `data-mb-skin` attribute on `<html>` | `localStorage` under `mb-skin` |
| Server fallback | `'white:cornerstone'` | — |

All writes go through `setTheme` and `setSkin`, which update both the DOM attribute and `localStorage`. All reads go through `getTheme` and `getSkin`, which prefer the live DOM attribute and fall back to `localStorage` or system defaults. This makes the DOM attribute the single source of truth for the current session and `localStorage` the persistence layer.

## Replicable step-by-step guide

This guide reproduces the same light/dark setup in a new Carbon v11 + Vite + React project.

### 1. Install dependencies

```bash
npm install @carbon/react @carbon/icons-react
```

### 2. Create the theme store

```typescript
// src/stores/theme.ts
const THEME_KEY = 'mb-theme';
const SKIN_KEY = 'mb-skin';

export type CarbonTheme = 'white' | 'g100';
export type Skin = 'cornerstone' | 'mono' | 'ember';

export const getTheme = (): CarbonTheme => {
  try {
    const stored = globalThis.localStorage.getItem(THEME_KEY);
    if (stored === 'g100' || stored === 'white') return stored;
  } catch {
    // storage unavailable
  }
  return window.matchMedia('(prefers-color-scheme: dark)').matches ? 'g100' : 'white';
};

export const setTheme = (theme: CarbonTheme): void => {
  document.documentElement.setAttribute('data-carbon-theme', theme);
  try {
    globalThis.localStorage.setItem(THEME_KEY, theme);
  } catch {
    // storage unavailable
  }
};

export const toggleTheme = (): CarbonTheme => {
  const next = getTheme() === 'g100' ? 'white' : 'g100';
  setTheme(next);
  return next;
};

export const getSkin = (): Skin => {
  try {
    const stored = globalThis.localStorage.getItem(SKIN_KEY);
    if (stored === 'cornerstone' || stored === 'mono' || stored === 'ember') return stored;
  } catch {
    // storage unavailable
  }
  return 'cornerstone';
};

export const setSkin = (skin: Skin): void => {
  document.documentElement.setAttribute('data-mb-skin', skin);
  try {
    globalThis.localStorage.setItem(SKIN_KEY, skin);
  } catch {
    // storage unavailable
  }
};
```

### 3. Create the `useTheme` hook

```typescript
// src/hooks/useTheme.ts
import { useCallback, useSyncExternalStore } from 'react';
import type { CarbonTheme, Skin } from '@/stores/theme';
import {
  getSkin,
  getTheme,
  setSkin as applySkin,
  setTheme as applyTheme,
  toggleTheme as toggleThemeFn,
} from '@/stores/theme';

function subscribe(cb: () => void): () => void {
  const observer = new MutationObserver(() => cb());
  observer.observe(document.documentElement, {
    attributes: true,
    attributeFilter: ['data-carbon-theme', 'data-mb-skin'],
  });
  return () => observer.disconnect();
}

function getSnapshot(): string {
  const theme = document.documentElement.getAttribute('data-carbon-theme') ?? 'white';
  const skin = document.documentElement.getAttribute('data-mb-skin') ?? 'cornerstone';
  return `${theme}:${skin}`;
}

function getServerSnapshot(): string {
  return 'white:cornerstone';
}

export const useTheme = () => {
  useSyncExternalStore(subscribe, getSnapshot, getServerSnapshot);
  const theme = getTheme();
  const skin = getSkin();
  const setTheme = useCallback((t: CarbonTheme) => applyTheme(t), []);
  const toggleTheme = useCallback(() => toggleThemeFn(), []);
  const setSkin = useCallback((s: Skin) => applySkin(s), []);
  return { theme, skin, setTheme, toggleTheme, setSkin };
};
```

### 4. Add the inline restoration script to `index.html`

```html
<!doctype html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>My App</title>
    <script>
      (function () {
        try {
          var theme = window.localStorage.getItem('mb-theme');
          if (theme !== 'white' && theme !== 'g100') {
            theme = window.matchMedia('(prefers-color-scheme: dark)').matches ? 'g100' : 'white';
          }
          document.documentElement.setAttribute('data-carbon-theme', theme);
          var skin = window.localStorage.getItem('mb-skin');
          if (skin === 'cornerstone' || skin === 'mono' || skin === 'ember') {
            document.documentElement.setAttribute('data-mb-skin', skin);
          }
        } catch (_) {
          /* storage unavailable — defaults apply */
        }
      })();
    </script>
  </head>
  <body>
    <div id="root"></div>
    <script type="module" src="/src/main.tsx"></script>
  </body>
</html>
```

### 5. Load Carbon styles and custom tokens

```scss
// src/styles.scss
@use '@carbon/react';
@use './styles/tokens.scss';
```

Order matters: Carbon's defaults must be loaded first so `tokens.scss` can override them.

### 6. Add a toggle button

```tsx
// src/components/Header.tsx
import { HeaderGlobalAction } from '@carbon/react';
import { Moon, Sun } from '@carbon/icons-react';
import { useTheme } from '@/hooks/useTheme';

export const ThemeToggle = () => {
  const { theme, toggleTheme } = useTheme();
  return (
    <HeaderGlobalAction
      aria-label={theme === 'g100' ? 'Switch to light theme' : 'Switch to dark theme'}
      onClick={toggleTheme}
    >
      {theme === 'g100' ? <Sun size={20} /> : <Moon size={20} />}
    </HeaderGlobalAction>
  );
};
```

### 7. Define light/dark and system-preference CSS

```scss
// src/styles/tokens.scss
:root {
  --cds-background: var(--color-neutral-50);
  --cds-text-primary: var(--color-neutral-950);
  --cds-interactive: var(--color-primary-600);
  // ...
}

[data-carbon-theme='g100'] {
  --cds-background: var(--color-neutral-950);
  --cds-text-primary: var(--color-neutral-50);
  --cds-interactive: var(--color-primary-600);
  // ...
}

@media (prefers-color-scheme: dark) {
  :root:not([data-carbon-theme='white']):not([data-carbon-theme='g10']):not([data-carbon-theme='g90']) {
    --cds-background: var(--color-neutral-950);
    --cds-text-primary: var(--color-neutral-50);
    // ...
  }
}
```

## Testing / verification tips

| Test | Steps | Expected result |
|------|-------|-----------------|
| Toggle persists | Click the theme toggle; inspect `localStorage` | `mb-theme` is `white` or `g100`; `<html data-carbon-theme>` matches |
| System default dark | Set OS to dark mode, clear `mb-theme`, reload | `<html data-carbon-theme='g100'>` |
| System default light | Set OS to light mode, clear `mb-theme`, reload | `<html data-carbon-theme='white'>` |
| No flash | Throttle CPU, reload in dark mode | Page never renders the light background before the dark theme applies |
| E2E color assertion | Playwright: `page.emulateMedia({ colorScheme: 'dark' })` then assert computed `background-color` | Matches dark `--cds-background` |

### Manual verification in DevTools

1. Open the application in a browser.
2. Open DevTools → Application → Local Storage.
3. Toggle the theme button and watch `mb-theme` change.
4. Inspect the `<html>` element and confirm `data-carbon-theme` matches.
5. Change the OS color scheme and reload with no stored theme to verify the fallback.

## Common pitfalls

| Pitfall | Why it breaks the feature | How to avoid |
|---------|----------------------------|--------------|
| Hard-coding shell background to a constant dark value | Light mode shows a dark header | Use `--cds-shell-bg: var(--cds-layer-01)` |
| Setting the theme only after React mounts | Flash of un-themed content | Use the inline `index.html` IIFE |
| Forgetting `:not([data-carbon-theme='white'])` in the media query | OS preference overrides explicit user choice | Always guard the media query with `:not` selectors |
| Using only `prefers-color-scheme` without `localStorage` | Choice is lost on reload | Persist to `mb-theme` and restore in HTML |
| Not observing attribute changes | React components do not re-render | Use `useSyncExternalStore` with a `MutationObserver` |
| Using Carbon `Theme` wrappers without SSR care | Hydration mismatches or extra renders | Drive the theme from the `<html>` attribute |

## Related pages / references

- [Design System](Design-System) — SPAT Multi-Tenant Design System overview
- [OKLCH Token System](OKLCH-Token-System) — Perceptually uniform color space with Carbon semantic mapping
- [Per-Tenant Theming](Per-Tenant-Theming) — Runtime brand color and font overrides
- [Push-Style Side Navigation](Push-Style-Side-Navigation) — `AppShell` and theme-aware shell chrome
- IBM Carbon v11 [Theme documentation](https://carbondesignsystem.com/components/theme/usage/)
