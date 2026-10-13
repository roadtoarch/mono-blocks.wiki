---
type: Guide
title: File-Based Routing
description: How TanStack Router file-based routing works in mono-blocks — file naming, routeTree.gen.ts codegen, the Vite plugin, typed navigation, and per-route APIs
last_updated: '2026-10-12'
---

# File-Based Routing

All routes in the mono-blocks codebase are generated from files under
`src/routes/`. You never edit `routeTree.gen.ts` and never assemble routes by
hand. This page is the conventions guide; the
[Inventory pages](Routing-Overview) record where each convention is currently
exercised. Code snippets are drawn from both consuming apps — the conventions
are identical in each.

## The Codegen Loop

1. The `@tanstack/router-plugin` Vite plugin scans `src/routes/` and writes
   `src/routeTree.gen.ts`. Never edit it: it is tracked in git in the
   secondary consumer (`frontend/src/routeTree.gen.ts`) but ignored on disk
   in `frontend_old` — regenerate, don't commit, there.
2. `main.tsx` imports `routeTree` from `./routeTree.gen` and passes it to
   `createRouter`.
3. The `Register` module augmentation binds the generated tree to TypeScript,
   so `Link`, `useNavigate`, `useParams`, and `useSearch` are typed against
   every known route.

Plugin order in `vite.config.ts` matters — the router plugin must run before
`react()` so route modules are transformed after codegen:

```typescript
plugins: [
  tanstackRouter({
    target: 'react',
    autoCodeSplitting: true,
    // Colocated `*.unit.test.{ts,tsx}` files sit beside their route
    // files by convention but are not routes themselves.
    routeFileIgnorePattern: '.*\\.unit\\.test\\.[jt]sx?$',
  }),
  react(),
],
```

`autoCodeSplitting: true` makes the plugin split every route module into its
own chunk automatically. **Do not add `lazyRouteComponent` or manual
`<Suspense>` wrappers** — that pattern belongs to the code-based reference app
and is redundant here (the plugin forbids manual lazy calls in route files).

**`routeFileIgnorePattern` exists because of our colocated-tests doctrine.**
The convention puts `*.unit.test.{ts,tsx}` files beside their route files
inside `src/routes/`, and the router generator treats every file there as a
route — warning on any file that lacks a `Route` export. The ignore pattern
keeps test files out of codegen. The plugin also suggests renaming test files
with a dash prefix (`-users.unit.test.tsx`) to make them non-routes; that was
**rejected** — it breaks the colocated naming convention shared with page and
module tests. Same reasoning as the dash prefix for helpers: the prefix marks
things that *belong* in `routes/` but are not routes — for tests, the ignore
pattern achieves that without renaming.

## File Naming Conventions

Examples below assume files under `src/routes/` and draw from either consuming
app.

| File | URL path | Notes |
|---|---|---|
| `__root.tsx` | (root) | Double underscore — root route, renders `<Outlet />`; hosts global listeners, `notFoundComponent`, defaults |
| `index.tsx` | `/` | Index route of its parent |
| `_app.tsx` | — | Pathless layout: `_` prefix means no URL segment; wraps children in `AppShell` |
| `_app/customers/index.tsx` | `/customers` | Folder + index file |
| `_app/customers/$id.tsx` | `/customers/$id` | `$` prefix — dynamic path parameter; read via `Route.useParams()` |
| `_app/customers/$id.edit.tsx` | `/customers/$id/edit` | Dot on the final segment only — each dot is a URL segment |
| `_app/customers/new.tsx` | `/customers/new` | Static leaf in a folder |
| `_authenticated/$.tsx` | catch-all under `/` | `$` alone — splat route: claims any URL under its parent that no static route claims (static routes outrank it); lives **inside** the layout's folder, not beside it |
| `-redirectStorage.ts` | — | Dash prefix — module in the routes folder that generates **no** route |

Our convention is **folder-based nesting** — the same style `frontend` already
exercises with `_app/`:

- **Layout file beside its same-named folder** — `_authenticated.tsx` sits
  next to `_authenticated/`, `_app.tsx` next to `_app/`. The layout guards or
  wraps everything inside its folder and renders an `<Outlet />`.
- **Dots only on the final segment** — `_admin/users.invite.tsx`,
  `$id.edit.tsx`. Never dot-extend a pathless prefix (see the `_roles.admin`
  trap in the Layout Nesting section below).
- **Tests colocated** — `*.unit.test.tsx` next to the file under test
  (`_authenticated.unit.test.tsx`, `_admin.unit.test.tsx`,
  `-redirectStorage.unit.test.ts`).

