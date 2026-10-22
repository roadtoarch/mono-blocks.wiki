---
type: Architecture
title: Design System Overview
description: System boundary, data flow, key decisions, and file inventory for the OKLCH-based design system
last_updated: '2026-10-21'
---

# SPAT Design System Overview

The SPAT frontend implements a multi-tenant design system built on Carbon v11 with OKLCH color tokens, runtime theme switching, and per-tenant branding. This page documents the system boundary, data flow, key architectural decisions, and file inventory.

> **Where the code lives.** The runtime theming half of this system — `applyTheme.ts` and the `ThemeToggle` component — ships in the `frontend_old` app. The tracked `frontend/` app has no `tenant/` directory and no `ThemeToggle` component; it carries a different mechanism, a Carbon theme/skin store in `frontend/src/stores/theme.ts` exposed through `frontend/src/hooks/useTheme/`. The token layer (`frontend/src/styles/tokens.scss`) is the one file the two apps share.

## System Boundary

```text
┌─────────────────────────────────────────────────────────────────┐
│                        DESIGN.md (555 lines)                     │
│  YAML front matter: 44 color tokens, 9 typography tokens,       │
│  6 component specs, light/dark mode via [data-theme]            │
└────────────────────────────┬────────────────────────────────────┘
                             │ defines
                             ▼
┌─────────────────────────────────────────────────────────────────┐
│                   tokens.scss (624 lines)                        │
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

```text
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

See [ADR-003: Carbon Token Overrides](ADR-003-Carbon-Token-Overrides) for implementation details.

### Light/Dark Mode Architecture

Light mode: `:root, [data-theme='light']` maps neutral 0–50 for surfaces, 800–950 for text.  
Dark mode: `[data-theme='dark']` reverses the mapping (900–950 surfaces, 0–100 text).  
System preference: `@media (prefers-color-scheme: dark)` on `:root:not([data-theme='light'])` follows OS setting unless user explicitly chose a mode.  
Reduced motion: `@media (prefers-reduced-motion: reduce)` zeroes animation durations.

## File Inventory

| File | Lines | Purpose |
|---|---|---|
| `DESIGN.md` | 555 | Design system spec: 44 color tokens, 9 typography tokens, 6 component specs |
| `frontend/src/styles/tokens.scss` | 624 | OKLCH primitives → structural tokens → semantic Carbon mapping |
| `frontend_old/src/tenant/applyTheme.ts` | 110 | Runtime tenant theme application (10 `--cds-*` tokens + Google Fonts) |
| `frontend_old/src/components/ThemeToggle/index.tsx` | 92 | Light/dark toggle using `useSyncExternalStore`, persists to localStorage |
| `frontend_old/public/tenants.json` | 114 | Tenant configs: subdomain → theme, typography, content, features, layout |

## Component Integration

### ThemeToggle

Placed in `frontend_old/src/components/layouts/TopNavLayout.tsx` and `frontend_old/src/components/layouts/SideNavLayout.tsx` headers (within `HeaderGlobalBar`). Reads current theme from `document.documentElement.dataset.theme`, persists to `localStorage` key `"theme-preference"`. Uses Carbon `IconButton` with Sun/Moon icons. Prevents flash via inline `<script>` in `frontend_old/index.html` that restores theme before React mounts.

See [ThemeToggle Component](ThemeToggle) for full API.

### applyTheme

Called from `frontend_old/src/main.tsx` after tenant resolution, before React mount. Sets 10 Carbon tokens (`--cds-interactive`, `--cds-focus`, `--cds-highlight`, `--cds-button-primary`, `--cds-button-primary-active`, `--cds-button-primary-hover`, `--cds-text-on-color`, `--cds-border-interactive`, `--cds-link-primary`, `--cds-link-primary-hover`) and injects Google Fonts `<link>` tag.

See [applyTheme Module](applyTheme) for full API.

## Patterns

- [OKLCH Token System](OKLCH-Token-System) — Perceptually uniform color space with semantic mapping to Carbon
- [Per-Tenant Theming](Per-Tenant-Theming) — Subdomain-based resolution + runtime CSS custom property injection

## Decision Records

- [ADR-001: OKLCH Color Space](ADR-001-OKLCH-Color-Space) — Why OKLCH over HSL/RGB
- [ADR-003: Carbon Token Overrides](ADR-003-Carbon-Token-Overrides) — Runtime override strategy vs Sass customization

## Interactive Prototype (Removed)

An interactive HTML prototype used to demonstrate the design system:

- **Was located at**: `prototypes/design-system-prototype.html` (plus `prototypes/README.md` and the per-tenant mockups under `prototypes/acme-corp/` and `prototypes/northpac-moving-storage/`)
- **Features**:
  - Per-tenant color switching (ACME blue, NorthPac green)
  - Light/dark mode toggle
  - OKLCH color palette visualization (primary + neutral)
  - Typography showcase (9 semantic tokens)
  - Component demos (buttons, cards, inputs)
  - Spacing scale visualization

**The whole `prototypes/` tree was deleted from the repository** in commit
`56adb7a` ("chore: remove prototype explorations") — the prototypes were
superseded by the generic core work. The file is not in the tracked tree,
so the open command no longer resolves:

```bash
# no longer present in the repo
open prototypes/design-system-prototype.html
```

Recover it from history if you need it:

```bash
git show 56adb7a^:prototypes/design-system-prototype.html > prototypes/design-system-prototype.html
```
