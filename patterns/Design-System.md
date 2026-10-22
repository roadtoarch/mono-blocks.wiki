---
type: Pattern
title: Design System
description: SPAT Multi-Tenant Design System with OKLCH tokens, typography, spacing, Carbon v11 integration
last_updated: '2026-10-21'
---

# Design System

The SPAT Multi-Tenant Design System provides a flexible, per-tenant theming layer on top of IBM Carbon v11. It supports runtime light/dark mode switching, per-tenant brand colors, curated typography, and semantic layout variants. All color tokens use OKLCH for perceptual uniformity and stable hue across lightness levels.

**Specification:** `DESIGN.md` at the repository root.

> **Where the code lives.** The runtime tenant half of this system — `resolveTenant()`, `applyTenantTheme()`, `applyTenantTypography()`, and the `tenants.json` manifest — ships in the `frontend_old` app (`frontend_old/src/tenant/applyTheme.ts`, `frontend_old/public/tenants.json`). The tracked `frontend/` app has no `tenant/` directory and no `ThemeToggle` component; its theme handling is a separate Carbon theme/skin store (`frontend/src/stores/theme.ts`, `frontend/src/hooks/useTheme/`) that persists `data-carbon-theme` and `data-mb-skin` on `<html>`. The token layer is the one thing both apps have: `frontend/src/styles/tokens.scss` in the tracked app is the evolved form of `frontend_old/src/styles/tokens.scss`, which is the original `DESIGN.md` v1.0.0 transcription. So the tenant-runtime paths below point at `frontend_old/`, while the two `frontend/src/styles/` paths point at the tracked app.

## Core Principles

1. **Per-tenant flexibility** — Each tenant defines their own primary color, logo, font family, and content without code changes.
2. **Perceptual color consistency** — All tokens use OKLCH for stable hue across lightness levels and predictable contrast.
3. **Carbon v11 integration** — Design tokens map to Carbon's `--cds-*` CSS custom properties at runtime via `applyTheme.ts`.
4. **Light/dark mode** — Automatic via `prefers-color-scheme` or manual toggle. Dark mode reverses the neutral palette mapping.
5. **Accessibility first** — All text/background pairs meet WCAG AA contrast (4.5:1 for normal text, 3:1 for large text).

## Colors

### Neutral Palette

The neutral palette uses OKLCH with a stable hue of 260° (blue-gray) to avoid the purple shift common in HSL ramps.

**Light mode:**

| Token | OKLCH Value | Usage |
|-------|-------------|-------|
| `background` | `oklch(0.985 0.002 260)` | Page background |
| `surface` | `oklch(0.965 0.003 260)` | Cards, panels, sidebar |
| `textPrimary` | `oklch(0.15 0.025 260)` | Body text, headings |
| `textSecondary` | `oklch(0.37 0.018 260)` | Labels, captions |
| `textDisabled` | `oklch(0.71 0.01 260)` | Disabled text |
| `borderSubtle` | `oklch(0.925 0.005 260)` | Card borders, dividers |
| `borderDefault` | `oklch(0.55 0.012 260)` | Input borders (WCAG 3:1 UI contrast) |
| `borderStrong` | `oklch(0.55 0.012 260)` | Focus rings, strong borders |

**Dark mode overrides:**

| Token | Dark OKLCH Value |
|-------|-----------------|
| `background` | `oklch(0.15 0.025 260)` |
| `surface` | `oklch(0.21 0.022 260)` |
| `textPrimary` | `oklch(0.985 0.002 260)` |
| `textSecondary` | `oklch(0.875 0.007 260)` |
| `borderSubtle` | `oklch(0.27 0.02 260)` |
| `borderDefault` | `oklch(0.37 0.018 260)` |

### Primary Palette

The primary palette drives interactive elements. Tenants override the base hue at runtime via `tenants.json`. Default base: `oklch(0.53 0.2 250)`.

| Token | OKLCH Value | Usage |
|-------|-------------|-------|
| `primary.50` | `oklch(0.97 0.04 250)` | Hover backgrounds, subtle fills |
| `primary.100` | `oklch(0.93 0.07 250)` | Selected row backgrounds |
| `primary.400` | `oklch(0.7 0.18 250)` | Dark mode interactive elements |
| `primary.500` | `oklch(0.62 0.2 250)` | Lighter decorative shade |
| `primary.600` | `oklch(0.53 0.2 250)` | Interactive elements (buttons, links) |
| `primary.700` | `oklch(0.45 0.18 250)` | Hover state |
| `primary.800` | `oklch(0.36 0.14 250)` | Active state |

