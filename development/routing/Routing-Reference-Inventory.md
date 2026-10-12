---
type: Reference
title: Routing Reference Inventory
description: Feature-by-feature catalog of the nr-waste-plus code-based router — RouteDescription registry, HOC guard chain, redirect hardening, and the non-compliance list that motivates migration
last_updated: '2026-10-09'
---

# Routing Reference Inventory

The reference app (`nr-waste-plus/frontend`, TanStack Router `^1.169.2`)
carries the mature routing feature set mono-blocks is porting. Its routing
code lives entirely in `src/routes/`:

```text
AppRouter.tsx        # thin <RouterProvider router={router} /> wrapper
routeTree.tsx        # createRootRoute + createRoute flat tree + router singleton
routePaths.tsx       # RouteDescription registry, lazy components, side-nav builder
inTreePaths.ts       # string-literal path union + navigateInTree()
redirectStorage.ts   # sessionStorage persist/read/clear
applyGuards.ts       # HOC composition
guards/
  withProtected.tsx          withPublicOnly.tsx
  withFeatureFlag.tsx        withOfflineSupport.tsx
  withPersistentRedirect.tsx
```

The Vite config has **no router plugin and no code splitting for routes** —
this is a code-based tree, which is the whole reason migration is needed.

## The Registry Model

`routePaths.tsx` defines `RouteDescription`:

| Field | Purpose |
|---|---|
| `path` | URL path registered in the tree |
| `id` | Display label / side-nav key / doc-title source |
| `component` | Page component (usually wrapped by `withLazyLayout`) |
| `loader` | Optional TanStack loader (e.g. `reportingUnitLoader`) |
| `icon` | Carbon icon for the side nav |
| `isSideMenu` | Include in side nav |
| `protected` | Wrap with `withProtected` |
| `roles` | FAM role assignments required (any-of match) |
| `offlineReady` / `offlineOnly` | Connectivity semantics |
| `guards[]` | Custom HOC guards, applied outermost |
| `featureFlag` | Key into build-time `featureFlags`; disabled → `throw notFound()` |

`ROUTES` (16 feature routes) and `SYSTEM_ROUTES` (`/` landing, `/dashboard`
redirect endpoint, `/no-role`, `/unauthorized`) are mapped through
`toRoute(desc)` in `routeTree.tsx`, all as direct children of the root route,
then `rootRoute.addChildren([...])`.

Router singleton defaults, in `routeTree.tsx`:

```typescript
export const router = createRouter({
  routeTree,
  defaultPendingComponent: () => <Loading data-testid="loading" withOverlay />,
  defaultErrorComponent: ({ error }) => <Layout><GlobalErrorPage error={error} /></Layout>,
  defaultPreload: 'intent',
});
```

Root route hosts `RootLayout` (doc-title sync: scans
`useRouterState().matches` for the last match's `routeId`, finds the
`RouteDescription`, calls `setPageTitle`) and `notFoundComponent:
NotFoundRedirect` (unauthenticated → `navigate('/')`; authenticated →
`NotFoundPage` inside `Layout`).

## Lazy Loading

`routePaths.tsx` manually code-splits: `lazyRouteComponent(() =>
import('@/pages/X'))` per page, plus a hand-rolled `withLazyLayout` that wraps
each lazy component in `<Suspense fallback={<Loading withOverlay />}>` and
`<Layout>`. Entry points and error pages are eager imports.

## Guard Chain

`applyGuards.ts` composes innermost-first — outermost wrapper runs first at
render time:

```text
component
  → withFeatureFlag        (if featureFlag)
  → withOfflineSupport     (if offlineOnly || offlineReady)
  → withProtected(roles)   (if protected)
  → guards[0] … guards[n]  (custom, outermost)
```

| Guard | Behavior | Redirect / exit |
|---|---|---|
| `withProtected(Component, roles?)` | Renders `Loading` while `isLoading`; unauthenticated → persist URL and navigate; FAM role any-of mismatch → `/unauthorized`; also routes `no-role` / `role-error` statuses from `getUserAccessStatus` | External `/login` (`as any` cast — Cognito URL, not in-tree) |
| `withPublicOnly` | Authenticated users on `/` get bounced | `/dashboard` via `navigateInTree` |
| `withFeatureFlag(Component, flag)` | Disabled flag → `throw notFound()` in render | Root `notFoundComponent` handles it |
| `withOfflineSupport({ offlineOnly, offlineReady })` | `offlineOnly` + online → redirect before first paint (`useLayoutEffect`), renders `null` meanwhile; `offlineReady` is a no-op marker | `/search` |
| `withPersistentRedirect` | `/dashboard` is a pure redirect endpoint: once per mount (after auth resolves), reads persisted URL, clears it, navigates | Sanitized stored target → `/search` if OAuth callback (`code`+`state`) → `/search` preserving non-OAuth query params |

### Redirect Hardening (the model to copy)

`withPersistentRedirect.tsx` contains two helpers worth porting verbatim:

- `getSafeRedirectTarget(value)` — rejects empty values, anything not starting
  with `/`, protocol-relative `//host`, absolute URLs whose origin differs
  from `location.origin` (open-redirect protection), and `/dashboard` itself
  (loop guard). Re-parses with `new URL(value, location.origin)` and returns
  `pathname + search + hash`.
- `isOAuthCallback(searchStr)` — true when the query string carries both
  `code` and `state`.

`withProtected` persists `` `${pathname}${searchStr}` `` — search params
survive the login round trip.

## Side-Nav Builder

`getMenuEntries(isOnline, roles)` in `routePaths.tsx` filters `ROUTES`:

1. `isSideMenu: true`
2. Connectivity — online excludes `offlineOnly`; offline keeps only
   `offlineReady || offlineOnly`
3. `isRouteAccessible(roles, r.roles, r.featureFlag)` — any-of role match plus
   flag check

Rendered by `components/Layout/LayoutSideNav/index.tsx`.

## Non-Compliance Catalog

Why this app must be migrated rather than reused:

| Issue | Where |
|---|---|
| Programmatic tree — no file-per-route, no route codegen, no plugin | `routeTree.tsx` |
| `inTreePaths.ts` string-literal union + `navigateInTree()` exists **only** to break circular imports between guards and the route tree; file-based routing has no such cycle | `inTreePaths.ts` |
| Three `as any` casts: `component: applyGuards(desc) as any`, `navigate({ to: '/login' as any })`, the `(opts: any)` navigate-fn parameter | `routeTree.tsx`, `withProtected.tsx`, `inTreePaths.ts` |
| Guards render-then-redirect via `useLayoutEffect` overlay cycles (`Loading` → effect → navigate) instead of `beforeLoad` redirects that never mount the component | all guards |
| Manual lazy-loading boilerplate — one `lazyRouteComponent` + one `withLazyLayout` wrapper per route | `routePaths.tsx` |
| Flat tree — every route is a direct child of root; no nested layouts, so shared behavior must repeat per route via the HOC chain | `routeTree.tsx` |
| `redirectStorage.ts` duplicated across apps (identical logic to mono-blocks' `-redirectStorage.ts`) | `src/routes/redirectStorage.ts` |
| Doc-title sync scans `matches` and re-implements what the `head:` API does declaratively | `routeTree.tsx` `RootLayout` |

Each row maps to a step in the [Routing Migration Guide](Routing-Migration-Guide).