Route ids and URLs depend only on the id inside `createFileRoute(...)`, not on
file placement — moving a file between styles never changes its URL.

### Dash-Prefix Non-Route Modules

A file whose name starts with `-` is excluded from route generation. This is
how `frontend_old/src/routes/-redirectStorage.ts` lives next to the routes it
serves without creating a bogus URL. Use the dash prefix for route-adjacent
helpers (redirect storage, route constants) that must sit in `src/routes/` for
cohesion.

## Route Files vs Pages

**Route files hold routing only.** Since the pages split (mirroring the
reference app's layout), a route file is `createFileRoute` + the route's
options (`loader`, `beforeLoad`, search validation) + one page import —
typically 9–45 lines (the users route was ~390 before the split; it grew
to 45 when its search schema and `loaderDeps` landed). Page HTML/JSX lives
in `src/pages/<PageName>/index.tsx`:

```typescript
// frontend_old/src/routes/_authenticated/_admin/users/index.tsx (45 lines)
import { UsersPage } from '../../../../pages/UsersPage';

export const Route = createFileRoute('/_authenticated/_admin/users/')({
  validateSearch: usersSearchSchema,
  loaderDeps: ({ search }) => ({ page: search.page }),
  loader: ({ context: { queryClient }, deps }) =>
    queryClient
      .query({ ...usersQueryOptions(deps.page - 1, DEFAULT_PAGE_SIZE), staleTime: 'static' })
      .catch(redirectOnUnauthorized),
  component: UsersPage,
});
```

Note the trailing slash in the id: an **index route's id ends with `/`**
(`/_authenticated/_admin/users/`, distinct from its layout's
`/_authenticated/_admin/users`) — `getRouteApi` must match it exactly.

The rules that came with the split:

1. **Routing in `routes/`, presentation in `pages/`.** If it renders
   markup, it belongs in `src/pages/<PageName>/index.tsx`.
2. **Layouts stay in `routes/`** — a guard wrapper plus `<Outlet />` *is*
   routing: `__root.tsx`, `_authenticated.tsx`, and
   `_authenticated/_admin.tsx` keep their components inline.
3. **Pages read loader data with `getRouteApi('<route-id>').useLoaderData()`**,
   never `Route.useLoaderData()` — the route file imports the page, so the
   reverse import would be circular. `getRouteApi` is TanStack's documented
   pattern for split files; `DashboardPage` and `UsersPage` both use it, each
   with a comment explaining why.
4. **Constants follow their owner** — loader-owned pagination
   (`DEFAULT_PAGE_SIZE`) stays in the route file; page-scoped constants
   (`HEADERS`, `ASSIGNABLE_ROLES`, helpers like `formatName`/`toRow`) moved
   with the page.
5. **Tests split by kind** — component tests travel with the page
   (`pages/<Name>/index.unit.test.tsx`); route tests (loader wiring, which
   reaches `Route.options.loader`) stay beside the route file
   (`routes/.../*.unit.test.tsx`).
6. **A parent route with children must render `<Outlet />`.** Mounting a
   page component directly on a route that has child routes makes the
   children match (URL changes) but never render — `/users/invite` was
   invisible for this exact reason. When a route needs both children and
   its own page content, split it: `<name>.tsx` (layout/guards, renders
   `<Outlet />`) + `<name>/index.tsx` (the page wiring, as in the example
   above). See [Route Feature Flags](Routing-Planned-Route-Feature-Flags)
   for the bug that established this rule.

## Layout Route Files Export Their Component

The export rule now applies mostly to **layouts**. The code-splitter injects
`lazyRouteComponent` into non-exported components, which breaks unit-test
module mocks of `@tanstack/react-router` — so every route file that renders
its own component exports it, and carries the `react-refresh/only-export-components`
disable (route files export both `Route` config and component by design):

```typescript
// frontend_old/src/routes/_authenticated.tsx (condensed)
export const AuthenticatedLayout = () => {
  // ... guard logic, renders <AppShell><Outlet /></AppShell>
};

export const Route = createFileRoute('/_authenticated')({
  component: AuthenticatedLayout,
});
```

Page-bearing route files export **only `Route`** — their component is
imported from `src/pages/...` — and all five rewritten files dropped the
disable as a result. Page components are exported from their page module
(`export const UsersPage = ...`) so tests can render them.

The string passed to `createFileRoute` must match the file's generated path.
The plugin rewrites it on codegen, but an incorrect literal is a review smell.

## Router Setup and Context

The implementation target creates the router through a factory, because
tenant resolution must finish before the tree mounts
(`frontend_old/src/router.tsx`):

```typescript
export const createAppRouter = (context: AppRouterContext) =>
  createRouter({
    routeTree,
    context,
    scrollRestoration: true,
    defaultPreload: 'intent',
    defaultPreloadStaleTime: 30_000,
    defaultViewTransition: { types: viewTransitionTypes },
  });

declare module '@tanstack/react-router' {
  interface Register {
    router: ReturnType<typeof createAppRouter>;
  }
}
```

`Register` gives type-safe navigation. The `context` parameter is what route
`beforeLoad`/`loader` hooks read — the QueryClient for loaders, the resolved
tenant for `head` titles and feature-flag gates (both shipped). The shape is
declared once in `src/routerContext.ts` and attached to the root route:
```typescript
// src/routes/__root.tsx
export const Route = createRootRouteWithContext<AppRouterContext>()({ /* ... */ });
```

> **Mandatory, not stylistic.** Router-core v1.170 infers loader context from
> the route tree (`InferRouterContext<TRouteTree>`), and no `RouterContext`
> interface exists in the installed types to augment — this is exactly why
> the root route must use `createRootRouteWithContext`. The context module is
> separate from `router.tsx` so route files can import it type-only without a
> runtime cycle.

Route hooks then read `context.queryClient.query(...)` without prop drilling.

*Current state:* the factory passes `{ queryClient }` context, the global
pending defaults, `scrollRestoration: true` (router-level — scroll
restoration has no per-route option in v1.170, so it has no row in the
per-route table below), intent preloading (`defaultPreload: 'intent'` +
a 30s reuse window — hover warms the loader, the click resolves from the
query cache), and view transitions (`defaultViewTransition: { types }` —
the types function cross-fades path changes, skips reduced-motion and
search/hash-only swaps, and per-navigation `viewTransition: false` opts the
auth handoff out); the secondary consumer builds its router inline in
`frontend/src/main.tsx` with `{ queryClient }` context already wired — see
the [inventories](Routing-Overview).

## Per-Route APIs (Router v1.170)

Every route file accepts these options on `createFileRoute(...)({...})`.
`loader` is live today (users index route), `validateSearch` and
`loaderDeps` are live on that same route (typed search → loader `deps`),
`errorComponent` is live (global default plus the users override),
`head` is live on all page routes
plus the root, `beforeLoad` is live as the users section's feature-flag
gate, and `notFoundComponent` is live on the root route (branded
`NotFoundPage`, shell-supplied — Feature #8). The rest arrive
with their [Planned Features](Routing-Planned-Index) stubs.

| Option | Purpose | Stub |
|---|---|---|
| `validateSearch` | Parse/validate query params — Standard Schema native (zod direct, **no adapter**); typed `useSearch()` in components, typed `search` in `Link` — live on the users index route | [Validate Search with Zod](Routing-Planned-Validate-Search-Zod) |
| `loaderDeps` | Project validated search into the loader's `deps`; JSON-hashed into the match id, so a search change re-runs the loader — live on the users index route (loaders have **no** `search` field in this version) | [Validate Search with Zod](Routing-Planned-Validate-Search-Zod) |
| `beforeLoad` | Runs before the loader — auth/role/flag/connectivity gates, redirects, `throw notFound()` — live as the users section's feature-flag gate, the `_offline` group's connectivity redirect, and a production `notFound()` on the dev-only `/devtools` route | [Route Feature Flags](Routing-Planned-Route-Feature-Flags), [RBAC Layouts](Routing-Planned-RBAC-Layouts), [Offline/PWA Gating](Routing-Planned-Offline-PWA-Route-Gating), [NR Route Devtools](Routing-Planned-NR-Route-Devtools) |
| `loader` | Fetch data before render; consumed in the page via `getRouteApi(...).useLoaderData()` | [Route Loaders](Routing-Planned-Route-Loaders) |
| `pendingComponent` | Spinner shown while the loader is pending | [Route Loaders](Routing-Planned-Route-Loaders) |
| `errorComponent` | Boundary for errors thrown in this route — live: `GlobalErrorPage` default, users route overrides | [Route Error Component](Routing-Planned-Route-Error-Component) |
| `notFoundComponent` | Boundary for `throw notFound()` markers in this subtree — live on the root route: auth-aware fallback wrapping the branded `NotFoundPage` in the AppShell (thrown `notFound()` unmounts the matched subtree, so the fallback supplies its own shell) | [Catch-All 404](Routing-Planned-Catch-All-404) |
| `head` | Declarative `<head>` meta/title from matched routes — live; router context arrives via **`match.context`** (no `context` prop), materialised by `<HeadContent />` in the root route | [Head / Doc-Title Sync](Routing-Planned-Head-Doc-Title-Sync) |
| `staticData` | Per-route typed metadata — live: `nav`/`roles`/`featureFlag` projected from `router.routesById` into the side-nav menu, joined there by the `offlineOnly`/`offlineReady` connectivity axis (inherited through the parent chain, like `roles`); `breadcrumb` projected from `matches` into the shell trail | [Side-Nav Registry](Routing-Planned-Side-Nav-Registry), [Breadcrumbs](Routing-Planned-Breadcrumbs), [Offline/PWA Gating](Routing-Planned-Offline-PWA-Route-Gating) |
| `preload` | Per-route opt-out/override of the router-level `defaultPreload` — seam live (the router default shipped), unused: no heavy/one-shot route exists yet | [Intent Preloading](Routing-Planned-Intent-Preloading) |

Execution order on every navigation:

```text
validateSearch → loaderDeps (hashes into the match id) → beforeLoad (parents before children)
  → loader (parallel, reads `deps`) → pendingComponent while pending → component
Errors at any stage → nearest errorComponent (default: GlobalErrorPage)
```

The global pending overlay does not appear immediately: `defaultPendingMs`
(250 ms) gates when it shows and `defaultPendingMinMs` (300 ms) holds it —
see [Route Loaders and Pending States](Routing-Planned-Route-Loaders).

**Splitter gotcha for `errorComponent`.** `autoCodeSplitting` wraps a route
file's `component` **and** `errorComponent` references in a `Lazy`
dynamic-import wrapper, so `Route.options.errorComponent` in a test is the
wrapper, not the component. Assert wiring on the route
(`expect(Route.options.errorComponent).toBeDefined()`) and test behavior by
importing the component from its page module —
[Per-Route errorComponent](Routing-Planned-Route-Error-Component) records the
full rule.

## Layout Nesting

Pathless layout routes compose without touching URLs:

```text
__root.tsx                            # global listeners, notFoundComponent
├── _app.tsx                          # chrome layout (frontend) — beside _app/
│   └── _app/{dashboard,customers,…}/ # children live in the same-named folder
└── _authenticated.tsx                # auth guard (frontend_old) — beside _authenticated/
    └── _authenticated/
        ├── dashboard.tsx             # → /dashboard, no role gate
        ├── unauthorized.tsx          # → /unauthorized, outside the role gate
        ├── devtools.tsx              # → /devtools — DEV-only inspector route; beforeLoad throws notFound() outside DEV; deliberately no staticData.nav
        ├── $.tsx                     # splat catch-all → branded 404 inside the shell
        ├── _offline.tsx              # connectivity gate (beforeLoad redirect)
        ├── _offline/
        │   └── outbox.tsx            # → /outbox — inherits offlineOnly
        └── _admin.tsx                # role layout — also pathless
            └── _admin/
                ├── users.tsx         # flag-gated section layout (<Outlet />)
                │   └── index.tsx     # → /users (id …/users/)
                └── users.invite.tsx  # → /users/invite
```

A layout route renders `component: AppShell` (or `<Shell><Outlet/></Shell>`)
and its children render into the nested `<Outlet />`. Guards belong in a
layout, not in each child — one check per subtree instead of one per page.
Use `beforeLoad` when the gate can read **router context** (tenants, auth
snapshots passed into `createRouter({ context })`); use a `useEffect`
redirect inside the layout component when the gate depends on React-only
state, such as `useAuth()` from react-oidc-context — `beforeLoad` cannot call
hooks. The shipped `_admin` layout follows the second pattern.

> **Warning — the `_roles.admin` trap.** A leading underscore makes the
> *segment* pathless, but dots after it are still **real path segments**.
> `_roles.admin.users.tsx` produces the URL `/admin/users`, not `/users`.
> Use a single pathless layout (`_authenticated/_admin.tsx`) with children
> like `_authenticated/_admin/users.tsx` (URL `/users`), as shipped in
> `frontend_old`. See [RBAC Role-Based Layouts](Routing-Planned-RBAC-Layouts).

## Navigation Is Typed Everywhere

Because of `Register`:

- `<Link to="/customers/$id" params={{ id }}>` — wrong paths fail `tsc`.
- `useNavigate()({ to: '/dashboard', replace: true })`.
- `useRouterState({ select: s => s.matches })` — matched route tree for
  breadcrumbs and doc titles; route telemetry (Feature #14) reads the same
  chain **outside React** via `router.state.matches` at event-emit time.

This is the reason the reference app's `inTreePaths.ts` type union and
`navigateInTree()` escape hatch are deleted during
[migration](Routing-Migration-Guide) — they exist only to work around circular
imports that file-based routing does not have.
