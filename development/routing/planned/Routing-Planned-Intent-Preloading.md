---
type: Planned
title: Planned — Intent-Based Preloading
description: Planned routing feature for frontend_old — defaultPreload intent with per-route control so navigation feels instant
last_updated: '2026-10-10'
---

# Planned: Intent-Based Preloading

**Status: Planned.** Implementation target: `frontend_old` — the single
reference codebase for all routing features
([doctrine](Routing-Overview)). Update this page in place when implemented.

## Current State

- No `defaultPreload` in either consuming app — loaders run only after a
  click, so navigation waits for the fetch every time.
- Reference: `defaultPreload: 'intent'` on the router singleton in
  `nr-waste-plus/frontend/src/routes/routeTree.tsx` — hovering/focusing a
  `Link` preloads its route's loader and component chunk.

## Target Design

```typescript
// frontend_old/src/router.tsx
export const createAppRouter = (context: AppRouterContext) =>
  createRouter({
    routeTree,
    context,
    defaultPreload: 'intent',
    defaultPreloadStaleTime: 30_000, // reuse a preloaded response for 30s
  });
```

Per-route control where intent-preload is wasteful (expensive exports,
one-shot actions):

```typescript
export const Route = createFileRoute('/_authenticated/_admin/users/invite')({
  preload: false,
  component: InviteUserPage,
});
```

Preloading composes with the QueryClient on router context (see
[Route Loaders](Routing-Planned-Route-Loaders)): preloaded loader data lands
in the query cache, so the clicked navigation resolves from cache. Note that
preloading a `beforeLoad`-gated route still runs the gate — a hover on a
role-restricted link never fetches data the user cannot see.

## How To Add

1. Set `defaultPreload: 'intent'` in `createAppRouter`; pick a
   `defaultPreloadStaleTime` consistent with the QueryClient `staleTime`
   once loaders define the app's caching story.
2. Audit `Link` targets in the nav (the side-nav registry renders
   `SideNavLink`s from `useNavEntries`) and in `TopNavLayout` — links
   become warm on hover automatically.
3. Set `preload: false` on mutation-heavy or heavy-export routes.
4. Verify with the router devtools: hover a link, confirm the loader ran
   before click; click and confirm no pending spinner.

## References

- Router factory to extend: `frontend_old/src/router.tsx`
- Reference router options: `nr-waste-plus/frontend/src/routes/routeTree.tsx`
- Related: [Route Loaders](Routing-Planned-Route-Loaders) — the loaders
  preloading warms (dashboard and users today)
