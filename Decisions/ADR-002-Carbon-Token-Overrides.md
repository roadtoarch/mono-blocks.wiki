---
type: ADR
title: 'ADR-002: Carbon Token Overrides'
description: Runtime CSS custom property overrides instead of Sass theme customization for per-tenant branding
last_updated: '2026-10-21'
---

# ADR-002: Carbon Token Overrides

## Status

Accepted. Implemented in `frontend/src/styles/tokens.scss` (624 lines) and `frontend_old/src/tenant/applyTheme.ts` (110 lines). Build passes (`yarn build` ✅), lint passes (`yarn lint` ✅).

> **Where each file lives.** The token layer the tracked app ships is `frontend/src/styles/tokens.scss` (624 lines). The runtime tenant override this decision is about ships in the `frontend_old` app, at `frontend_old/src/tenant/applyTheme.ts` (110 lines) — the tracked `frontend/` app has no `tenant/` directory and no runtime tenant override. The cascade examples below quote the `frontend_old` token layer's attribute selectors (`[data-theme='light']` and `[data-theme='dark']`, in `frontend_old/src/styles/tokens.scss`); the tracked token layer switches on `[data-carbon-theme='g100']` instead — see [Light/Dark Mode and System Preference](Light-Dark-Mode-and-System-Preference).

## Context

The SPAT design system needs per-tenant branding (custom colors, fonts) on top of Carbon v11 components. Two approaches exist for customizing Carbon's theme:

1. **Sass theme customization** — Override Carbon's Sass variables (`$cds-interactive`, `$cds-background`, etc.) at build time
2. **CSS custom property overrides** — Override Carbon's `--cds-*` custom properties at runtime

Requirements:

- Runtime switching between tenants without recompilation
- Per-tenant branding (primary color, fonts, content)
- Light/dark mode support
- Works with existing Carbon components (no fork)
- WCAG AA compliance for interactive colors

## Decision

Override Carbon v11 `--cds-*` custom properties at runtime using CSS custom property injection instead of Sass theme customization.

### Implementation

Three-layer cascade (last wins):

1. **Carbon v11 defaults** — `@carbon/react` package sets initial `--cds-*` values
2. **tokens.scss** — `:root, [data-theme='light']` and `[data-theme='dark']` override with OKLCH palette
3. **applyTheme.ts** — Inline `document.documentElement.style.setProperty()` has highest specificity, applies tenant primary color

```typescript
// frontend_old/src/tenant/applyTheme.ts
export function applyTenantTheme(theme: TenantTheme): void {
  const root = document.documentElement;
  
  root.style.setProperty('--cds-interactive', theme.primary);
  root.style.setProperty('--cds-focus', theme.primary);
  root.style.setProperty('--cds-highlight', theme.primary);
  root.style.setProperty('--cds-button-primary', theme.primary);
  root.style.setProperty('--cds-button-primary-active', darken(theme.primary, 0.15));
  root.style.setProperty('--cds-button-primary-hover', lighten(theme.primary, 0.1));
  root.style.setProperty('--cds-text-on-color', theme.primaryText);
  root.style.setProperty('--cds-border-interactive', theme.primary);
  root.style.setProperty('--cds-link-primary', theme.primary);
  root.style.setProperty('--cds-link-primary-hover', lighten(theme.primary, 0.15));
}
```

### Carbon Tokens Overridden

| Token | Purpose | Source |
|---|---|---|
| `--cds-interactive` | Interactive elements (buttons, links) | `theme.primary` |
| `--cds-focus` | Focus indicators | `theme.primary` |
| `--cds-highlight` | Highlight/background for selected items | `theme.primary` |
| `--cds-button-primary` | Primary button background | `theme.primary` |
| `--cds-button-primary-active` | Primary button active state | `darken(theme.primary, 0.15)` |
| `--cds-button-primary-hover` | Primary button hover state | `lighten(theme.primary, 0.1)` |
| `--cds-text-on-color` | Text on primary-colored backgrounds | `theme.primaryText` |
| `--cds-border-interactive` | Interactive borders | `theme.primary` |
| `--cds-link-primary` | Primary link color | `theme.primary` |
| `--cds-link-primary-hover` | Link hover color | `lighten(theme.primary, 0.15)` |

## Rationale

### 1. Runtime Switching Without Recompilation

Sass theme customization requires rebuilding the application for each tenant. CSS custom property overrides enable runtime switching — the same build serves all tenants. The application reads `tenants.json` at startup and applies the appropriate theme.

