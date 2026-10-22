---
type: Architecture
title: Frontend Stack
description: React, Vite 8, TypeScript 6, Carbon v11, the TanStack libraries, Sass, and the real tracked frontend project layout
last_updated: '2026-10-21'
---

# Frontend Stack

The mono-blocks frontend is a React single-page application built with Vite 8 and TypeScript 6. It uses IBM Carbon v11 as its component library, TanStack libraries for data fetching, forms, routing, and tables, and Sass for styling. The tracked app talks to the backend over a generic entities API and carries no OIDC client of its own.

## Technology Summary

| Technology | Version | Purpose |
|-----------|---------|---------|
| React | 19.2 | UI framework |
| Vite | 8 | Build tool and dev server |
| TypeScript | 6 | Type-safe JavaScript |
| Carbon v11 | `@carbon/react` | Component library and design tokens |
| TanStack Query | v5 | Server state management and data fetching |
| TanStack Form | v1 | Form state management |
| TanStack Router | v1 | Client-side routing (type-safe route definitions) |
| Sass | — | Stylesheet preprocessing |
| ESLint | 10 (flat config) | Linting |
| Yarn | 4 (Berry) | Package manager (via Corepack) |
| Vitest | 5 | Unit tests (`*.unit.test.ts` / `*.unit.test.tsx`) |

## Project Structure

```text
frontend/
├── src/
│   ├── main.tsx          # Entry point — sets the transport, builds the router and query client, mounts <RouterProvider>
│   ├── routeTree.gen.ts  # TanStack Router generated route tree
│   ├── env.ts            # Zod-validated environment configuration
│   ├── api/              # Resources, mock transport, transport resolver, seed data
│   ├── components/       # AppShell, TableResource, FieldControl, LogoMonogram, ToastRegion, and friends
│   ├── hooks/            # useTheme, useNav, useEntityList, useEntityDetail, useDashboard, useToasts, useContainerWidth
│   ├── http/             # axios transport, compose(), Resource<T>, middlewares
│   ├── pages/            # ListPage, FormPage, DetailPage, DeletePage, DashboardPage, LandingPage
│   ├── routes/           # File-based routes — __root.tsx, _app.tsx, index.tsx, _app/<entity>/…
│   ├── schema/           # Entity types, entity config, path helpers
│   ├── stores/           # Vanilla stores — nav, theme, toast
│   ├── styles/           # tokens.scss, base.scss, shell.scss, components.scss, overrides, mixins, variables
│   ├── styles.scss       # Sass entry point — Carbon first, then tokens, overrides, base, shell, components
│   └── utils/            # format.ts, validators.ts
├── public/               # favicon.svg and img/ landing artwork
├── eslint.config.js      # ESLint 10 flat config
├── vite.config.ts        # Vite config, TanStack Router plugin, and the Vitest block
├── tsconfig.json         # Root TypeScript config (project references)
├── tsconfig.app.json     # App source TypeScript config
├── tsconfig.node.json    # Node-side config (vite.config.ts)
├── tsconfig.vitest.json  # Test TypeScript config
├── index.html            # HTML shell with the no-flash theme/skin restoration script
├── package.json          # Dependencies and scripts
└── yarn.lock             # Yarn 4 (Berry) lockfile
```

There is no `src/App.tsx`, no `src/auth/`, and no `src/tenant/` in the tracked app, and no tenant manifest under `public/`.

### The second app: `frontend_old/`

A second frontend lives at `frontend_old/`. It is **not tracked** — `.gitignore` line 628 contains `*_old/`, and `git ls-files frontend_old` returns zero files. It is a local scratch copy, and it is where the auth, tenant, and runtime-theming modules live:

