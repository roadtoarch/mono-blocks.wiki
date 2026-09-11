---
type: Guide
title: Tenant Onboarding
description: Workflow for onboarding new tenants into the SPAT platform
last_updated: '2026-09-04'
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
6. **Prototype Update** (optional) — add the tenant to the design system prototype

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

Generate a JSON entry compatible with `frontend/public/tenants.json`:

```json
{
  "<slug>": {
    "tenant_id": "<next_available_id>",
    "display_name": "<Tenant Name>",
    "keycloak_client_id": "frontend-<slug>",
    "theme": {
      "primary_color": "<hex>",
      "logo_url": "/tenants/<slug>/logo.svg",
      "favicon_url": "/tenants/<slug>/favicon.ico",
      "headerBackground": "<hex>",
      "headerText": "#ffffff",
      "primaryText": "<oklch>",
      "typography": {
        "fontFamily": "<selected font>"
      }
    },
    "layout": "top-nav",
    "content": {},
    "features": {}
  }
}
```

**Notes:**

- `tenant_id` should be the next sequential number (check existing `tenants.json`)
- `keycloak_client_id` follows the pattern: `frontend-<slug>`
- `headerBackground` defaults to `primary_color` unless specified otherwise
- `layout` defaults to `"top-nav"` (ask if `"side-nav"` is preferred)
- `content` and `features` are empty objects initially (extend later)

## Phase 4: Integration

### Update tenants.json

Append the new tenant entry to `frontend/public/tenants.json`.

### Update Vite config (if needed)

If the tenant requires a new subdomain in development, add it to `vite.config.ts`:

```ts
server: {
  allowedHosts: [".localhost", "<slug>.localhost"],
}
```

### Create logo directory

Create `frontend/public/tenants/<slug>/` directory for logo assets.

### Update Keycloak

Create a matching Keycloak client (`frontend-<slug>`) with appropriate redirect URIs and login theme. See [Per-Tenant Branding](Per-Tenant-Branding) Phase 2 for the Keycloak theme structure.

### Update DESIGN.md (optional)

If the tenant's primary color becomes a reference for other tenants, consider adding it to the DESIGN.md overview as an example.

## Phase 5: Verification

Review and confirm:

1. The generated JSON entry in `tenants.json`
2. The color choices (OKLCH values and hex fallback)
3. The font selection
4. Test the tenant by visiting `<slug>.localhost:5173`

## Phase 6: Prototype Update (Optional)

If the new tenant's visual identity should be demonstrated in the design system prototype (`prototypes/design-system-prototype.html`):

1. Add the new tenant to the `tenants` JavaScript object with:
   - `name`: display name
   - `primary`: OKLCH primary color
   - `primaryHover`: OKLCH hover shade (darker)
   - `primaryActive`: OKLCH active shade (darker still)
   - `fontFamily`: selected font family
   - `primaryPalette`: 10-step OKLCH palette (50→900)

2. Add a tenant selector button in the header:
   ```html
   <button class="tenant-btn" data-tenant="<slug>"><DisplayName></button>
   ```

3. Test by opening the prototype and switching to the new tenant.

**Note:** This step is optional. The prototype is for design exploration; the actual tenant configuration in `tenants.json` is what matters for production.

## Existing Tenants

| Slug | Display Name | Primary Color | Font | Layout |
|------|-------------|---------------|------|--------|
| `acme` | ACME Corp | `oklch(0.53 0.2 250)` (blue) | Inter | top-nav |
| `northpac` | NorthPac Resources | Green | Source Sans Pro | side-nav |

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
- `prototypes/design-system-prototype.html` — interactive design system demo
