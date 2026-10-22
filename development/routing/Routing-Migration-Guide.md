---
type: Guide
title: Routing Migration Guide
description: Step-by-step conversion of the nr-waste-plus code-based TanStack Router tree into the mono-blocks file-based conventions, targeting frontend_old — registry to files, HOC guards to layouts and beforeLoad
last_updated: '2026-10-21'
---

# Routing Migration Guide

How to convert the reference app's code-based tree
(`nr-waste-plus/frontend/src/routes/`) into the mono-blocks file-based
conventions. **The conversion target is `frontend_old`** — per the
[Single Implementation Target doctrine](Routing-Overview), it is the app that
will carry auth/RBAC plus every framework convention, making it the one
codebase to consult afterwards. The secondary consumer (`frontend/`) is not
touched by this migration.

Prerequisite reading: [File-Based Routing](File-Based-Routing) and
[Routing Reference Inventory](Routing-Reference-Inventory).

Note what is **not** migrated: nr-waste-plus's Cognito/SiteMinder auth.
`frontend_old` already has OIDC via `react-oidc-context` and an auth-guard
layout; the migration ports the *routing mechanics* (guards as layouts,
registry as files, hardening helpers), not the identity provider.

## Mapping Table

| Reference concept | File-based replacement |
|---|---|
| `RouteDescription[]` (`ROUTES`, `SYSTEM_ROUTES`) | One file per route under `frontend_old/src/routes/` |
| `applyGuards` HOC chain | Pathless layout routes + `beforeLoad` |
| `withProtected` | Existing `_authenticated.tsx` layout gains a `beforeLoad` |
| `roles` (FAM any-of) | Shipped: single pathless `_admin` layout (`useRoles` + redirect); see RBAC page |
| `withPublicOnly` | `beforeLoad` on `index.tsx` (landing): authenticated → `redirect('/dashboard')` |
| `withFeatureFlag` | `throw notFound()` from `beforeLoad`, flag read from tenant config on router context |
| `withOfflineSupport` | Shipped: `onlineStore` (outside React) + `_authenticated/_offline.tsx` pathless gate — `beforeLoad` redirect replaces the HOC's post-paint `useLayoutEffect` |
| `withPersistentRedirect` | Existing landing restore in `index.tsx`, hardened with `getSafeRedirectTarget` |
| `inTreePaths.ts` / `navigateInTree()` | **Delete entirely** — `Register` augmentation types `useNavigate` everywhere |
| `lazyRouteComponent` + `withLazyLayout` | `autoCodeSplitting: true` — zero per-route code |
| Side-nav registry fields (`icon`, `isSideMenu`, roles, flags) | Per-route `staticData`, or a `routes.registry.ts` module |
| Doc-title `matches` scan in `RootLayout` | `head:` API per route |
| `redirectStorage.ts` | Keep `frontend_old`'s `-redirectStorage.ts`; add search-param persistence + `getSafeRedirectTarget` |
| Route `loader` field | Native `loader:` in the route file |
| Router defaults (`defaultPendingComponent`, `defaultErrorComponent`, `defaultPreload`) | Same options on `createRouter` inside `createAppRouter` (`router.tsx`) |
| `AppRouter.tsx` wrapper | `main.tsx` already mounts `RouterProvider` directly — nothing to do |

## Step 1 — Plugin Already Enabled

`frontend_old/vite.config.ts` already runs
`tanstackRouter({ target: 'react', autoCodeSplitting: true })` before
`react()`, and `src/routeTree.gen.ts` is generated. No build changes are
needed; just remember the rule: write plain route files, never
`lazyRouteComponent`.

## Step 2 — Registry Entries Become Files

Each `RouteDescription` becomes a route file whose `createFileRoute` path
matches its `path` field, nested under the existing auth layout. Using the
app's folder-based naming:

```text
{ path: '/search', id: 'Waste search', icon: SearchLocate,
  component: withLazyLayout(WasteSearchPage), isSideMenu: true, protected: true }
```

