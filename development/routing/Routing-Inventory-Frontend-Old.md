---
type: Reference
title: Routing Inventory — frontend_old
description: Current routing state of the auth app — OIDC guard layout, public-only landing, redirect storage, auth-aware 404, tenant feature flags, route telemetry, offline mutation queue, hand-rolled PWA shell, and the DEV-only routing devtools dock
last_updated: '2026-10-12'
---

# Routing Inventory — frontend_old

> **Framing:** this app is the **single implementation target** for all
> routing features — auth/RBAC (already present) plus every framework feature
> from the [planned stubs](Routing-Planned-Index). It doubles as the reference
> codebase for converting nr-waste-plus. Everything below is current state:
> the fifteen-feature routing series completed with offline/PWA route gating
> (Feature #15), plus one post-plan addition — the DEV-only devtools dock
> (Feature #16).

The auth app (`frontend_old/`) owns every authentication-related routing
behavior in mono-blocks. All files cited below live in `frontend_old/src/`
unless marked otherwise.

## Router Setup

`router.tsx` exports a **factory**, not a singleton:

```typescript
export const createAppRouter = (context: AppRouterContext) =>
  createRouter({
    routeTree,
    context,
    scrollRestoration: true,
    defaultPendingComponent: () => <Loading withOverlay description="Loading…" />,
    defaultPendingMs: 250,
    defaultPendingMinMs: 300,
    defaultPreload: 'intent',
    defaultPreloadStaleTime: 30_000,
    defaultViewTransition: { types: viewTransitionTypes },
  });
```

Router context carries `{ queryClient }` (declared in `routerContext.ts`,
attached via `createRootRouteWithContext` on the root route), the global
pending defaults are set, `defaultErrorComponent` is
`GlobalErrorPage`, scroll restoration is on via `scrollRestoration: true`
(Feature #10 — browser Back/Forward restores the previous offset; fresh
navigations start at the top), and intent preloading is on via
`defaultPreload: 'intent'` with a 30s reuse window (Feature #12 — hovering a
`Link` warms its route's loader; the clicked navigation resolves from the
query cache), and view transitions are on via
`defaultViewTransition: { types: viewTransitionTypes }` (Feature #13 — path
navigations cross-fade via `document.startViewTransition` where the browser
supports it; reduced-motion and search/hash-only changes swap instantly). The
optional `tenant` field (since Head/Doc-Title
Sync)
feeds the tenant-aware base document title through `match.context` in each
route's `head()`.

`main.tsx` resolves the tenant **before** mounting:

```text
resolveTenant() → applyTenantTheme/applyTenantTypography → createOidcConfig(tenant)
→ setDefaultTokenProvider(...) → createAppRouter({ queryClient, tenant })
→ attachRouteTelemetry(router, { tenant: tenant.subdomain,
    transport: import.meta.env.DEV ? telemetryRecorder : consoleTransport })
→ registerServiceWorker() · replayPending(defaultQueueStore, createFetchSender(tokenProvider))
  · startReplayOnReconnect(defaultQueueStore, sender)
→ render: TenantProvider → AuthProvider → QueryClientProvider → RouterProvider
```

The telemetry attach sits between the factory and the render — outside React,
so the initial navigation is observed too (Feature #14 — route telemetry;
see [Route-Change Telemetry](Routing-Planned-Route-Telemetry)). Its
`transport` is a ternary: DEV builds attach `telemetry/telemetryRecorder.ts`
(a 25-event ring feeding the devtools inspector's Telemetry section, which
still delegates to the console), production keeps the plain
`consoleTransport` stub — the pluggable seam Feature #14 shipped, used by
post-plan Feature #16, see [NR Route Devtools](Routing-Planned-NR-Route-Devtools). The offline
block sits between telemetry and render — all three calls fire-and-forget,
and the replay sender reuses the same `tokenProvider` const as the API
pipeline (Feature #15 — see [Offline and PWA Route
Gating](Routing-Planned-Offline-PWA-Route-Gating)).

`resolveTenant` (`tenant/resolveTenant.ts`) reads `/tenants.json` and maps
`*.localhost` subdomains to tenant configs.

## Route Files

Folder-based nesting under one pathless auth layout — each layout file sits
beside its same-named folder, with nested pathless layouts: `_admin` (roles)
and `_offline` (connectivity).
Since the pages split, page-bearing route files are thin wiring
(`createFileRoute` + options + page import, 9–45 lines); page HTML lives in
`src/pages/`:

| File | Role |
|---|---|
| `routes/__root.tsx` | Root route + auth-aware `notFoundComponent` (branded `NotFoundPage` in the AppShell) + global `auth:unauthorized` listener (component inline); hosts the DEV-only devtools dock mount — `ShowDevtools = import.meta.env.DEV && import.meta.env.MODE !== 'test' ? lazy(() => import('../DevTools')) : null`, rendered in **both** `RootRoute` and `NotFoundFallback` branches (post-plan #16) |
| `routes/index.tsx` | Landing wiring — 11 lines, `component: LandingPage` |
| `routes/_authenticated.tsx` | Pathless auth-guard layout wrapping `AppShell` + `Outlet` (component inline) |
| `routes/_authenticated/dashboard.tsx` | Dashboard wiring — `staticData.nav` (Dashboard, Home, order 10) + loader + `component: DashboardPage` |
| `routes/_authenticated/_admin.tsx` | Pathless ADMIN role layout (redirects denials to `/unauthorized`), component inline; `REQUIRED_ROLES` also feeds `staticData.roles` |
| `routes/_authenticated/_admin/users.tsx` | Section layout — flag-gated `beforeLoad` (fail-closed `notFound()` on `FEATURES.USER_MANAGEMENT`) + `<Outlet />` (URL `/users`); `staticData` declares the Users nav entry, the same flag, and the `Users` breadcrumb label |
| `routes/_authenticated/_admin/users/index.tsx` | Users list wiring — 45 lines: `validateSearch` schema + `loaderDeps` + `deps`-based loader + `errorComponent` + `head` + `component: UsersPage` (route id `…/users/`) |
| `routes/_authenticated/_admin/users.invite.tsx` | Invite wiring — 9 lines, `component: InviteUserPage` (URL `/users/invite`); `staticData.breadcrumb: 'Invite user'` |
| `routes/_authenticated/unauthorized.tsx` | Access-denied wiring — `component: UnauthorizedPage`, outside the role gate |
| `routes/_authenticated/devtools.tsx` | `/devtools` wiring — DEV-only inspector route: `beforeLoad` throws `notFound()` when `!import.meta.env.DEV` (production visitors land on the branded fallback — Catch-All 404 doctrine), `pageHead('Route Devtools')`, `component: TanStackNrRouteDevtoolsPanel`; deliberately declares **no `staticData.nav`** — invisible to the registry menu, reach by URL (post-plan #16) |
| `routes/_authenticated/$.tsx` | Splat catch-all (id `/_authenticated/$`) — unknown authenticated URLs render the branded `NotFoundPage` inside the AppShell; static routes outrank it |
| `routes/_authenticated/_offline.tsx` | Pathless connectivity gate — `beforeLoad` redirects online users to `/dashboard` (`replace`); one `OFFLINE_ONLY` const feeds both the gate and `staticData.offlineOnly`; component inline |
| `routes/_authenticated/_offline/outbox.tsx` | `/outbox` wiring — nav entry (Outbox, `CloudUpload`, order 30) + `pageHead` title; `offlineOnly` is **not** re-declared, it inherits from the gate |
| `routes/-redirectStorage.ts` | Non-route helper (dash prefix keeps it out of codegen) |
| `routes/-loaderRedirect.ts` | Non-route helper — HTTP 401 → redirect for route loaders (dash prefix) |
| `routes/-nav.ts` | Non-route helper (dash prefix keeps it out of codegen) — `RouteNavMeta`/`NavMenuItem`/`FeatureFlagName` types + `StaticDataRouteOption` augmentation (`nav`/`breadcrumb`/`roles`/`featureFlag`/`offlineOnly`/`offlineReady`) for the side-nav registry, breadcrumbs, and the connectivity filter |
| `routes/-registryVerdicts.ts` | Non-route helper (dash prefix, sibling of `-nav.ts`) — pure `buildRegistryVerdicts`: per-axis flag/roles/connectivity verdicts for every nav-declaring route (`AxisVerdict { state, pass }`, visible = all pass); imports the side-nav registry's own helpers (`requiredRoles`, `inheritFlag`, `isFeatureEnabled`) so the inspector can never drift from the live menu (post-plan #16); colocated `-registryVerdicts.unit.test.ts` is codegen-invisible twice over — hyphen prefix plus `routeFileIgnorePattern` |
| `telemetry/routeTelemetry.ts` | Non-route module (outside `routes/`) — `attachRouteTelemetry` on typed lifecycle events: keyed `onBeforeNavigate`→`onRendered` timing, href dedupe, one `route_change` per settled destination, pathnames-only payload via pluggable `TelemetryTransport` — production attaches `consoleTransport`, DEV attaches the `telemetryRecorder` ring below (post-plan #16); colocated unit test (Feature #14) |
| `telemetry/telemetryRecorder.ts` | Non-route module — DEV telemetry transport: 25-event ring (oldest evicted) with stable snapshot identity, `subscribe`/`getSnapshot`/`clear` as an external store, every send delegates to `consoleTransport` so the console log never changes; attached in `main.tsx` only when `import.meta.env.DEV` (post-plan #16); colocated unit test |
| `DevTools.tsx` | Non-route module (src root) — the DEV-only TanStack Devtools dock: v2 shell (`config` bottom-right + `hideUntilHover`) with three plugins — stock Router panel (explicit `router` prop), stock Query panel, custom NR inspector (`defaultOpen`); flat name/shape parity with nr-waste-plus's `src/DevTools.tsx` (JSDoc records the mount-site and router-shape deltas); lazy target of the `__root` mount gate, never a production build edge (post-plan #16) |
| `offline/onlineStore.ts` | Non-route module — connectivity store outside React: `navigator.onLine` init, window `online`/`offline` listeners with change-only notification, `useOnlineMode` via `useSyncExternalStore`; `beforeLoad` reads `getState()` synchronously |
| `offline/queueStore.ts` | Non-route module — mutation queue: `QueueItem` (url/baseURL/method/params/data/queuedAt — **never headers**); memory core with cached-snapshot identity; IndexedDB store with live mirror + hydrate-once guard; `defaultQueueStore` picks IDB where present, memory otherwise |
| `offline/replay.ts` | Non-route module — `createFetchSender` (plain fetch, re-minted bearer — bypasses the pipeline on purpose), `replayPending` (capture order, first failure stops the drain), `startReplayOnReconnect` (OFFLINE → ONLINE transitions only) |
| `offline/registerServiceWorker.ts` | Non-route module — one failure-tolerant `registerServiceWorker()` call; swallowed rejections; returns success |
| `http/middlewares/offline.ts` | Offline capture middleware — **first in `standardStack`** (before auth spends a token fetch): online → pass-through; offline safe methods → pass through (reads fail loudly); offline mutations → queue + synthetic `202` with `meta.offlineQueued` |
| `public/sw.js` | (in `public/`) hand-rolled service worker — shell precache, navigations network-first with shell fallback, same-origin assets network-first cache-fill, non-GET/cross-origin untouched, activate purges old caches, `skipWaiting`; the `pwaAssets` test asserts it stays plugin-free |
| `public/manifest.json` | (in `public/`) static installable metadata — name, `/` start_url + scope, `standalone`, two SVG icons; deliberately **no** `theme_color` (tenant colors are runtime); linked from `index.html` |

## Pages

Page components live beside their colocated tests, one folder each:

| File | Role |
|---|---|
| `pages/LandingPage/index.tsx` | Landing UI (`SignInPanel` subcomponent) + public-only and post-login restore effects; colocated test |
| `pages/DashboardPage/index.tsx` | Dashboard UI; reads loader data via `getRouteApi` |
| `pages/UsersPage/index.tsx` | Users table with status and role modals; reads loader data via `getRouteApi` |
| `pages/InviteUserPage/index.tsx` | Invite form (exported component) |
| `pages/UnauthorizedPage/index.tsx` | Access-denied tile; colocated test |
| `pages/NotFoundPage/index.tsx` | Branded "Page not found" tile (tenant display name, dashboard link) — single UI for the catch-all and the root fallback; colocated test |
| `pages/OfflineOutboxPage/index.tsx` | Offline-only queue view — `useSyncExternalStore` over the queue store directly (no loader, no network), injectable store prop; calm empty state, mutations oldest first; colocated test |
| `pages/TanStackNrRouteDevtoolsPanel/index.tsx` | NR routing inspector — five sections (tenant context, detected matches with per-match `staticData` summaries, nav registry verdicts, offline queue, telemetry ring); one page, two hosts (the `/devtools` route and the dock plugin), reads the router from context, re-renders on lifecycle-event bumps, `safeJson`-guarded output; colocated route-render test (post-plan #16) |

## The Auth Guard Layout

`routes/_authenticated.tsx` runs the guard in a `useEffect` inside the
component (not `beforeLoad`):

- `auth.isLoading` → Carbon `<Loading withOverlay>`.
- Unauthenticated → `persistRedirectUrl(\`${pathname}${searchStr}\`)` then
  `signinRedirect()` — **path AND query string** are persisted (search-param
  persistence landed with redirect hardening). Skips persistence when already
  on `/login`.
- Authenticated → `<AppShell><Outlet /></AppShell>`.

`AppShell` (`components/AppShell.tsx`) is a deprecated re-export of
`components/layouts/AppShellRouter`, which picks `SideNavLayout` or
`TopNavLayout` from the tenant's `layout` setting.

## Post-Landing Redirect

`pages/LandingPage/index.tsx` is the landing page and the OIDC return point
(the route file `routes/index.tsx` is 8 lines of thin wiring):

- Public-only: a second `useEffect` sends authenticated users to `/dashboard`.
- Restoration: `readPersistedRedirect()` → `getSafeRedirectTarget(...)` →
  `clearPersistedRedirect()` → `navigate({ to: target as never, replace: true })`.
  The stored value is **sanitised** — path-only policy rejects absolute URLs
  (any origin), protocol-relative `//` values, and the `/` / `/dashboard`
  targets themselves; invalid values fall back to `/dashboard`. The
  implementation: [Redirect Hardening](Routing-Planned-Redirect-Hardening).
- A `useRef(false)` flag makes the redirect logic run once per mount.

## Redirect Storage

`routes/-redirectStorage.ts` — `persistRedirectUrl` / `readPersistedRedirect` /
`clearPersistedRedirect` over `sessionStorage['redirectAfterLogin']`, each
wrapped in try/catch for private-browsing failures, plus
`getSafeRedirectTarget`, the open-redirect guard used by the landing restore.
The three storage helpers mirror the reference app's
`src/routes/redirectStorage.ts` (duplicated module; the mono-blocks copy is
renamed with the dash prefix so it does not generate a route) — the guard and
its deliberate `isOAuthCallback` omission are covered under
[Redirect Hardening](Routing-Planned-Redirect-Hardening).

## Auth-Aware 404

`routes/__root.tsx` registers `notFoundComponent: NotFoundFallback`:

- Unauthenticated → `signinRedirect()` (docstring says "redirects to `/`";
  the code actually calls `auth.signinRedirect()` directly).
- Authenticated → the branded `pages/NotFoundPage` wrapped in
  `<AppShell>` — the fallback supplies the shell itself because an
  explicit `throw notFound()` renders in place of the matched subtree
  (parent layouts unmount — proven in `__root.unit.test.tsx`, see
  [Catch-All Branded 404](Routing-Planned-Catch-All-404)).

The former "JSDoc claims AppShell but the code returns a bare
`<div>`" drift is **resolved**: JSDoc corrected and code wrapped
(Feature #8). Unknown URLs never reach the fallback — the
`_authenticated/$.tsx` catch-all claims them inside the shell.
Since post-plan #16 the fallback also re-renders the lazy DEV-only
devtools dock inside its AppShell: a thrown `notFound()` replaces the
subtree, so without the second mount the dock would vanish exactly on
the flag-off URLs where its verdicts view helps most.

The root route also listens for the `auth:unauthorized` global event
(dispatched by the API layer on HTTP 401) and calls `signinRedirect()`.

## Tenant Feature Flags

- `tenant/features.ts` — `FEATURES.USER_MANAGEMENT = 'userManagement'`.
- `tenant/useFeature.ts` — `isFeatureEnabled(tenant, name)` is the pure,
  fail-closed check (`tenant?.features?.[name] ?? false`); `useFeature(name)`
  and the side-nav registry's flag filter both run through it.
- **Two enforcement points, one flag**: the users section layout gates the
  route (`beforeLoad` → `notFound()`, shipped with
  [Route Feature Flags](Routing-Planned-Route-Feature-Flags)) and the
  side-nav registry hides the Users menu entry
  ([Side-Nav Registry](Routing-Planned-Side-Nav-Registry)).

## Roles

Roles are now claim-based and gate routes. `auth/roles.ts` normalizes
`realm_access.roles` from the Keycloak token (`ADMIN`, `VIEWER`, `AUDITOR`,
`SUBMITTER` — the single IdP seam), `auth/useRoles.ts` exposes them to
React, and the pathless layout `routes/_authenticated/_admin.tsx` gates the
users pages behind ADMIN with a redirect to `/unauthorized`
(`routes/_authenticated/unauthorized.tsx` wires it, reachable outside the
gate; the tile renders from `pages/UnauthorizedPage/index.tsx`). The
legacy `ADMIN`/`MEMBER` constants in the users-page UI are the *assignable*
roles for inviting users — a different concept from session roles. The
`REQUIRED_ROLES` constant in `_admin.tsx` also feeds `staticData.roles`, so
side-nav entries under the layout inherit the requirement from the gate.
Full
detail: [RBAC Role-Based Layouts](Routing-Planned-RBAC-Layouts).

## Side-Nav Registry

`components/layouts/SideNavLayout.tsx` renders its menu from
`components/layouts/useNavEntries.ts` — the hardcoded link list is gone.
Each route declares `staticData.nav` (label, Carbon icon, order; presence
is the visibility axis), and the hook projects **`router.routesById`**
(the full registered tree — `matches` only holds the current branch, so it
cannot back a menu) through `buildNavEntries`, filtering by the tenant
flag (`isFeatureEnabled`), by roles inherited from the enforcing
layout's `staticData.roles`, and — since Feature #15 — by connectivity:
`isOnline` hides `offlineOnly` entries, offline keeps only
`offlineReady || offlineOnly` (inherited through the parent chain like
roles). On the live tree an offline ADMIN's menu is exactly `['Outbox']`.
`TopNavLayout` has no nav menu — documented
exemption. Full detail, including the doctrine and the deviation set:
[Side-Nav Registry](Routing-Planned-Side-Nav-Registry) and
[Offline and PWA Route Gating](Routing-Planned-Offline-PWA-Route-Gating).

## Offline and PWA

Feature #15 shipped the two-layer architecture the stub promised, exactly
as decided: **route gating** — module-level `onlineStore` (outside React so
`beforeLoad` reads it synchronously), the pathless `_offline` group whose
`beforeLoad` redirects online users, and the registry's connectivity axis —
and a **hand-rolled PWA shell** (`public/sw.js` + `public/manifest.json`,
`vite-plugin-pwa` forbidden and test-enforced). Mutating requests captured
offline live in the queue store (IndexedDB with memory fallback, headers
never stored); replay drains in capture order through a plain-fetch sender
that bypasses the middleware pipeline, stopping at the first failure. The
Outbox page is the first child of the gate. Full detail:
[Offline and PWA Route Gating](Routing-Planned-Offline-PWA-Route-Gating).

## Route Loaders

Dashboard and users fetch through route `loader`s that read the QueryClient
from router context — `queryClient.query({ ...queryOptions, staleTime: 'static' })`
chained with `redirectOnUnauthorized` (`routes/-loaderRedirect.ts`), so a
cold unauthenticated hit redirects to `/` instead of erroring. Pages read
loader data with `getRouteApi('<route-id>').useLoaderData()` (the route file
imports the page, so the reverse import would be circular; the users index
route's id carries a trailing slash — `…/users/`); no page-level
fetching remains on those two routes. The users loader takes its page from
`deps` — `loaderDeps` projects the validated search
(`validateSearch`, Standard Schema zod, no adapter); loaders in this router
version have no `search` field
([details](Routing-Planned-Validate-Search-Zod)). Query keys are token-free
(`['me']`, `['users', page, size]`). Full
detail: [Route Loaders and Pending States](Routing-Planned-Route-Loaders).

## Router Defaults

Global pending overlay: `defaultPendingComponent` (Carbon
`<Loading withOverlay description="Loading…" />`), `defaultPendingMs: 250`,
`defaultPendingMinMs: 300`. Global error boundary: `defaultErrorComponent` =
`GlobalErrorPage` (`pages/GlobalErrorPage/index.tsx` — retry via router
`reset`, dev-only stack trace), overridable per route (users sets its own).
Intent preloading: `defaultPreload: 'intent'` +
`defaultPreloadStaleTime: 30_000` (Feature #12 — hover warms the loader,
click resolves from the query cache; the `preload: false` per-route opt-out
seam is documented in the router comment, unused today). View transitions:
`defaultViewTransition: { types: viewTransitionTypes }` (Feature #13 — the
types function returns `[]` for path changes (browser default cross-fade),
`false` for reduced-motion or search/hash-only changes; the post-OIDC
landing→app redirect opts out per-navigation with `viewTransition: false`).