### 2. Works with Existing Carbon Components (No Fork)

Sass customization requires forking Carbon's Sass files and maintaining them across Carbon updates. CSS custom property overrides work with the existing `@carbon/react` package — no fork required. Carbon components read `--cds-*` tokens at render time, so overriding the tokens changes the component appearance.

### 3. Tenant-Specific via Inline Styles (Highest Specificity)

Inline `document.documentElement.style.setProperty()` has the highest CSS specificity, overriding both Carbon defaults and `tokens.scss` styles. This enables per-tenant branding without `!important` hacks.

### 4. Light/Dark Mode via [data-theme] Attribute

CSS custom properties support attribute selectors (`[data-theme='light']`, `[data-theme='dark']`), enabling light/dark mode without JavaScript state management. The `ThemeToggle` component sets `document.documentElement.dataset.theme`, which triggers CSS re-evaluation.

### 5. Cascade Order is Predictable

The three-layer cascade (Carbon → tokens.scss → applyTheme.ts) is predictable and maintainable. Each layer has a clear responsibility:

- **Carbon** — base defaults for all components
- **tokens.scss** — design system tokens (OKLCH palette, light/dark mode)
- **applyTheme.ts** — tenant-specific overrides (primary color, fonts)

## Consequences

### Positive

- Single build serves all tenants — no per-tenant compilation
- Works with existing Carbon components — no fork required
- Tenant colors override design system defaults by design
- Light/dark mode via CSS attribute selectors — no JavaScript state
- Cascade order is predictable and maintainable

### Negative

- Must maintain semantic → Carbon token mapping in `tokens.scss` — adding a new semantic token requires updating the mapping
- Tenant colors override design system defaults — if a tenant's primary color fails WCAG AA contrast, the application displays non-compliant colors
- Cascade order is critical — if `applyTheme.ts` runs before Carbon loads, the overrides are lost

### Neutral

- Inline styles from `applyTheme.ts` override `tokens.scss` without `!important`
- `tokens.scss` provides base defaults; tenant colors are applied on top
- Light/dark mode reverses the neutral palette mapping (0–50 for surfaces in light, 900–950 for surfaces in dark)

## Alternatives Considered

### Sass Theme Customization

Override Carbon's Sass variables at build time:

```scss
// BAD: Requires per-tenant build
$cds-interactive: #1192e6;
$cds-background: #f4f4f4;
@import '@carbon/react/scss/themes';
@import '@carbon/react/scss/components';
```

**Rejected:** Requires rebuilding the application for each tenant. Does not support runtime switching.

### CSS-in-JS Theme Provider

Use a CSS-in-JS library (styled-components, Emotion) with a theme provider:

```tsx
// BAD: Requires forking Carbon components
<ThemeProvider theme={tenantTheme}>
  <CarbonButton>Click me</CarbonButton>
</ThemeProvider>
```

**Rejected:** Requires forking Carbon components to use the theme provider. Adds runtime overhead for theme resolution.

### CSS Modules with Theme Variants

Create CSS module variants for each tenant:

```scss
// BAD: Combinatorial explosion
.button--acme { background: #1192e6; }
.button--northpac { background: #198038; }
```

**Rejected:** Combinatorial explosion of variants. Does not scale beyond 2–3 tenants.

## Implementation Details

### Cascade Order

```text
Carbon v11 defaults (@carbon/react package)
  ↓ overridden by
tokens.scss (:root, [data-theme='light'], [data-theme='dark'])
  ↓ overridden by
applyTheme.ts (document.documentElement.style.setProperty())
```

Inline styles have the highest specificity, so `applyTheme.ts` always wins. This enables per-tenant branding without `!important`.

### Favicon Update

`applyTheme.ts` also updates the browser tab favicon:

```typescript
const favicon = document.querySelector<HTMLLinkElement>('link[rel="icon"]');
if (favicon) {
  favicon.href = theme.faviconUrl;
}
```

### Font Injection

`applyTenantTypography()` injects a Google Fonts `<link>` tag and sets Carbon font-family tokens:

```typescript
root.style.setProperty('--cds-body-font-family', fontFamily);
root.style.setProperty('--cds-heading-font-family', fontFamily);
```

## Related

- [OKLCH Token System](OKLCH-Token-System) — OKLCH palette implementation
- [Per-Tenant Theming](Per-Tenant-Theming) — Full tenant resolution flow
- [applyTheme Module](applyTheme) — Runtime theme application API
- [Design System Overview](Design-System-Overview) — System boundary and data flow
