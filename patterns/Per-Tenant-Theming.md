---
type: Pattern
title: Per-Tenant Theming
description: Subdomain-based tenant resolution and runtime CSS custom property injection for multi-tenant branding
last_updated: '2026-09-04'
---

# Per-Tenant Theming

## Problem

Multi-tenant SaaS applications need branded experiences per tenant: custom colors, fonts, content, and layouts. Hardcoding branding in components makes it impossible to support multiple tenants from a single codebase. Static OIDC configuration prevents runtime tenant resolution.

## Solution

Subdomain-based tenant resolution + runtime CSS custom property injection:

1. Extract subdomain from `window.location.hostname` (e.g., `acme.example.com` → `"acme"`)
2. Fetch `/tenants.json` → parse tenant config
3. Call `applyTenantTheme(theme)` → set 9 Carbon `--cds-*` tokens via inline styles
4. Call `applyTenantTypography(typography)` → set font-family + inject Google Fonts `<link>` tag
5. React mounts with tenant context

## Canonical Example

### Tenant Configuration

```json
// frontend/public/tenants.json
{
  "tenants": [
    {
      "subdomain": "acme",
      "tenantId": "1",
      "displayName": "ACME Corp",
      "keycloakClientId": "acme-app",
      "theme": {
        "primary": "#1192e6",
        "primaryText": "#ffffff",
        "headerBackground": "#1192e6",
        "headerText": "#ffffff",
        "logoUrl": "/tenants/acme/logo.svg",
        "faviconUrl": "/tenants/acme/favicon.ico"
      },
      "typography": {
        "fontFamily": "Inter"
      },
      "content": {
        "welcomeHeading": "Welcome to ACME Corp",
        "welcomeBody": "Your partner in explosives management.",
        "footerText": "© ACME Corp"
      },
      "features": {
        "userManagement": true
      },
      "layout": "top-nav"
    }
  ]
}
```

### Resolution Flow

```typescript
// frontend/src/main.tsx
import { applyTenantTheme, applyTenantTypography } from './tenant/applyTheme';

async function bootstrap() {
  // 1. Extract subdomain
  const hostname = window.location.hostname; // "acme.example.com"
  const subdomain = hostname.split('.')[0];  // "acme"
  
  // 2. Fetch tenant config
  const response = await fetch('/tenants.json');
  const { tenants, default: defaultTenant } = await response.json();
  const tenant = tenants.find(t => t.subdomain === subdomain) 
    ?? tenants.find(t => t.subdomain === defaultTenant);
  
  // 3. Apply theme (sets --cds-* tokens)
  applyTenantTheme(tenant.theme);
  
  // 4. Apply typography (sets font-family + injects Google Fonts)
  applyTenantTypography(tenant.typography);
  
  // 5. Mount React
  ReactDOM.createRoot(document.getElementById('root')!).render(
    <TenantProvider tenant={tenant}>
      <App />
    </TenantProvider>
  );
}

bootstrap();
```

### Runtime Token Application

```typescript
// frontend/src/tenant/applyTheme.ts
export function applyTenantTheme(theme: TenantTheme): void {
  const root = document.documentElement;
  
  // Set 9 Carbon tokens
  root.style.setProperty('--cds-interactive', theme.primary);
  root.style.setProperty('--cds-focus', theme.primary);
  root.style.setProperty('--cds-highlight', theme.primary);
  root.style.setProperty('--cds-button-primary', theme.primary);
  root.style.setProperty('--cds-button-primary-active', darken(theme.primary, 0.15));
  root.style.setProperty('--cds-button-primary-hover', lighten(theme.primary, 0.1));
  root.style.setProperty('--cds-text-on-color', theme.primaryText);
  root.style.setProperty('--cds-border-interactive', theme.primary);
  root.style.setProperty('--cds-link-primary', theme.primary);
  
  // Update favicon
  const favicon = document.querySelector<HTMLLinkElement>('link[rel="icon"]');
  if (favicon) {
    favicon.href = theme.faviconUrl;
  }
}
```

Inline `style.setProperty()` has the highest CSS specificity, overriding `tokens.scss` defaults and Carbon v11 package defaults. This enables per-tenant branding without forking Carbon.

