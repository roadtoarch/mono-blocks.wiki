---
type: Architecture
title: Design System Overview
description: System boundary, data flow, key decisions, and file inventory for the OKLCH-based design system
last_updated: '2026-09-04'
---

# SPAT Design System Overview

The SPAT frontend implements a multi-tenant design system built on Carbon v11 with OKLCH color tokens, runtime theme switching, and per-tenant branding. This page documents the system boundary, data flow, key architectural decisions, and file inventory.

## System Boundary

```
┌─────────────────────────────────────────────────────────────────┐
│                        DESIGN.md (555 lines)                     │
│  YAML front matter: 44 color tokens, 9 typography tokens,       │
│  6 component specs, light/dark mode via [data-theme]            │
└────────────────────────────┬────────────────────────────────────┘
                             │ defines
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                   tokens.scss (332 lines)                        │
│  Primitive OKLCH palettes → Structural tokens → Semantic        │
│  mapping to Carbon --cds-* custom properties                    │
│  Light/dark mode via [data-theme] attribute                     │
└────────────────────────────┬────────────────────────────────────┘
                             │ overridden by
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                 applyTheme.ts (110 lines)                        │
│  Runtime tenant theming: sets --cds-* tokens for primary        │
│  color, injects Google Fonts <link> tag                         │
└────────────────────────────┬────────────────────────────────────┘
                             │ consumed by
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Carbon v11 Components                         │
│  Button, Card, Header, Input, Modal, Sidebar                    │
│  Read --cds-* custom properties at render time                  │
└─────────────────────────────────────────────────────────────────┘
```

## Data Flow: Tenant Resolution to Render

```
URL: https://acme.example.com
  │
  ├─► window.location.hostname → extract subdomain "acme"
  │
  ├─► fetch('/tenants.json') → parse tenant config
  │
  ├─► resolveTenant() → TenantConfig
  │     {
  │       theme: { primary: "#1192e6", primaryText: "#ffffff", ... }
  │       typography: { fontFamily: "Inter" }
  │       content: { welcomeHeading, welcomeBody, footerText }
  │     }
  │
  ├─► applyTenantTheme(theme)
  │     document.documentElement.style.setProperty('--cds-interactive', '#1192e6')
  │     document.documentElement.style.setProperty('--cds-button-primary', '#1192e6')
  │     ... (9 Carbon tokens total)
  │
  ├─► applyTenantTypography(typography)
  │     document.documentElement.style.setProperty('--cds-body-font-family', 'Inter')
  │     inject <link rel="stylesheet" href="https://fonts.googleapis.com/css2?family=Inter...">
  │
  └─► React.mount(<App />)
        ├─ ThemeToggle reads document.documentElement.dataset.theme
        ├─ Carbon components read --cds-* tokens
        └─ Render with tenant-specific colors, fonts, content
```

## Cascade Order (Critical)

CSS custom properties resolve in this order (last wins):

1. **Carbon v11 defaults** — `@carbon/react` package sets initial `--cds-*` values
2. **tokens.scss** — `:root, [data-theme='light']` and `[data-theme='dark']` override with OKLCH palette
3. **applyTheme.ts** — Inline `document.documentElement.style.setProperty()` has highest specificity, applies tenant primary color

Tenant colors override design system defaults by design. The cascade ensures Carbon components receive the correct values without forking the library.

## Key Architectural Decisions

### OKLCH Color Space

Chosen over HSL for stable hue across lightness (no purple drift in grays), perceptual uniformity (equal visual difference between steps), and wide gamut support (Display P3). Primary palette uses hue 250° with 11 steps (50–950). Neutral palette uses hue 260° (blue-gray) to avoid the purple shift common in HSL ramps.

See [ADR-001: OKLCH Color Space](ADR-001-OKLCH-Color-Space) for full rationale.

### Carbon Token Override Strategy

Override Carbon `--cds-*` custom properties at runtime instead of Sass theme customization. Enables runtime switching without recompilation, works with existing Carbon components (no fork), and supports per-tenant branding via `applyTheme.ts` inline styles.

See [ADR-002: Carbon Token Overrides](ADR-002-Carbon-Token-Overrides) for implementation details.

### Light/Dark Mode Architecture

Light mode: `:root, [data-theme='light']` maps neutral 0–50 for surfaces, 800–950 for text.  
Dark mode: `[data-theme='dark']` reverses the mapping (900–950 surfaces, 0–100 text).  
System preference: `@media (prefers-color-scheme: dark)` on `:root:not([data-theme='light'])` follows OS setting unless user explicitly chose a mode.  
Reduced motion: `@media (prefers-reduced-motion: reduce)` zeroes animation durations.

## File Inventory

| File | Lines | Purpose |
|---|---|---|
| `DESIGN.md` | 555 | Design system spec: 44 color tokens, 9 typography tokens, 6 component specs |
| `frontend/src/styles/tokens.scss` | 332 | OKLCH primitives → structural tokens → semantic Carbon mapping |
| `frontend/src/tenant/applyTheme.ts` | 110 | Runtime tenant theme application (9 `--cds-*` tokens + Google Fonts) |
| `frontend/src/components/ThemeToggle.tsx` | 92 | Light/dark toggle using `useSyncExternalStore`, persists to localStorage |
| `frontend/public/tenants.json` | 57 | Tenant configs: subdomain → theme, typography, content, features, layout |

## Component Integration

### ThemeToggle

Placed in `TopNavLayout.tsx` and `SideNavLayout.tsx` headers (within `HeaderGlobalBar`). Reads current theme from `document.documentElement.dataset.theme`, persists to `localStorage` key `"theme-preference"`. Uses Carbon `IconButton` with Sun/Moon icons. Prevents flash via inline `<script>` in `index.html` that restores theme before React mounts.

See [ThemeToggle Component](ThemeToggle) for full API.

### applyTheme

Called from `main.tsx` after tenant resolution, before React mount. Sets 9 Carbon tokens (`--cds-interactive`, `--cds-focus`, `--cds-highlight`, `--cds-button-primary`, `--cds-button-primary-active`, `--cds-button-primary-hover`, `--cds-text-on-color`, `--cds-border-interactive`, `--cds-link-primary`) and injects Google Fonts `<link>` tag.

See [applyTheme Module](applyTheme) for full API.

## Patterns

- [OKLCH Token System](OKLCH-Token-System) — Perceptually uniform color space with semantic mapping to Carbon
- [Per-Tenant Theming](Per-Tenant-Theming) — Subdomain-based resolution + runtime CSS custom property injection

## Decision Records

- [ADR-001: OKLCH Color Space](ADR-001-OKLCH-Color-Space) — Why OKLCH over HSL/RGB
- [ADR-002: Carbon Token Overrides](ADR-002-Carbon-Token-Overrides) — Runtime override strategy vs Sass customization

## Interactive Prototype

An interactive HTML prototype demonstrating the design system is available at:
- **Location**: `prototypes/design-system-prototype.html`
- **Features**:
  - Per-tenant color switching (ACME blue, NorthPac green)
  - Light/dark mode toggle
  - OKLCH color palette visualization (primary + neutral)
  - Typography showcase (9 semantic tokens)
  - Component demos (buttons, cards, inputs)
  - Spacing scale visualization

Open in browser:
```bash
open prototypes/design-system-prototype.html
```

See `prototypes/README.md` for conventions when adding new prototypes.
