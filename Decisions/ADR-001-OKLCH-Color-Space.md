---
type: ADR
title: 'ADR-001: OKLCH Color Space'
description: Chose OKLCH over HSL/RGB for perceptual uniformity, stable hue, and wide gamut support
last_updated: '2026-10-21'
---

# ADR-001: OKLCH Color Space

## Status

Accepted. Implemented in `frontend/src/styles/tokens.scss` (332 lines) and validated against `DESIGN.md` (555 lines). Build passes (`yarn build` ✅), lint passes (`yarn lint` ✅).

## Context

The SPAT design system needed a color space for primitive palettes (primary, neutral) that would be mapped to Carbon v11 semantic tokens. Requirements:

- Perceptual uniformity — equal numeric steps produce equal visual differences
- Stable hue across lightness — no purple drift in gray ramps at certain lightness levels
- Wide gamut support — Display P3 monitors should render colors accurately
- CSS native support — no JavaScript conversion at runtime
- WCAG AA compliance — interactive colors must provide 4.5:1 contrast ratio with white text

## Decision

Use OKLCH (Oklab Lightness, Chroma, Hue) for primitive color palettes instead of HSL or RGB.

### OKLCH Parameters

```
oklch(L C H)
  L = Lightness (0–1, perceptually uniform)
  C = Chroma (0–0.4, color intensity)
  H = Hue (0–360°, stable across lightness)
```

### Primary Palette (Hue 250°)

```scss
--color-primary-50: oklch(0.97 0.04 250);
--color-primary-100: oklch(0.93 0.07 250);
--color-primary-200: oklch(0.87 0.12 250);
--color-primary-300: oklch(0.79 0.15 250);
--color-primary-400: oklch(0.7 0.18 250);
--color-primary-500: oklch(0.62 0.2 250);
--color-primary-600: oklch(0.53 0.2 250);  // base interactive
--color-primary-700: oklch(0.45 0.18 250); // hover
--color-primary-800: oklch(0.36 0.14 250); // active
--color-primary-900: oklch(0.28 0.1 250);
--color-primary-950: oklch(0.2 0.06 250);
```

### Neutral Palette (Hue 260° Blue-Gray)

```scss
--color-neutral-50: oklch(0.985 0.002 260);
--color-neutral-100: oklch(0.965 0.003 260);
--color-neutral-200: oklch(0.925 0.005 260);
--color-neutral-300: oklch(0.875 0.007 260);
--color-neutral-400: oklch(0.71 0.01 260);
--color-neutral-500: oklch(0.55 0.012 260);
--color-neutral-600: oklch(0.45 0.015 260);
--color-neutral-700: oklch(0.37 0.018 260);
--color-neutral-800: oklch(0.27 0.02 260);
--color-neutral-900: oklch(0.21 0.022 260);
--color-neutral-950: oklch(0.15 0.025 260);
```

## Rationale

### 1. Stable Hue Across Lightness

HSL causes hue shift at certain lightness levels. A gray defined as `hsl(260, 5%, 50%)` appears purple at mid-lightness but shifts toward blue at darker lightness values. OKLCH maintains hue 260° consistently across all lightness values (L=0.15 to L=0.985).

### 2. Perceptual Uniformity

In HSL, equal numeric steps in lightness (e.g., 10% increments) don't produce equal visual differences. A step from 90% to 80% lightness looks different from a step from 50% to 40%. OKLCH's L parameter is perceptually uniform — equal numeric steps produce equal visual differences.

### 3. Wide Gamut Support

OKLCH supports Display P3 and other wide-gamut color spaces natively. Colors that fall outside sRGB gamut are still representable. HSL and RGB are tied to sRGB and cannot express wide-gamut colors.

### 4. CSS Color Level 4 Native Support

OKLCH is part of CSS Color Level 4, supported natively in modern browsers:

- Chrome 111+ (March 2023)
- Firefox 113+ (May 2023)
- Safari 15.4+ (March 2022)

No JavaScript conversion required at runtime.

### 5. WCAG AA Compliance

Primary.600 (`oklch(0.53 0.2 250)`) provides 7.5:1 contrast ratio with white text (`oklch(0.985 0.002 260)`), exceeding the WCAG AA threshold of 4.5:1 for normal text.

Primary.500 (`oklch(0.62 0.2 250)`) was initially considered for interactive elements but provides only 3.45:1 contrast, below the WCAG AA threshold. Primary.600 was chosen as the base interactive color.

## Consequences

### Positive

- Consistent hue across all lightness values — no purple drift in grays
- Predictable visual differences between palette steps
- Future-proof for wide-gamut displays
- Native CSS support — no runtime conversion

### Negative

- Requires modern browsers (Chrome 111+, Firefox 113+, Safari 15.4+)
- `color-mix()` needed for hover/active shades (supported in Chrome 111+, Firefox 113+, Safari 16.2+)
- Fallback to hex values needed for older browsers (not implemented — target audience uses modern browsers)

### Neutral

- Design system uses 11-step palettes (50–950) for both primary and neutral
- Semantic tokens map OKLCH primitives to Carbon `--cds-*` custom properties
- Light/dark mode reverses the neutral palette mapping (0–50 for surfaces in light, 900–950 for surfaces in dark)

## Migration from HSL

Convert existing HSL values using the formula:

```
HSL(h, s%, l%) → OKLCH(L, C, H)
```

Use the better-colors skill (available in the project's skills directory) for conversion tools and gamut boundary checks. Example:

```
hsl(250, 80%, 50%) → oklch(0.53 0.2 250)
```

## Related

- [OKLCH Token System](OKLCH-Token-System) — Implementation details and extension guide
- [ADR-003: Carbon Token Overrides](ADR-003-Carbon-Token-Overrides) — How OKLCH primitives map to Carbon tokens
- [Design System Overview](Design-System-Overview) — System boundary and data flow