### Support Colors

| Token | OKLCH Value | Hue | Usage |
|-------|-------------|-----|-------|
| `success` | `oklch(0.60 0.17 155)` | Green | Success states |
| `successBg` | `oklch(0.96 0.04 155)` | Green | Success banner backgrounds |
| `warning` | `oklch(0.75 0.16 80)` | Amber | Warning states |
| `warningBg` | `oklch(0.97 0.05 80)` | Amber | Warning banner backgrounds |
| `error` | `oklch(0.58 0.22 25)` | Red | Error states |
| `errorBg` | `oklch(0.96 0.03 25)` | Red | Error banner backgrounds |
| `info` | `oklch(0.60 0.15 230)` | Blue | Informational messages |
| `infoBg` | `oklch(0.96 0.03 230)` | Blue | Info banner backgrounds |

### Contrast Requirements

| Context | Minimum | Example |
|---------|---------|---------|
| Body text | 4.5:1 (WCAG AA) | `textPrimary` on `background` ≈ 16.5:1 |
| Large text (≥18px) | 3:1 | `textSecondary` on `background` ≈ 8.5:1 |
| UI components | 3:1 | `textInverse` on `interactive` ≈ 7.5:1 |

**Fixing contrast:** Adjust lightness (L) only. Chroma (C) has negligible effect on contrast.

## Typography

### Font Families

Tenants choose from a curated list of Google Fonts, loaded at runtime via `applyTenantTypography()`:

| Name | Character | Tenant Default |
|------|-----------|----------------|
| Inter | Clean, modern sans-serif | ACME Corp |
| Roboto | Neutral, highly legible | — |
| Open Sans | Friendly, humanist | — |
| Lato | Warm, rounded | — |
| Source Sans Pro | Corporate, readable | NorthPac Resources |
| Poppins | Geometric, friendly | — |

Fallback: `system-ui, -apple-system, sans-serif`.

Monospace: `IBM Plex Mono, ui-monospace, SFMono-Regular, Menlo, monospace`.

### Type Scale

| Token | Size | Line Height | Weight | Letter Spacing | Usage |
|-------|------|-------------|--------|----------------|-------|
| `caption` | 0.75rem (12px) | 1.5 | 400 | 0 | Helper text, timestamps |
| `label` | 0.875rem (14px) | 1.5 | 400 | 0 | Form labels, badges |
| `body` | 1rem (16px) | 1.5 | 400 | 0 | Default body text |
| `headingXs` | 1rem (16px) | 1.3 | 600 | -0.01em | Card titles |
| `headingSm` | 1.25rem (20px) | 1.3 | 600 | -0.01em | Subsection headings |
| `headingMd` | 1.5rem (24px) | 1.2 | 600 | -0.015em | Page section headings |
| `headingLg` | 2rem (32px) | 1.1 | 600 | -0.02em | Page titles |
| `headingXl` | 2.5rem (40px) | 1.1 | 600 | -0.02em | Hero headings |
| `mono` | 0.875rem (14px) | 1.5 | 400 | 0 | Code blocks, IDs |

**Rules:**

- Heading sizes descend with level — `headingLg` ≥ `headingMd` ≥ `headingSm` on any page.
- Line-heights are unitless — they scale with font size.
- Body text capped at ~60–75 characters per line via `max-width: 65ch`.

## Spacing

A 4px-based spacing scale:

| Token | Value | Usage |
|-------|-------|-------|
| `spacing.1` | 0.25rem (4px) | Icon padding, tight gaps |
| `spacing.2` | 0.5rem (8px) | Form field padding |
| `spacing.3` | 0.75rem (12px) | Button padding |
| `spacing.4` | 1rem (16px) | Standard gaps |
| `spacing.6` | 1.5rem (24px) | Card padding |
| `spacing.8` | 2rem (32px) | Modal padding |
| `spacing.12` | 3rem (48px) | Section breaks |
| `spacing.16` | 4rem (64px) | Hero spacing |

## Shapes (Border Radius)

Concentric border radius: `outerRadius = innerRadius + padding`.