### Typography Injection

```typescript
// frontend/src/tenant/applyTheme.ts
export function applyTenantTypography(typography: TenantTypography | undefined): void {
  if (!typography) return;
  
  const { fontFamily } = typography;
  if (!CURATED_FONT_FAMILIES.includes(fontFamily)) return;
  
  const root = document.documentElement;
  root.style.setProperty('--cds-body-font-family', fontFamily);
  root.style.setProperty('--cds-heading-font-family', fontFamily);
  
  injectGoogleFontLink(fontFamily);
}

function injectGoogleFontLink(fontFamily: string): void {
  const existing = document.getElementById('tenant-google-font');
  const href = `https://fonts.googleapis.com/css2?family=${encodeURIComponent(fontFamily).replace(/%20/g, '+')}:wght@400;600;700&display=swap`;
  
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
```

The `CURATED_FONT_FAMILIES` list (Inter, Roboto, Open Sans, Lato, Source Sans Pro, Poppins) prevents arbitrary font injection. Google Fonts are loaded with `display=swap` to prevent flash of unstyled text (FOUT).

## Anti-Patterns

### Hardcoded Branding

```tsx
// BAD: Cannot support multiple tenants
function Header() {
  return <header style={{ backgroundColor: '#1192e6' }}>ACME Corp</header>;
}
```

Use Carbon components that read `--cds-*` tokens. Apply tenant theme at bootstrap, not in components.

### Static OIDC Configuration

```typescript
// BAD: Cannot switch tenants at runtime
const keycloak = new Keycloak({
  url: 'https://auth.example.com',
  realm: 'acme',
  clientId: 'acme-app'
});
```

Resolve `keycloakClientId` from `tenants.json` after subdomain extraction. Pass the resolved config to the Keycloak constructor.

### Default Theme Fallback

```typescript
// BAD: Shows wrong branding if tenant resolution fails
const tenant = tenants.find(t => t.subdomain === subdomain) || tenants[0];
```

Use a named `default` tenant in `tenants.json`. Log a warning when falling back. Never silently show the wrong tenant's branding.

## Extension Guide: Adding a New Tenant

1. **Add tenant config to `tenants.json`**:

```json
{
  "subdomain": "newtenant",
  "tenantId": "3",
  "displayName": "New Tenant Inc",
  "keycloakClientId": "newtenant-app",
  "theme": {
    "primary": "#ff6600",
    "primaryText": "#ffffff",
    "headerBackground": "#ff6600",
    "headerText": "#ffffff",
    "logoUrl": "/tenants/newtenant/logo.svg",
    "faviconUrl": "/tenants/newtenant/favicon.ico"
  },
  "typography": {
    "fontFamily": "Roboto"
  },
  "content": {
    "welcomeHeading": "Welcome to New Tenant Inc",
    "welcomeBody": "Your custom welcome message.",
    "footerText": "© New Tenant Inc"
  },
  "features": {
    "userManagement": false
  },
  "layout": "side-nav"
}
```

2. **Create tenant assets** — place logo and favicon in `frontend/public/tenants/newtenant/`.

3. **Configure DNS** — point `newtenant.example.com` to the application host.

4. **Configure Keycloak** — create a new client `newtenant-app` in the Keycloak realm.

5. **Test** — visit `https://newtenant.example.com` and verify branding, fonts, and OIDC flow.

Contact the development team for a step-by-step checklist when adding a new tenant.

## Cascade Order

CSS custom properties resolve in this order (last wins):

1. **Carbon v11 defaults** — `@carbon/react` package sets initial `--cds-*` values
2. **tokens.scss** — `:root, [data-theme='light']` and `[data-theme='dark']` override with OKLCH palette
3. **applyTheme.ts** — Inline `document.documentElement.style.setProperty()` has highest specificity, applies tenant primary color

Tenant colors override design system defaults by design. The cascade ensures Carbon components receive the correct values without forking the library.

## Related

- [applyTheme Module](applyTheme) — Full API for runtime theme application
- [OKLCH Token System](OKLCH-Token-System) — Perceptually uniform color space with semantic mapping
- [Design System Overview](Design-System-Overview) — System boundary and data flow
