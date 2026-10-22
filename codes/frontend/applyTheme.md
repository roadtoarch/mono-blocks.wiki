---
type: Code
title: applyTheme Module
description: Runtime tenant theme application that sets Carbon v11 custom properties and injects Google Fonts
last_updated: '2026-10-21'
---

# applyTheme Module

Runtime tenant theme application. Sets Carbon v11 `--cds-*` custom properties and injects Google Fonts `<link>` tags based on tenant configuration. Called from `main.tsx` after tenant resolution, before React mount.

> **Where this module lives.** `applyTheme.ts` ships in the **`frontend_old`** app, at `frontend_old/src/tenant/applyTheme.ts` (110 lines). The tracked `frontend/` app has **no** `tenant/` directory and no runtime tenant override at all — it uses a Carbon theme/skin store in `frontend/src/stores/theme.ts` exposed through the `frontend/src/hooks/useTheme/` hook, with its token layer in `frontend/src/styles/tokens.scss`. This page documents the `frontend_old` module; the tenant-resolution flow around it is in [Per-Tenant Theming](Per-Tenant-Theming).

## Public Interface

```typescript
export function applyTenantTheme(theme: TenantTheme): void
export function applyTenantTypography(typography: TenantTypography | undefined): void
export const CURATED_FONT_FAMILIES: readonly string[]
```

## Dependencies

| Dependency | Purpose |
|---|---|
| `TenantTheme`, `TenantTypography` types | Type-safe tenant configuration |
| Carbon `--cds-*` tokens | Runtime CSS custom property overrides |
| Google Fonts CDN | Dynamic font loading |

## applyTenantTheme

Sets 10 Carbon custom properties on `document.documentElement` based on the tenant's primary color.

### Signature

```typescript
export function applyTenantTheme(theme: TenantTheme): void
```

### Parameters

| Parameter | Type | Description |
|---|---|---|
| `theme` | `TenantTheme` | Tenant theme configuration from `frontend_old/public/tenants.json` |

### TenantTheme Type

```typescript
interface TenantTheme {
  primary: string;          // Hex color, e.g., "#1192e6"
  primaryText: string;      // Hex color for text on primary, e.g., "#ffffff"
  headerBackground: string; // Hex color for header background
  headerText: string;       // Hex color for header text
  logoUrl: string;          // Path to tenant logo
  faviconUrl: string;       // Path to tenant favicon
}
```

### Carbon Tokens Set

```typescript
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
```

The `darken()` and `lighten()` helper functions adjust the primary color for hover/active states:

```typescript
function darken(hex: string, amount: number): string {
  const [r, g, b] = hexToRgb(hex);
  return rgbToHex(r * (1 - amount), g * (1 - amount), b * (1 - amount));
}

function lighten(hex: string, amount: number): string {
  const [r, g, b] = hexToRgb(hex);
  return rgbToHex(r + (255 - r) * amount, g + (255 - g) * amount, b + (255 - b) * amount);
}
```

### Favicon Update

```typescript
const favicon = document.querySelector<HTMLLinkElement>('link[rel="icon"]');
if (favicon) {
  favicon.href = theme.faviconUrl;
}
```

Updates the browser tab favicon to the tenant's branded icon.

## applyTenantTypography

Sets Carbon font-family tokens and injects a Google Fonts `<link>` tag.

### Signature

```typescript
export function applyTenantTypography(typography: TenantTypography | undefined): void
```

### Parameters

| Parameter | Type | Description |
|---|---|---|
| `typography` | `TenantTypography \| undefined` | Tenant typography configuration |

### TenantTypography Type

```typescript
interface TenantTypography {
  fontFamily: string; // Must be in CURATED_FONT_FAMILIES
}
```

### Curated Font List

```typescript
export const CURATED_FONT_FAMILIES: readonly string[] = [
  'Inter',
  'Roboto',
  'Open Sans',
  'Lato',
  'Source Sans Pro',
  'Poppins',
] as const;
```

Fonts not in this list are rejected (Carbon defaults are used). This prevents arbitrary font injection and ensures consistent performance.

### Carbon Tokens Set

```typescript
root.style.setProperty('--cds-body-font-family', fontFamily);
root.style.setProperty('--cds-heading-font-family', fontFamily);
```

### Google Fonts Injection

```typescript
function injectGoogleFontLink(fontFamily: string): void {
  const existing = document.getElementById('tenant-google-font');
  const href = buildGoogleFontsUrl(fontFamily);

  if (existing instanceof HTMLLinkElement) {
    if (existing.href !== href) {
      existing.href = href;
    }
    return;
  }

  const link = document.createElement('link');
  link.id = 'tenant-google-font';
  link.rel = 'stylesheet';
  link.href = href;
  document.head.appendChild(link);
}

function buildGoogleFontsUrl(fontFamily: string): string {
  const familyParam = encodeURIComponent(fontFamily).replace(/%20/g, '+');
  return `https://fonts.googleapis.com/css2?family=${familyParam}:wght@400;600;700&display=swap`;
}
```

The `display=swap` parameter prevents flash of unstyled text (FOUT) by showing fallback fonts while the custom font loads.

If a `<link>` tag with id `"tenant-google-font"` already exists, its `href` is updated instead of creating a duplicate.

## Integration

Called from `frontend_old/src/main.tsx` after tenant resolution, before React mount:

```typescript
// frontend_old/src/main.tsx
import { applyTenantTheme, applyTenantTypography } from './tenant/applyTheme';

async function bootstrap() {
  const hostname = window.location.hostname;
  const subdomain = hostname.split('.')[0];
  
  const response = await fetch('/tenants.json');
  const { tenants, default: defaultTenant } = await response.json();
  const tenant = tenants.find(t => t.subdomain === subdomain) 
    ?? tenants.find(t => t.subdomain === defaultTenant);
  
  // Apply tenant theme and typography before React mount
  applyTenantTheme(tenant.theme);
  applyTenantTypography(tenant.typography);
  
  ReactDOM.createRoot(document.getElementById('root')!).render(
    <TenantProvider tenant={tenant}>
      <App />
    </TenantProvider>
  );
}

bootstrap();
```

## Cascade Order

CSS custom properties resolve in this order (last wins):

1. **Carbon v11 defaults** — `@carbon/react` package sets initial `--cds-*` values
2. **`frontend_old/src/styles/tokens.scss`** — `:root, [data-theme='light']` and `[data-theme='dark']` override with the OKLCH palette
3. **applyTheme.ts** — Inline `document.documentElement.style.setProperty()` has highest specificity

Inline styles from `applyTheme.ts` override `tokens.scss` without `!important`. This enables per-tenant branding while maintaining the design system's light/dark mode support.

## Constraints

- **Font must be in curated list** — `CURATED_FONT_FAMILIES` prevents arbitrary font injection. To add a new font, update the list and test performance impact.
- **theme.primary must be hex** — `darken()` and `lighten()` functions expect hex colors (e.g., `"#1192e6"`). OKLCH or RGB values are not supported.
- **Called before React mount** — `applyTenantTheme()` and `applyTenantTypography()` must run before `ReactDOM.createRoot().render()` to prevent flash of default theme.
- **Google Fonts CDN required** — `applyTenantTypography()` loads fonts from `https://fonts.googleapis.com/`. If the CDN is blocked (corporate firewalls, ad blockers), the font will not load and Carbon defaults are used.

## Related

- [Per-Tenant Theming](Per-Tenant-Theming) — Full tenant resolution flow
- [ThemeToggle Component](ThemeToggle) — Light/dark mode toggle
- [Design System Overview](Design-System-Overview) — System boundary and data flow
