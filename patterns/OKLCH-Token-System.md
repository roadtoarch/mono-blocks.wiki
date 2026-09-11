---
type: Pattern
title: OKLCH Token System
description: Perceptually uniform color space with semantic mapping to Carbon v11 custom properties
last_updated: '2026-09-04'
---

# OKLCH Token System

## Problem

Multi-tenant design systems need perceptually uniform color spaces with stable hue across lightness variations. HSL causes purple drift in gray ramps at certain lightness levels, making neutral palettes appear inconsistent. RGB lacks perceptual uniformity — equal numeric steps don't produce equal visual differences.

## Solution

Use OKLCH (Oklab Lightness, Chroma, Hue) for primitive color palettes, then map semantic tokens to Carbon v11 `--cds-*` custom properties. OKLCH provides:

- Stable hue across lightness (no purple shift in grays)
- Perceptual uniformity (equal visual difference between steps)
- Wide gamut support (Display P3)
- CSS Color Level 4 native support

## Canonical Example

### Primary Palette (Hue 250°)

```scss
:root {
  --color-primary-50: oklch(0.97 0.04 250);   // Lightest
  --color-primary-100: oklch(0.93 0.07 250);
  --color-primary-200: oklch(0.87 0.12 250);
  --color-primary-300: oklch(0.79 0.15 250);
  --color-primary-400: oklch(0.7 0.18 250);   // Dark mode interactive
  --color-primary-500: oklch(0.62 0.2 250);   // Light mode interactive (rejected — 3.45:1 contrast)
  --color-primary-600: oklch(0.53 0.2 250);   // Light mode interactive (chosen — 7.5:1 contrast)
  --color-primary-700: oklch(0.45 0.18 250);  // Hover
  --color-primary-800: oklch(0.36 0.14 250);  // Active
  --color-primary-900: oklch(0.28 0.1 250);
  --color-primary-950: oklch(0.2 0.06 250);   // Darkest
}
```

Primary.600 provides WCAG AA contrast (7.5:1) with white text. Primary.500 was rejected (3.45:1 contrast, below the 4.5:1 threshold for normal text).

### Neutral Palette (Hue 260° Blue-Gray)

```scss
:root {
  --color-neutral-50: oklch(0.985 0.002 260);  // Lightest surface
  --color-neutral-100: oklch(0.965 0.003 260);
  --color-neutral-200: oklch(0.925 0.005 260);
  --color-neutral-300: oklch(0.875 0.007 260);
  --color-neutral-400: oklch(0.71 0.01 260);
  --color-neutral-500: oklch(0.55 0.012 260);  // Mid gray
  --color-neutral-600: oklch(0.45 0.015 260);
  --color-neutral-700: oklch(0.37 0.018 260);
  --color-neutral-800: oklch(0.27 0.02 260);
  --color-neutral-900: oklch(0.21 0.022 260);
  --color-neutral-950: oklch(0.15 0.025 260);  // Darkest surface
}
```

Hue 260° (blue-gray) avoids the purple shift common in HSL gray ramps. Low chroma (0.002–0.025) keeps the palette neutral while maintaining hue stability.

### Semantic Mapping to Carbon

```scss
// Light mode
:root, [data-theme='light'] {
  --cds-background: var(--color-neutral-50);
  --cds-text-primary: var(--color-neutral-950);
  --cds-interactive: var(--color-primary-600);
  --cds-button-primary: var(--color-primary-600);
  --cds-border-strong-01: var(--color-neutral-500);
}

// Dark mode
[data-theme='dark'] {
  --cds-background: var(--color-neutral-950);
  --cds-text-primary: var(--color-neutral-50);
  --cds-interactive: var(--color-primary-600);
  --cds-button-primary: var(--color-primary-600);
  --cds-border-strong-01: var(--color-neutral-500);
}
```

Light mode uses neutral 0–50 for surfaces, 800–950 for text. Dark mode reverses the mapping (900–950 surfaces, 0–100 text). Interactive tokens stay on primary.600 in both modes; dark mode uses primary.400 for focus/links (brighter, L=0.70, for better visibility on dark backgrounds).

## Anti-Patterns

### HSL with Purple Drift

```scss
// BAD: HSL causes hue shift at certain lightness levels
--neutral-500: hsl(260, 5%, 50%);  // Appears purple at mid-lightness
--neutral-600: hsl(260, 5%, 40%);  // Hue shifts toward blue
```

OKLCH maintains hue 260° consistently across all lightness values.

### Hardcoded Hex Values

```scss
// BAD: No semantic meaning, hard to maintain
--cds-interactive: #0062cc;
--cds-button-primary: #0062cc;
```

Use semantic tokens (`--color-primary-600`) that map to primitives. This allows runtime theme switching and per-tenant overrides.

### !important Overrides

```scss
// BAD: Breaks cascade, hard to override
[data-theme='dark'] {
  --cds-background: #1a1a1a !important;
}
```

Use proper CSS cascade: Carbon defaults → tokens.scss → applyTheme.ts inline styles (highest specificity). Inline styles from `applyTheme.ts` override `tokens.scss` without `!important`.

## Light/Dark Mode Architecture

Light/dark mode uses the `data-theme` attribute on `<html>`:

```html
<html data-theme="light">  <!-- Light mode -->
<html data-theme="dark">   <!-- Dark mode -->
<html>                     <!-- Follows OS preference -->
```

CSS selectors:
- Light: `:root, [data-theme='light']`
- Dark: `[data-theme='dark']`
- System fallback: `@media (prefers-color-scheme: dark)` on `:root:not([data-theme='light'])`

The `:not([data-theme='light'])` guard prevents the OS preference from overriding an explicit user choice stored in localStorage.

## Extension Guide: Adding a New Token

1. **Add primitive to `tokens.scss`**:

```scss
:root {
  --color-accent-500: oklch(0.65 0.25 150);  // Green accent
}
```

2. **Add semantic mapping**:

```scss
:root, [data-theme='light'] {
  --cds-support-success: var(--color-accent-500);
}
```

3. **Update `DESIGN.md`** — add the token to the YAML front matter with its OKLCH value and semantic alias.

4. **Run quality gates** — `check-wikilinks.sh`, `doc-linter` FIX mode, `subeditor` pass.

## Migration Guide: HSL to OKLCH

Convert existing HSL values using the formula:

```
OKLCH(L, C, H) where:
  L = lightness (0–1, perceptually uniform)
  C = chroma (0–0.4, color intensity)
  H = hue (0–360°, stable across lightness)
```

Example: `hsl(250, 80%, 50%)` → `oklch(0.53 0.2 250)`

Use the better-colors skill (available in the project's skills directory) for conversion tools and gamut boundary checks.

## Related

- [ADR-001: OKLCH Color Space](ADR-001-OKLCH-Color-Space) — Full rationale for OKLCH over HSL/RGB
- [Per-Tenant Theming](Per-Tenant-Theming) — Runtime token overrides for tenant branding
- [Design System Overview](Design-System-Overview) — System boundary and data flow
