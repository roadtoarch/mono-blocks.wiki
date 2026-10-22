---
type: Guide
title: Tenant Onboarding
description: Workflow for onboarding new tenants into the SPAT platform
last_updated: '2026-10-21'
---

# Tenant Onboarding

This page documents the workflow for onboarding new tenants into the SPAT platform. The workflow covers discovery, visual identity generation (OKLCH colors, typography selection), tenant configuration JSON, integration steps, and verification. The source prompt is at `docs/new-tenant-prompt.md`.

## Overview

Onboarding a new tenant involves six phases:

1. **Discovery** — gather tenant name, slug, business type, and brand personality
2. **Visual Identity** — generate OKLCH primary color, select typography, confirm logo
3. **Tenant Configuration** — produce the `tenants.json` entry
4. **Integration** — update `tenants.json`, Vite config, and asset directories
5. **Verification** — review the configuration and test the tenant
6. **Token Layer Update** (optional) — add the tenant's palette to the design system's OKLCH token layer

## Phase 1: Discovery

Collect the following from the tenant stakeholder:

| Field | Example | Required |
|-------|---------|----------|
| Tenant name | "Acme Forestry" | Yes |
| Tenant slug | `acme` | Yes |
| Business type | forestry, timber, mining, energy | Yes |
| Brand personality | modern, traditional, bold, eco-friendly | Optional |

## Phase 2: Visual Identity Generation

### Colors

Based on business type and brand personality, generate an OKLCH primary color:

- Pick a hue that fits the business (green for forestry/eco, blue for corporate, orange for energy)
- Ensure the color meets WCAG AA contrast (4.5:1 minimum) with white text
- Use the design system's neutral palette (hue 260° blue-gray) as the base for surfaces/borders
- Generate the full 11-step primary palette (50→950) using OKLCH space mixing
- Export as `oklch(L C H)` format for the design system, hex fallback for `tenants.json`

### Typography

Select a font family from the curated list:

| Font | Character | Best For |
|------|-----------|----------|
| Inter | Modern, neutral, corporate | Default for ACME |
| Source Sans Pro | Clean, readable, professional | Default for NorthPac |
| Roboto | Geometric, friendly | — |
| Open Sans | Humanist, approachable | — |
| Lato | Warm, elegant | — |
| Poppins | Modern, bold, tech-forward | — |

### Logo and Branding

Ask if a logo URL is available. If not, suggest using a placeholder or generating one later.

## Phase 3: Tenant Configuration

Generate a JSON entry compatible with `frontend_old/public/tenants.json`. The manifest is an object holding a `tenants` array and a `default` subdomain — not a map keyed by slug:

```json
{
  "subdomain": "<slug>",
  "tenantId": "<next_available_id>",
  "displayName": "<Tenant Name>",
  "keycloakClientId": "<slug>-app",
  "theme": {
    "primary": "<hex>",
    "primaryText": "#ffffff",
    "headerBackground": "<hex>",
    "headerText": "#ffffff",
    "logoUrl": "/tenants/<slug>/logo.svg",
    "faviconUrl": "/tenants/<slug>/favicon.ico"
  },
  "typography": {
    "fontFamily": "<selected font>"
  },
  "content": {
    "welcomeHeading": "Welcome to <Tenant Name>",
    "welcomeBody": "<one line>",
    "footerText": "© <Tenant Name>"
  },
  "features": {
    "userManagement": true
  },
  "layout": "top-nav"
}
```

**Notes:**

- The entry is appended to the manifest's `tenants` array; `default` names the fallback subdomain.
- `tenantId` should be the next sequential number (check the existing entries in `frontend_old/public/tenants.json`)
- `keycloakClientId` follows the pattern `<slug>-app`
- `headerBackground` defaults to `theme.primary` unless specified otherwise
- `layout` picks the shell variant — ask if `"side-nav"` is preferred instead of the `"top-nav"` default
- `content` and `features` are optional — omit them and the app falls back to its defaults
- The authority for the shape is the manifest plus the `TenantConfig` type in `frontend_old/src/tenant/tenant.types.ts`. `docs/new-tenant-prompt.md`, the prompt this workflow is derived from, still shows the older `tenant_id` / `display_name` / `keycloak_client_id` / `primary_color` key names.

## Phase 4: Integration

### Update tenants.json

Append the new tenant entry to `frontend_old/public/tenants.json`.

### Update Vite config (if needed)

If the tenant requires a new subdomain in development, check the allowed hosts in `frontend_old/vite.config.ts`:

```ts
server: {
  allowedHosts: ['.localhost'],
}
```

The `.localhost` entry already covers every `<slug>.localhost` subdomain, so a new tenant normally needs no change here.

### Create logo directory

Create `frontend_old/public/tenants/<slug>/` directory for logo assets.

### Update Keycloak

Create a matching Keycloak client (`<slug>-app`, the pattern the existing `acme-app` and `northpac-app` clients use) with appropriate redirect URIs and login theme. See [Per-Tenant Branding](Per-Tenant-Branding) Phase 2 for the Keycloak theme structure.

### Update DESIGN.md (optional)

If the tenant's primary color becomes a reference for other tenants, consider adding it to the DESIGN.md overview as an example.

## Phase 5: Verification

Review and confirm:

1. The generated JSON entry in `tenants.json`
2. The color choices (OKLCH values and hex fallback)
3. The font selection
4. Test the tenant by visiting `<slug>.localhost:5173`

## Phase 6: Token Layer Update (Optional)

If the new tenant's visual identity should join the design system's own token layer, update the two files that carry it:

1. **`frontend/src/styles/tokens.scss`** — the OKLCH token layer. Add the tenant's primary steps to the primitive palette, then map them onto Carbon's `--cds-*` properties. The same file owns the light/dark mapping and the brand-skin overrides.

2. **`frontend/src/styles.scss`** — the Sass entry point. It loads Carbon first, then `styles/tokens.scss`, then the app styles, so a new token file only takes effect once it is added there.

> **The interactive prototype is gone.** The `prototypes/` tree — the design-system prototype and the per-tenant mockups — was deleted from the repository in commit `56adb7a` ("chore: remove prototype explorations"). There is no prototype left to open. [Design System Overview](Design-System-Overview) records the recovery command if you want it back.

**Note:** This step is optional. The token layer is for design exploration; the actual tenant configuration in `tenants.json` is what matters for production.

## Existing Tenants

The manifest at `frontend_old/public/tenants.json` currently carries four tenants:

| Slug | Display Name | Primary Color | Font | Layout |
|------|-------------|---------------|------|--------|
| `acme` | ACME Corp | `#7050a0` | Inter | top-nav |
| `northpac` | NorthPac Moving & Storage | `#105030` | Source Sans Pro | side-nav |
| `pacifictimber` | Pacific Timber Co | `#8B5E3C` | Merriweather | side-nav |
| `summitathletics` | Summit Athletics | `#0E8A7D` | Outfit | hybrid |

## Output Checklist

After onboarding, provide:

- The complete JSON entry for `tenants.json`
- A summary of the visual identity (primary color in OKLCH + hex, font family, layout)
- Instructions for testing (subdomain URL, logo placement)
- Follow-up tasks (logo generation, Keycloak client setup)

## Source References

- `docs/new-tenant-prompt.md` — the onboarding workflow prompt
- [Design System](Design-System) — OKLCH tokens and typography
- [Per-Tenant Branding](Per-Tenant-Branding) — runtime theming and Keycloak multi-client setup
- `DESIGN.md` — full design system specification
- `frontend/src/styles/tokens.scss` — the OKLCH token layer a new tenant palette would join