becomes this file — **to be created**; `frontend_old/src/routes/_authenticated/search.tsx`
does not exist in the tracked tree yet, and the snippet below is the
migration's target content, not a quote from disk:

```typescript
// frontend_old/src/routes/_authenticated/search.tsx  ← create this file
import { createFileRoute } from '@tanstack/react-router';
import { SearchLocate } from '@carbon/icons-react';

import { WasteSearchPage } from '@/pages/WasteSearch';

export const Route = createFileRoute('/_authenticated/search')({
  staticData: { breadcrumb: 'Waste search', isSideMenu: true, icon: SearchLocate },
  component: WasteSearchPage,
});
```

The component itself lives in `src/pages/<PageName>/index.tsx` — the route
file imports it and never holds JSX (see
[Route Files vs Pages](File-Based-Routing)). `protected: true` needs no marker — nesting under `_authenticated` **is** the
auth gate. Delete the `lazyRouteComponent` calls and every `withLazyLayout`
wrapper; autoCodeSplitting splits route modules, and `_authenticated.tsx`
already supplies the shell. Dynamic paths map directly:
`/reporting-units/$ruId` → `_authenticated/reporting-units/$ruId.tsx` (dots
only on the final segment).

## Step 3 — HOC Guards Become Layout Routes and `beforeLoad`

The guard chain collapses into pathless layouts, each with a `beforeLoad`
that redirects **before any component mounts** — no more
render-overlay-then-navigate cycles:

```text
frontend_old/src/routes/
├── __root.tsx                  # notFoundComponent stays here
├── index.tsx                   # landing; public-only → beforeLoad
├── _authenticated.tsx          # auth gate — gains beforeLoad
└── _authenticated/
    ├── _admin.tsx              # ADMIN role gate (shipped — see RBAC page)
    ├── _admin/
    │   └── users.tsx        # flag-gated layout (shipped) → users/index.tsx
    ├── _offline.tsx            # offline-only subtree — shipped (was withOfflineSupport)
    └── search.tsx              # ← target state; the file is created in Step 2
```

Every entry above marked *shipped* exists in `frontend_old` today.
`search.tsx` does not: it is the file Step 2 creates out of the reference
app's `/search` registry entry, and it appears in this tree as the target
state, not the current one.

`_authenticated.tsx` keeps its `useEffect` guard for now but moves the
decision into `beforeLoad`, reading auth from **router context** (passed
through `createAppRouter` from the `AuthProvider` in `main.tsx`):

```typescript
beforeLoad: ({ location, context }) => {
  if (!context.auth.isLoading && !context.auth.user) {
    persistRedirectUrl(`${location.pathname}${location.searchStr ?? ''}`);
    throw redirect({ to: '/login' }); // external IdP URL — documented cast if needed
  }
},
```

`throw redirect()` never paints the child route — this replaces the
`useLayoutEffect` + `<Loading>` pattern in every reference guard.

## Step 4 — Roles

**Shipped.** Role sources differ from the reference: nr-waste-plus uses FAM
role assignments; `frontend_old` reads roles from the Keycloak
`realm_access.roles` claim through the seam in `auth/roles.ts`
(`extractRoles` / `hasRole`) and the `useRoles()` hook. Any-of matching runs
in a **single pathless layout** — `_authenticated/_admin.tsx` — with a
`useEffect` redirect to `/unauthorized` (hook-based auth state means this
gate cannot live in `beforeLoad`). See
[RBAC Role-Based Layouts](Routing-Planned-RBAC-Layouts) for the shipped
implementation and tests.

Converted nr-waste-plus role gates nest under that same layout (add another
pathless layout for a different tier). Keep `/unauthorized` **outside** the
gate so denied users can reach it.

> **Naming trap:** `_authenticated._roles.admin.tsx` would add a real `/admin`
> URL segment — dots after a pathless prefix are still path segments. Use one
> pathless layout per tier.

## Step 5 — Feature Flags