| Token | Value | Usage |
|-------|-------|-------|
| `rounded.sm` | 0.125rem (2px) | Badges, tags |
| `rounded.md` | 0.25rem (4px) | Buttons, inputs |
| `rounded.lg` | 0.5rem (8px) | Cards, panels |
| `rounded.xl` | 0.75rem (12px) | Modals, large containers |
| `rounded.full` | 9999px | Pill buttons, avatars |

## Elevation and Shadows

**Light mode (3-layer):**

```css
box-shadow:
  0 1px 2px oklch(0 0 0 / 0.05),
  0 2px 4px oklch(0 0 0 / 0.05),
  0 4px 8px oklch(0 0 0 / 0.05);
```

**Dark mode (single-ring):**

```css
box-shadow: 0 0 0 1px oklch(1 0 0 / 0.1);
```

## Layout Variants

Tenants choose between two layout variants in `tenants.json`:

| Variant | Description | Best For |
|---------|-------------|----------|
| `top-nav` | Horizontal navigation in the header, full-width content | Apps with few navigation items |
| `side-nav` | Vertical sidebar (16rem wide, collapsible) with offset content | Dashboard-style layouts with many items |

### Responsive Breakpoints (Carbon v11)

| Name | Min Width | Usage |
|------|-----------|-------|
| `sm` | 320px | Mobile (portrait) |
| `md` | 672px | Mobile landscape, small tablets |
| `lg` | 1056px | Tablets, small laptops |
| `xlg` | 1312px | Laptops, desktops |
| `max` | 1584px | Large desktops |

## Component Specifications

| Component | Key Properties |
|-----------|---------------|
| **Button** | `background: interactive`, `height: 2.5rem`, `border-radius: md`, press feedback `scale(0.96)` |
| **Card** | `background: surface`, `border-radius: lg`, `padding: 6`, layered shadow |
| **Header** | `background: interactive`, `height: 3rem`, tenant logo replaces hardcoded prefix |
| **Input** | `background: background`, `border-radius: md`, `height: 2.5rem`, focus ring uses `interactive` |
| **Modal** | `background: surface`, `border-radius: xl`, `padding: 8`, elevated shadow |
| **Sidebar** | `background: surface`, `width: 16rem`, `padding: 4` |

## Per-Tenant Customization

### Tenant Manifest (`tenants.json`)

Each tenant entry defines: `subdomain`, `tenantId`, `displayName`, `keycloakClientId`, `theme` (primary color, header colors, logo, favicon), `typography` (font family), `content` (welcome heading, body, footer), `features` (feature flags), and `layout` (top-nav or side-nav).

### Runtime Application Flow

1. **Resolve** — `resolveTenant()` extracts subdomain from `window.location.hostname` and looks up the tenant in `tenants.json`.
2. **Theme** — `applyTenantTheme()` sets Carbon's `--cds-*` custom properties on `:root` from the tenant's primary color.
3. **Typography** — `applyTenantTypography()` sets font family variables and injects Google Fonts `<link>`.
4. **Color mode** — Light/dark mode via `[data-theme]` attribute or `prefers-color-scheme` media query.

## Do's and Don'ts

### Do's

- Use OKLCH for all color operations
- Map tokens to Carbon's `--cds-*` properties
- Test contrast in both light and dark mode
- Use `@use`/`@forward` in Sass (not `@import`)
- Use `color-mix()` in OKLCH space for hover/active states
- Apply concentric border radius
- Use layered shadows for depth

### Don'ts

- Don't use HSL for color ramps (hue drift)
- Don't hard-code hex values in components
- Don't animate `width`, `height`, `margin`, or `top/left`
- Don't use `transition: all`
- Don't use `!important` for Carbon overrides
- Don't use `@import` in Sass
- Don't use `font-feature-settings: "tnum" 1` — use `font-variant-numeric: tabular-nums`

## Source References

- `DESIGN.md` — full design system specification (YAML frontmatter + prose)
- `frontend/src/styles/tokens.scss` — the OKLCH token layer the specification compiles into
- `frontend/src/styles.scss` — the Sass entry point that loads Carbon first, then the tokens, then the app styles
- `prototypes/` — the interactive design-system prototype and the per-tenant mockups were deleted from the repository in commit `56adb7a` ("chore: remove prototype explorations"); see [Design System Overview](Design-System-Overview) for the recovery command
- [Per-Tenant Branding](Per-Tenant-Branding) — runtime theming solution
