---
type: Pattern
title: Per-Tenant Branding
description: Subdomain-based tenant resolution, Keycloak multi-client, dynamic OIDC, runtime CSS theming
last_updated: '2026-10-21'
---

# Per-Tenant Branding

This page documents the solution for end-to-end per-tenant identity: Keycloak login pages, frontend subdomain routing, runtime theming, and backend tenant validation. The solution brief is at `docs/solution-per-tenant-branding.md`.

**Status:** Proposed

> **Where the code lives.** The tenant module — resolution, theme application, OIDC factory, and the branded shells — ships in the `frontend_old` app, not in the tracked `frontend/` app. `frontend/src/` has no `tenant/`, no `auth/`, and no `ThemeToggle` component. Every file path below therefore points at `frontend_old/`, which is where the implementation and the reference `AppShell` live.

## Problem

The SPAT platform serves multiple tenants (forestry companies) on a single deployment. Today, all tenants share:

- One Keycloak client (`frontend-app`) with a generic login page
- One frontend URL (`localhost:5173`) regardless of tenant
- One Carbon v11 theme (default BCGov styling)

Each tenant should feel like they have their own branded experience:

1. **Login page** — tenant logo, tenant color scheme, tenant name
2. **App shell** — tenant-specific primary color, logo in header
3. **URL** — `<tenant>.localhost:5173` (subdomain-per-tenant)

## Solution Overview

```mermaid
graph TB
    subgraph "acme.localhost:5173"
        FE1["Frontend SPA<br/>tenant=acme<br/>client=frontend-acme"]
    end
    subgraph "northpac.localhost:5173"
        FE2["Frontend SPA<br/>tenant=northpac<br/>client=frontend-npac"]
    end
    KC["Keycloak<br/>2 clients: frontend-acme, frontend-npac<br/>Each with its own login theme"]

    FE1 --> KC
    FE2 --> KC
```

## Implementation Phases

### Phase 1 — Tenant Resolution Strategy

**Approach:** Subdomain-based tenant resolution at the frontend edge.

| Subdomain | tenant_id | tenant_slug | Keycloak client |
|-----------|-----------|-------------|-----------------|
| `acme.localhost:5173` | 1 | acme | `frontend-acme` |
| `northpac.localhost:5173` | 2 | northpac | `frontend-northpac` |

**Resolution flow:**

```text
URL → window.location.hostname
    → extract subdomain ("acme")
    → fetch /tenants.json (static manifest)
    → resolve { tenant_id, client_id, theme }
    → configure OIDC dynamically
```

**Files to create:**

| File | Purpose |
|------|---------|
| `frontend_old/public/tenants.json` | Static tenant manifest |
| `frontend_old/src/tenant/resolveTenant.ts` | Subdomain → tenant config lookup |

**`tenants.json` structure:**

```json
{
  "acme": {
    "tenant_id": 1,
    "display_name": "Acme Forestry",
    "keycloak_client_id": "frontend-acme",
    "theme": {
      "primary_color": "#1B6B93",
      "logo_url": "/tenants/acme/logo.svg"
    }
  },
  "northpac": {
    "tenant_id": 2,
    "display_name": "NorthPacific Timber",
    "keycloak_client_id": "frontend-northpac",
    "theme": {
      "primary_color": "#4A7C59",
      "logo_url": "/tenants/northpac/logo.svg"
    }
  }
}
```

**Vite config change:** `server.allowedHosts: ['.localhost']` in `frontend_old/vite.config.ts` allows wildcard subdomain resolution in development. Already shipped.

### Phase 2 — Keycloak Multi-Client Setup

One Keycloak client per tenant. Each client has its own login theme.

**Realm changes:** Each client gets a `login_theme` attribute pointing to a custom Keycloak theme under `keycloak/themes/<tenant>/`.

**Keycloak theme structure per tenant:**

```text
keycloak/themes/acme/
├── theme.properties
├── login/
│   ├── theme.properties        # parent=base, import=common
│   ├── login.ftl               # override header/logo
│   └── resources/
│       ├── css/login.css       # tenant-specific colors
│       └── img/logo.svg        # tenant logo
└── common/
    └── resources/              # shared assets (optional)
```

**Recommendation:** Start with the full FreeMarker theme approach (3 files per tenant) for maximum control. The theme structure is small and copy-pasteable. Keycloak 26+ also supports `kcLogoId` and custom CSS properties via client attributes as a simpler alternative.

### Phase 3 — Dynamic OIDC Configuration

Move from a static `oidcConfig.ts` to a factory function that takes the resolved tenant:

```ts
export function createOidcConfig(tenant: TenantConfig): AuthConfig {
  return {
    authority: `${KEYCLOAK_URL}/realms/forest`,
    client_id: tenant.keycloak_client_id,
    redirect_uri: window.location.origin,
    post_logout_redirect_uri: window.location.origin,
  };
}
```

`frontend_old/src/main.tsx` resolves the tenant before creating the OIDC provider and passes it to the provider tree:

```ts
// frontend_old/src/main.tsx
const tenant = await resolveTenant();
applyTenantTheme(tenant.theme);
applyTenantTypography(tenant.typography);

const { authProviderProps, userManager } = createOidcConfig(tenant);
// ... mount <TenantProvider value={tenant}><AuthProvider ...>...</AuthProvider></TenantProvider>
```

