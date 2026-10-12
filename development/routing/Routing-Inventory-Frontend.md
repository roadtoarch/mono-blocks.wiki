---
type: Reference
title: Routing Inventory — frontend
description: Current routing state of the new mono-blocks frontend — route tree, router setup, navigation registry, and what is intentionally absent
last_updated: '2026-10-09'
---

# Routing Inventory — frontend

> **Framing:** this app is a **secondary consumer** of the codebase's routing
> conventions, not the implementation target. Every upcoming routing feature
> lands in `frontend_old` (see the [Single Implementation Target
> doctrine](Routing-Overview)); no feature work is planned here. This page is
> kept as current-state reference for a plain file-based setup without auth.

The app (`frontend/`) has a clean file-based skeleton and **no guards,
loaders, or route metadata yet**. This page records exactly what exists, with
source citations.

## Router Setup

`frontend/src/main.tsx`:

```typescript
const router = createRouter({ routeTree, context: { queryClient } });

declare module '@tanstack/react-router' {
  interface Register { router: typeof router; }
  interface RouteContext { queryClient: QueryClient; }
}
```

- QueryClient defaults: `staleTime` 5 minutes, `retry: 2`.
- Token provider is deliberately unset — the backend is fully open
  (`setTransport(request)` with no auth wiring).
- The router receives no `defaultPendingComponent`, `defaultErrorComponent`,
  or `defaultPreload` options.

## Route Tree

All files under `frontend/src/routes/`; generated tree at
`frontend/src/routeTree.gen.ts`.

| Route | File | Component |
|---|---|---|
| `/` | `routes/index.tsx` | `LandingPage` — no chrome |
| (layout) | `routes/_app.tsx` | `AppShell` — pathless layout for all app pages |
| `/dashboard` | `routes/_app/dashboard.tsx` | `DashboardPage` |
| `/customers`, `/sites`, `/equipment`, `/technicians`, `/work-orders` | `routes/_app/<entity>/index.tsx` | `ListPage` per entity type |
| `/customers/$id` and per entity | `routes/_app/<entity>/$id.tsx` | `DetailPage` — reads `Route.useParams()` |
| `/customers/$id/edit` and per entity | `routes/_app/<entity>/$id.edit.tsx` | `FormPage` in edit mode |
| `/customers/$id/delete` and per entity | `routes/_app/<entity>/$id.delete.tsx` | delete confirmation |
| `/customers/new` and per entity | `routes/_app/<entity>/new.tsx` | `FormPage` in create mode |

`routes/__root.tsx` renders `<Outlet />` and nothing else — no listeners, no
`notFoundComponent`, no title sync.

## Navigation

Side nav is **static**, not route-driven:

- `navItems()` in `frontend/src/schema/config.tsx` returns
  `{ key, label, icon, path }[]` — dashboard plus one item per entity in
  `SCHEMA`, hardcoded `path` map (`customer → /customers`, etc.).
- `frontend/src/components/AppShell/index.tsx` calls `navItems()` and renders
  Carbon `SideNavLink as={Link}` entries with an active-state check against
  the current location.

No role, feature-flag, or connectivity filtering exists — see
[Planned Side-Nav Registry](Routing-Planned-Side-Nav-Registry).

## Routing APIs In Use

| API | Used? | Evidence |
|---|---|---|
| `component` | Yes | Every route file under `src/routes/` |
| `Route.useParams()` | Yes | `$id.tsx` / `$id.edit.tsx` / `$id.delete.tsx` files |
| `loader`, `beforeLoad`, `validateSearch` | No | No matches in `src/routes/` |
| `errorComponent`, `pendingComponent`, `notFoundComponent` | No | No matches in `src/routes/` |
| `head`, `staticData`, `preload` | No | No matches in `src/routes/` |
| Auth, roles, feature flags | No | No auth code in the app |
| Service worker / PWA | No | No service-worker or `vite-plugin-pwa` references anywhere in `frontend/` |

## Related Hooks

- `frontend/src/http/middlewares/offline.ts` — `createOfflineMiddleware()` is a
  typed no-op passthrough (`return next()`) with a TODO for offline detection
  and request queuing. A useful shape reference for the request-side half of
  [Offline/PWA Route Gating](Routing-Planned-Offline-PWA-Route-Gating), though
  that feature is implemented in `frontend_old`, which has its own middleware
  pipeline.
