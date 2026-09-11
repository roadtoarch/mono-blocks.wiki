---
type: Architecture
title: Frontend Stack
description: React 19.2, Vite 8, TypeScript 6, Carbon v11, TanStack trio, Sass, React Compiler
last_updated: '2026-09-04'
---

# Frontend Stack

The mono-blocks frontend is a React 19.2 single-page application built with Vite 8 and TypeScript 6. It uses IBM Carbon v11 (via `@bcgov-nr/nr-theme`) as its component library, TanStack libraries for data fetching and routing, and Sass for styling. The frontend handles OIDC authentication with Keycloak and carries a `tenant_id` claim through every API request.

## Technology Summary

| Technology | Version | Purpose |
|-----------|---------|---------|
| React | 19.2 | UI framework |
| Vite | 8 | Build tool and dev server |
| TypeScript | 6 | Type-safe JavaScript |
| Carbon v11 | (via `@bcgov-nr/nr-theme`) | Component library and design tokens |
| TanStack Query | v5 | Server state management and data fetching |
| TanStack Form | v1 | Form state management |
| TanStack Router | v1 | Client-side routing (type-safe route definitions) |
| Sass | — | Stylesheet preprocessing |
| ESLint | 10 (flat config) | Linting |
| Yarn | 4 (Berry) | Package manager (via Corepack) |
| React Compiler | — | Automatic memoization (React 19.2 feature) |

## Project Structure

```text
frontend/
├── src/
│   ├── main.tsx          # Entry point — creates React root, mounts <App>
│   ├── App.tsx           # Root component
│   ├── env.ts            # Zod-validated environment variables
│   ├── auth/             # OIDC configuration and auth providers
│   ├── components/       # React components (AppShell, ProtectedRoute, etc.)
│   └── tenant/           # Tenant resolution and theme application (proposed)
├── public/               # Static assets (tenants.json, logos)
├── eslint.config.js      # ESLint 10 flat config
├── tsconfig.json         # Root TypeScript config (project references)
├── tsconfig.app.json     # App source TypeScript config
├── tsconfig.node.json    # Node-side config (vite.config.ts)
├── vite.config.ts        # Vite configuration
├── package.json          # Dependencies and scripts
└── .env.example          # Environment variable defaults
```

## Build and Dev Commands

All commands run from `frontend/`:

| Command | Description |
|---------|-------------|
| `yarn dev` | Start Vite dev server (default: `http://localhost:5173`) |
| `yarn build` | Run `tsc -b` (type-check) then Vite production build |
| `yarn lint` | Run ESLint 10 with flat config |
| `yarn lint && yarn build` | Full verification (type-check + lint + build) |

## Environment Variables

The frontend reads configuration from `frontend/.env` via a Zod-validated `src/env.ts`:

| Variable | Default | Description |
|----------|---------|-------------|
| `VITE_API_URL` | `http://localhost:8080` | Backend API base URL |
| `VITE_KEYCLOAK_URL` | `http://localhost:8081` | Keycloak server URL |

## TypeScript Configuration

The project uses TypeScript project references:

- `tsconfig.json` — root config that references two sub-projects
- `tsconfig.app.json` — covers `src/` (app source code)
- `tsconfig.node.json` — covers `vite.config.ts` (Node-side config)

Build uses `tsc --build`, which respects the project reference graph.

## Carbon v11 Integration

Carbon v11 provides the component library and design token system. The integration uses:

- **CSS custom properties** (`--cds-*`) — Carbon's token system, overridden at runtime for per-tenant theming
- **Sass Modules** — Carbon v11 uses `@use`/`@forward` (not `@import`)
- **`@bcgov-nr/nr-theme`** — BCGov Natural Resources theme package built on Carbon v11

### Theming Approach

Runtime theming is achieved by mapping tenant-specific design tokens to Carbon's `--cds-*` CSS custom properties. See [Design System](Design-System) for the full token specification and [Per-Tenant Branding](Per-Tenant-Branding) for the runtime application flow.

## TanStack Libraries

| Library | Role | Notes |
|---------|------|-------|
| **TanStack Query v5** | Server state | Data fetching, caching, background refresh |
| **TanStack Form v1** | Form state | Type-safe form management |
| **TanStack Router v1** | Client routing | Type-safe route definitions; supports layout routes for side-nav pattern |

## React Compiler

React 19.2 includes the React Compiler, which automatically memoizes components and hooks. No manual `useMemo`, `useCallback`, or `React.memo` is needed in most cases.

## Known Gaps

- **No test runner is configured.** No Vitest, Jest, or Playwright setup exists. Tests need to be added.
- **No end-to-end test framework.** Playwright is available as a skill but not yet wired into the project.

## Source References

- `frontend/` — all frontend source code
- `AGENTS.md` — repo layout and command reference
- `DESIGN.md` — design system specification
- `docs/solution-per-tenant-branding.md` — per-tenant branding solution brief