### Phase 4 — Carbon v11 Runtime Theming

Carbon v11 uses CSS custom properties (`--cds-*`). Override them at runtime per tenant:

```ts
export function applyTheme(theme: TenantTheme): void {
  const root = document.documentElement;
  root.style.setProperty('--cds-interactive-01', theme.primary_color);
  root.style.setProperty('--cds-interactive-02', theme.primary_color);
  root.style.setProperty('--cds-focus', theme.primary_color);
  root.style.setProperty('--cds-link-01', theme.primary_color);
}
```

The tenant logo replaces the hardcoded "BCGov" prefix in `AppShell.tsx`.

For deeper customization (border-radius, font, spacing per tenant), Carbon's `<Theme>` component with a custom theme object is available but requires more work. **Recommendation:** Start with CSS custom property overrides; graduate to `<Theme>` only if needed.

### Phase 5 — Backend Tenant Validation

The backend validates that the JWT's `tenant_id` claim matches the client that issued it. Keycloak uses a hardcoded `tenant_id` claim per client via an `oidc-hardcoded-claim-mapper` protocol mapper:

```json
{
  "protocolMappers": [{
    "name": "tenant-id",
    "protocol": "openid-connect",
    "protocolMapper": "oidc-hardcoded-claim-mapper",
    "config": {
      "claim.name": "tenant_id",
      "claim.value": "1",
      "id.token.claim": "true",
      "access.token.claim": "true"
    }
  }]
}
```

This ensures the **client** determines which `tenant_id` is in the token, even if a user belongs to multiple tenants.

## Implementation Sequence

```text
Phase 1: Tenant resolution (frontend)     ← no infra changes
    │
    ├── Phase 2: Keycloak multi-client    ← realm.json + themes
    │
    ├── Phase 3: Dynamic OIDC config      ← connects Phase 1 + 2
    │
    ├── Phase 4: Carbon runtime theming   ← CSS override approach
    │
    └── Phase 5: Backend validation       ← protocol mapper + claim check
```

- **Phase 1** can be developed and tested independently.
- **Phase 2+3** unlock the per-tenant login experience.
- **Phase 4** makes the post-login app feel tenant-specific.
- **Phase 5** is a security hardening step.

## File Inventory

### New Files

| File | Purpose |
|------|---------|
| `frontend_old/public/tenants.json` | Tenant manifest (slug → config) |
| `frontend_old/src/tenant/resolveTenant.ts` | Subdomain → tenant resolution |
| `frontend_old/src/tenant/applyTheme.ts` | Runtime CSS custom property injection |
| `frontend_old/public/tenants/<slug>/logo.svg` | Per-tenant logo assets |
| `keycloak/themes/<tenant>/` | Per-tenant Keycloak login themes |

### Modified Files

| File | Change |
|------|--------|
| `frontend_old/src/auth/oidcConfig.ts` | Static config → `createOidcConfig(tenant)` factory (the deprecated `oidcConfig` export already delegates to `createOidcConfig` with a fallback tenant) |
| `frontend_old/src/main.tsx` | Resolve tenant before creating the OIDC provider; apply theme and typography; mount `TenantProvider` |
| `frontend_old/src/components/layouts/AppShellRouter.tsx` | Picks `TopNavLayout` or `SideNavLayout` from the tenant's `layout` setting — the branded shell entry point (there is no `App.tsx` in either app) |
| `frontend_old/src/components/AppShell.tsx` | Deprecated re-export of `layouts/AppShellRouter`; replace hardcoded branding with the tenant display name + logo in the layouts it re-exports |
| `frontend_old/vite.config.ts` | Add `server.allowedHosts: ['.localhost']` (already shipped) |
| `keycloak/import/realm-forest.json` | Add per-tenant clients + protocol mappers |
| `docker-compose.yml` | Mount `keycloak/themes/` into Keycloak container |

## Risks and Mitigations

| Risk | Mitigation |
|------|-----------|
| Wildcard subdomain in dev (`*.localhost`) | Vite `allowedHosts` + `/etc/hosts` or `dnsmasq` |
| Keycloak theme maintenance per tenant | Shared `common/` theme resources; only logo+colors differ |
| Carbon token override breakage on upgrade | Pin Carbon version; test theme overrides in CI |
| Tenant resolution failure (unknown subdomain) | Show error page; don't fall back to a default tenant |
| Token `tenant_id` mismatch | Backend rejects with 403; log the mismatch for audit |

## Out of Scope

- DNS / production routing (`*.tenant.example.com` with nginx/ingress)
- Multi-tenant data isolation (already handled by JWT `tenant_id` + query filters)
- Per-tenant user management (see [White-Label User Management](White-Label-User-Management))
- Tenant self-service theme editing UI

## Source References

- `docs/solution-per-tenant-branding.md` — full solution brief
- `DESIGN.md` — design system specification
- [Design System](Design-System) — OKLCH tokens and Carbon v11 integration
- [Tenant Onboarding](Tenant-Onboarding) — workflow for adding new tenants