**Shipped** in `frontend_old` (see
[Route Feature Flags](Routing-Planned-Route-Feature-Flags)): `withFeatureFlag`
became a fail-closed `beforeLoad` on the users section layout that reads the
**tenant** flag (not a build-time env flag) — flags are per-tenant
(`tenant/features.ts`, resolved in `main.tsx` before the router is created,
riding on router context since Head/Doc-Title Sync):

```typescript
beforeLoad: ({ context }) => {
  if (!context.tenant?.features?.[FEATURES.USER_MANAGEMENT]) throw notFound();
},
```

A converted app replicates the same shape: `FEATURES` constants (never raw
strings), the gate on the section layout (never inside the RBAC guard), and
the root `notFoundComponent` rendering the 404 so a disabled feature looks
like a missing page — same user-visible behavior as the reference
(`nr-waste-plus` `withFeatureFlag.tsx`, the pattern source).

## Step 6 — Offline Support

**Shipped** in `frontend_old`. `withOfflineSupport` became a
connectivity-aware pathless sub-layout under the auth layout — the HOC's
`useLayoutEffect` redirect (after first paint) replaced by a deterministic
pre-render gate:

```typescript
// frontend_old/src/routes/_authenticated/_offline.tsx
export const Route = createFileRoute('/_authenticated/_offline')({
  staticData: { offlineOnly: true },
  beforeLoad: () => {
    if (onlineStore.getState().isOnline) {
      throw redirect({ to: '/dashboard', replace: true });
    }
  },
  component: () => <Outlet />,
});
```

Offline-only routes nest under it and inherit `offlineOnly`; the side nav
filters entries by connectivity with the reference's own `getMenuEntries`
rule. A converted app copies the rest of the queue layer too —
`offline/onlineStore.ts` (the module-level store `beforeLoad` reads
synchronously), `offline/queueStore.ts` (IndexedDB with memory fallback;
headers never captured), `offline/replay.ts` (plain-fetch sender that
bypasses the pipeline, ordered drain, first-failure stop),
`http/middlewares/offline.ts` (first middleware in the stack), and the
hand-rolled `public/sw.js` + `public/manifest.json` with
`registerServiceWorker()` in `main.tsx` — no PWA plugin. Full delivery and
the deviation set:
[Offline and PWA Route Gating](Routing-Planned-Offline-PWA-Route-Gating).

## Step 7 — Delete `inTreePaths.ts`

Delete the module and `navigateInTree()`; replace each call with plain
`useNavigate()`. Guards import `redirect`/`navigate` values, never the route
tree, so the circular import that forced the union type disappears. The
reference's `as any` casts go with it — `Register` makes `to: '/search'`
fully typed. Keep an explanatory comment where a destination genuinely is
outside the tree (the external `/login`).

## Step 8 — Redirect Storage and Hardening

**Shipped.** `frontend_old`'s `-redirectStorage.ts` mirrors the reference
module and now also carries the guard:

1. Persistence writes `` `${pathname}${searchStr}` `` in
   `_authenticated.tsx` — search params survive login.
2. The landing restore only navigates through `getSafeRedirectTarget`:
   non-`/` values, `//` protocol-relative values, absolute URLs (any origin),
   and self-loops on the restore route are all rejected, with `/dashboard` as
   the fallback.

Reference implementation and tests:
[Redirect Hardening](Routing-Planned-Redirect-Hardening).

## Step 9 — Router Defaults and Context

Context, the global pending defaults, the global error boundary, and intent
preloading are all **shipped** in `frontend_old/src/router.tsx` —
`{ queryClient }` on context, `defaultPendingComponent` with
`defaultPendingMs: 250` / `defaultPendingMinMs: 300`,
`defaultErrorComponent: GlobalErrorPage` (overridable per route), and
`defaultPreload: 'intent'` with `defaultPreloadStaleTime: 30_000`. A
converted app copies the same block:

```typescript
export const createAppRouter = (context: AppRouterContext) =>
  createRouter({
    routeTree,
    context,                 // shipped: { queryClient }; tenant/auth accessors come later
    defaultPendingComponent: () => <Loading withOverlay />,  // shipped
    defaultErrorComponent: GlobalErrorPage,  // shipped — per-route overrides optional
    defaultPreload: 'intent',  // shipped — hover warms loaders; copy defaultPreloadStaleTime too
    defaultPreloadStaleTime: 30_000,  // shipped
  });
```