| Concern | Tracked `frontend/` | `frontend_old/` (untracked) |
|---|---|---|
| Authentication | none — the backend is fully open | `src/auth/` — OIDC and Keycloak client |
| Tenant module | none | `src/tenant/` — `resolveTenant.ts`, `applyTheme.ts`, `TenantProvider.tsx`, `useFeature.ts` |
| Tenant manifest | none | `public/tenants.json` (114 lines) |
| Light/dark toggle | `src/stores/theme.ts` + `src/hooks/useTheme/` — `data-carbon-theme`, `mb-theme` | `src/components/ThemeToggle/` — `data-theme`, `theme-preference` |
| Carbon theme package | `@carbon/react` | `@carbon/react` plus `@bcgov-nr/nr-theme` |

## Build and Dev Commands

All commands run from `frontend/`:

| Command | Description |
|---------|-------------|
| `yarn dev` | Start Vite dev server (default: `http://localhost:5173`) |
| `yarn build` | Run `tsc -b` (type-check) then Vite production build |
| `yarn lint` | Run ESLint 10 with flat config |
| `yarn test` | Run the Vitest unit suite once |
| `yarn test:watch` | Run the Vitest unit suite in watch mode |
| `yarn test:coverage` | Vitest with v8 coverage (85% line/function/branch/statement thresholds) |
| `yarn lint && yarn build` | Full verification (type-check + lint + build) |

## Environment Variables

The frontend resolves configuration through a Zod-validated `src/env.ts`: `import.meta.env` (Vite build-time) is merged with an optional runtime `window.config` object, runtime values winning, and both are validated before the app reads them.

| Variable | Default | Description |
|----------|---------|-------------|
| `VITE_API_URL` | `http://localhost:8080` | Backend API base URL |
| `VITE_KEYCLOAK_URL` | `http://localhost:8081` | Keycloak server URL — declared by the schema, but the tracked app ships no OIDC client |
| `VITE_FRONTEND_URL` | — | Optional frontend URL, accepted by the runtime config |

## TypeScript Configuration

The project uses TypeScript project references:

- `tsconfig.json` — root config that references three sub-projects
- `tsconfig.app.json` — covers `src/` (app source code)
- `tsconfig.node.json` — covers `vite.config.ts` (Node-side config)
- `tsconfig.vitest.json` — covers the `*.unit.test.ts` / `*.unit.test.tsx` files

Build uses `tsc --build`, which respects the project reference graph.

## Carbon v11 Integration

Carbon v11 provides the component library and design token system. The integration uses:

- **CSS custom properties** (`--cds-*`) — Carbon's token system. The tracked app overrides it through the `data-carbon-theme` and `data-mb-skin` attributes; the `frontend_old` tenant module overrides it with inline styles per tenant.
- **Sass Modules** — Carbon v11 uses `@use`/`@forward` (not `@import`)
- **`@carbon/react`** — loaded first in `src/styles.scss`, so `src/styles/tokens.scss` can override its defaults at equal specificity

### Theming Approach

Runtime theming is achieved by mapping tenant-specific design tokens to Carbon's `--cds-*` CSS custom properties. See [Design System](Design-System) for the full token specification and [Per-Tenant Branding](Per-Tenant-Branding) for the runtime application flow — the latter lives in the `frontend_old` tenant module.

## TanStack Libraries

| Library | Role | Notes |
|---------|------|-------|
| **TanStack Query v5** | Server state | Data fetching, caching, background refresh |
| **TanStack Form v1** | Form state | Type-safe form management |
| **TanStack Router v1** | Client routing | Type-safe route definitions; supports layout routes for side-nav pattern |
| **TanStack Table v9** | Data grid | Powers the generic `TableResource` component |

## React Compiler

`frontend_old/` compiles with `babel-plugin-react-compiler`, so its components and hooks are memoized automatically. The tracked `frontend/` app does **not** — it has no React Compiler plugin in its Vite config, so manual `useMemo`, `useCallback`, and `React.memo` still apply there.

## Known Gaps

- **No end-to-end test framework.** The unit suite runs on Vitest and Testing Library, but nothing drives a browser: no Playwright or Cypress setup is wired into the project.

## Source References

- `frontend/` — all tracked frontend source code
- `frontend/README.md` — the app's own stack table and command reference
- `DESIGN.md` — design system specification
- `docs/solution-per-tenant-branding.md` — per-tenant branding solution brief
