---
type: Code
title: Tenant Module
description: Multi-tenant resolution, React context propagation, and per-tenant feature flags
last_updated: '2026-09-04'
---

# Tenant Module

Multi-tenant resolution, React context propagation, and per-tenant feature flags for the frontend SPA. The module resolves which tenant is active from the URL subdomain, fetches configuration from a static manifest, propagates it through React context, and exposes typed hooks for components and feature gates.

## Source Files

| File | Responsibility |
|---|---|
| `tenant.types.ts` | Interfaces: `TenantTheme`, `TenantTypography`, `TenantContent`, `TenantConfig`, `TenantManifest` |
| `resolveTenant.ts` | Subdomain extraction and manifest fetching |
| `tenant.context.ts` | React context for `TenantConfig` |
| `TenantProvider.tsx` | Provider component wrapping the context |
| `useTenant.ts` | Guard hook returning the current `TenantConfig` |
| `useFeature.ts` | Feature-flag lookup hook |
| `features.ts` | Typed feature-flag name constants |
| `applyTheme.ts` | Runtime Carbon token + Google Fonts injection — documented separately in [applyTheme](applyTheme) |

## Public Interface

```typescript
// Resolution
export function resolveSubdomain(hostname: string): string | null
export async function resolveTenant(hostname?: string): Promise<TenantConfig>

// Context and hooks
export const TenantContext: React.Context<TenantConfig | undefined>
export default TenantProvider  // FC<{ children: ReactNode; value: TenantConfig }>
export function useTenant(): TenantConfig
export function useFeature(name: string): boolean

// Feature constants
export const FEATURES: { readonly USER_MANAGEMENT: 'userManagement' } as const

// Types
export interface TenantTheme { /* primary, primaryText, headerBackground, headerText, logoUrl, faviconUrl */ }
export interface TenantTypography { fontFamily: string }
export interface TenantContent { welcomeHeading: string; welcomeBody: string; footerText: string }
export interface TenantConfig {
  subdomain: string;
  tenantId: string;
  displayName: string;
  keycloakClientId: string;
  theme: TenantTheme;
  typography?: TenantTypography;
  content?: TenantContent;
  features?: Record<string, boolean>;
  layout?: 'top-nav' | 'side-nav';
}
export interface TenantManifest { tenants: TenantConfig[]; default: string }
```

## Resolution Flow

`resolveTenant` is called once at application bootstrap (before React mount). It:

1. Fetches `/tenants.json` — a static JSON manifest shipped in `frontend/public/`. The manifest is cached in a module-scoped `let` after the first successful load.
2. Extracts the subdomain from `window.location.hostname` via `resolveSubdomain`, which matches the pattern `^([a-z0-9-]+)\.localhost$` (development-only; production deployments would extend this regex).
3. Looks up the tenant by `subdomain` in `manifest.tenants`.
4. Falls back to `manifest.default` if no match is found.
5. Throws if neither the matched tenant nor the default exists in the manifest.

```typescript
// frontend/src/main.tsx
import { resolveTenant } from './tenant/resolveTenant';
import { applyTenantTheme, applyTenantTypography } from './tenant/applyTheme';
import TenantProvider from './tenant/TenantProvider';

const tenant = await resolveTenant();
applyTenantTheme(tenant.theme);
applyTenantTypography(tenant.typography);

createRoot(document.getElementById('root')!).render(
  <TenantProvider value={tenant}>
    <App />
  </TenantProvider>
);
```

## React Context and Hooks

`TenantContext` is a standard React context initialized to `undefined`. The `TenantProvider` sets it with the resolved `TenantConfig`. Every consumer must use the `useTenant` hook, which throws if the context is still `undefined`:

```typescript
export function useTenant(): TenantConfig {
  const tenant = use(TenantContext);
  if (!tenant) {
    throw new Error('useTenant must be used within a TenantProvider');
  }
  return tenant;
}
```

This uses React 19's `use()` API instead of `useContext()`. The guard ensures compile-time safety is complemented by a runtime error with a clear message when the provider is missing from the tree.

## Feature Flags

Tenants can enable or disable features via the optional `features` field in `TenantConfig`:

```json
{
  "features": {
    "userManagement": true
  }
}
```

Components consume flags through `useFeature`:

```typescript
import { useFeature } from './tenant/useFeature';
import { FEATURES } from './tenant/features';

function AdminPanel() {
  const canManage = useFeature(FEATURES.USER_MANAGEMENT);
  if (!canManage) return null;
  // ...
}
```

`useFeature` returns `false` when the tenant has no `features` object or when the named flag is absent. The `FEATURES` constant provides typed names to avoid string-literal typos.

## Dependencies

| Dependency | Purpose |
|---|---|
| `/tenants.json` | Static manifest fetched at bootstrap; defines all tenants and the default |
| `React.use()` | Context consumer (React 19 API) |
| `TenantConfig`, `TenantTheme` types | Type-safe configuration throughout the module |
| [applyTheme](applyTheme) | Theme and typography application (called between resolution and mount) |

## Integration Points

- **Keycloak OIDC** — `TenantConfig.keycloakClientId` selects the correct OIDC client per tenant. The resolved client ID is passed to the OIDC provider configuration in `main.tsx`.
- **Backend JWT** — The `tenant_id` claim in the JWT identifies the tenant on the server side. The frontend `tenantId` must match the Keycloak realm's tenant assignment.
- **CSS cascade** — `applyTenantTheme` runs inline `style.setProperty()` calls that override Carbon v11 and `tokens.scss` defaults. See [applyTheme](applyTheme) for cascade order.

## Constraints

- **Subdomain regex is development-only** — `resolveSubdomain` matches `<subdomain>.localhost`. Production subdomain extraction requires extending the regex or replacing it with a DNS-based resolver.
- **Manifest fetch is not retried** — A failed `/tenants.json` request throws immediately. The application will not mount if the manifest is unavailable.
- **Manifest is cached in memory** — `loadManifest` uses a module-scoped variable. Hot-reloading in development may serve a stale cache if the manifest changes without a full page reload.
- **Feature flags are tenant-scoped only** — There is no global or user-level override. A flag is either enabled for the entire tenant or not at all.
- **`useTenant` throws outside provider** — Components that need conditional tenant access must catch the error or check context directly. There is no `useTenantOrNull` variant.

## Related

- [applyTheme](applyTheme) — Runtime Carbon token and Google Fonts injection
- [Per-Tenant Theming](Per-Tenant-Theming) — Full pattern: resolution, branding, typography, extension guide
- [ThemeToggle](ThemeToggle) — Light/dark mode toggle
- [Design System Overview](Design-System-Overview) — System boundary and data flow
- [Tenant Onboarding](Tenant-Onboarding) — Step-by-step guide for adding a new tenant