`main.tsx` already builds the `AuthProvider`; the QueryClient now flows into
the factory, with an auth snapshot and the resolved tenant to follow when
their features ship. `AppRouter.tsx`-style
wrappers are unnecessary — `main.tsx` mounts `RouterProvider` directly. Route
telemetry is **shipped** (Feature #14) and attaches in `main.tsx` between the
factory call and the first render — `attachRouteTelemetry(router, { tenant:
tenant.subdomain })`; a converted app copies that one line (typed lifecycle
events, pathnames-only payload; see [Route-Change Telemetry](Routing-Planned-Route-Telemetry)).

## Step 10 — Side-Nav and Doc Titles

- The reference registry fields (`icon`, `isSideMenu`, roles, flags) **ship
  as per-route `staticData`** (typed via the `StaticDataRouteOption`
  module augmentation in `routes/-nav.ts`); the side nav
  (`components/layouts/SideNavLayout.tsx`) consumes
  `components/layouts/useNavEntries.ts`, which projects the registered
  tree — `router.routesById`, not `matches` — and filters by inherited
  roles, the tenant flag, and (shipped with Feature #15) connectivity —
  the `offlineOnly`/`offlineReady` axis, the one field left over at the
  registry's flip. Full
  delivery: [Side-Nav Registry](Routing-Planned-Side-Nav-Registry).
- Doc titles are **shipped**: per-route `head:` using `pageHead(title,
  match.context)` (`routes/-head.ts`), `<HeadContent />` in the root route,
  and the tenant base title fed through router context; the boot-time
  `document.title` line in `main.tsx` is gone. A converted app replicates
  the same shape — note the installed router's `head` receives **no
  `context` prop**; reach router context via `match.context`. Full detail:
  [Head/Doc-Title Sync](Routing-Planned-Head-Doc-Title-Sync).

## Migration Checklist

- [ ] One file per registry entry under `frontend_old/src/routes/`; lazy boilerplate deleted
- [ ] `_authenticated.tsx` guard moved to `beforeLoad`; redirect persists path + search
- [ ] `_admin` role layout (shipped); `/unauthorized` reachable outside the gate
- [ ] Tenant-flag `beforeLoad` gates throwing `notFound()` — **shipped** (users section layout; fail-closed, see Route Feature Flags)
- [ ] `_offline` sub-layout — **shipped** (pathless `beforeLoad` gate, queue + ordered replay, hand-rolled `sw.js`/manifest; see Offline and PWA Route Gating); `getSafeRedirectTarget` — **shipped** (`-redirectStorage.ts`); `isOAuthCallback` deliberately **not** ported (see Redirect Hardening)
- [ ] `inTreePaths.ts` deleted; no `as any` navigation casts remain
- [ ] `createAppRouter` carries context (queryClient, tenant, auth) and router defaults — pending/error/preload options all shipped; copy the block incl. `defaultPreload: 'intent'` + `defaultPreloadStaleTime` (see Step 9)
- [ ] `attachRouteTelemetry(router, { tenant })` in `main.tsx` — after `createAppRouter`, before the first render; one `route_change` per settled href, pathnames only — **shipped** (see Route-Change Telemetry)
- [ ] Side-nav reads `staticData` via the registry — **shipped** (`router.routesById`, inherited roles, flag filter; see Side-Nav Registry); doc titles via `head:` — **shipped** (`match.context`, `<HeadContent />`; see Head/Doc-Title Sync)
- [ ] Breadcrumb labels declared as `staticData.breadcrumb` on page routes; trail mounted once in the shell — **shipped** (`matches`-derived, single-crumb trails hidden; see Breadcrumbs)
- [ ] Unit tests re-pointed: route files export `Route`, guards are now `beforeLoad` — test them as functions, not render cycles
- [ ] Secondary consumer (`frontend/`) untouched
