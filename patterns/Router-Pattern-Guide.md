---
type: Pattern
title: Router Pattern Guide
description: Self-contained, normative guide for building a file-based TanStack Router v1.170 app and bolting cross-cutting route concerns (offline gating, RBAC, redirect hardening, feature flags, telemetry) onto the router's real extension seams
last_updated: '2026-10-21'
---

# Pattern: Router Pattern Guide

> **Type:** Pattern
> **Domain:** Frontend / Routing
> **Applies to:** TypeScript, React 19, `@tanstack/react-router` v1.170
> **Enforced by:** Code review
> **Last updated:** 2026-10-21
> **Status:** Current

## Overview

This page teaches two things at once: how to stand up a file-based TanStack
Router v1.170 application, and how to add the router's equivalent of
middleware — the set of cross-cutting route concerns (offline gating, RBAC,
redirect hardening, feature flags, telemetry) that a middleware pipeline
would normally own.

**The router has no middleware pipeline.** There is no `router.use(fn)`, no
`next()` chain, no ordered global handler list. What it has is twelve
distinct extension seams, each with its own trigger, its own power, and its
own limits. This page enumerates all of them, shows real code for each, and
then shows how they compose into something that behaves like an interceptor
stack without pretending to be one.

## Purpose

A team porting this stack into a different codebase has no access to the
source. What they need is not a description of how routing works — they need
the seams, spelled out, with the code that uses them, and an honest account
of which seam to reach for when.

Without this page, the two most common outcomes are both wrong:

- **A component-effect guard.** The team writes `useEffect(() => { if (!allowed) navigate('/login') }, [])` inside a layout. The page paints first, the redirect happens after, and the guard races the loader. The router offers a pre-render seam (`beforeLoad`) that eliminates the flash entirely.
- **A hand-rolled middleware wrapper.** The team wraps `createRouter` in their own dispatcher and discovers that the router's lifecycle events are not a request/response pipeline — they are six named events with a `fromLocation`/`toLocation` payload, and there is no way to abort a navigation from an event listener.

Both failures are avoidable once the seams are known.

## Scope

In scope:

- The file-based routing conventions: file naming, the folder convention, dash-prefixed non-route modules, the codegen loop, typed navigation.
- Every route option and every `createRouter` option the reference implementation uses, with real values.
- The complete extension-seam inventory, with code and limits for each.
- The three cross-cutting concerns (auth, RBAC, offline) end to end, in both the reference implementation's OIDC/Keycloak form and the Cognito/Amplify form the porting reader needs.
- The supporting yards: loaders, pending states, error boundaries, catch-all 404, nav registry, feature flags, scroll restoration, intent preloading, view transitions, head sync, telemetry.
- Typed search params, the headless test seam, and the anti-patterns.

Out of scope:

- The HTTP transport layer. That is a separate porting guide — see [Porting the HTTP Layer to Another Project](Porting-HTTP-Layer-to-Another-Project).
- The domain layer (resources, hooks, components). The port supplies the router; the target project supplies its own domain.
- Server-side rendering. The reference is a pure client-side SPA; `ssr` appears in the options table as a declared capability, not a shipped feature.

## Who this is for

A team porting this routing layer into a codebase that uses **AWS Amplify v6**
with **Cognito** for authentication, and who has never seen the reference
implementation. The reference app authenticates with OIDC/Keycloak through
`react-oidc-context`; every auth-shaped example below therefore appears
twice — first as the reference does it, then as the Cognito port does it.

---

## 1. The routing doctrine

mono-blocks has **one routing system**: [TanStack Router](https://tanstack.com/router)
v1.170.x with file-based routing. Route files live in `src/routes/`, a Vite
plugin generates the typed route tree, and one set of conventions governs
naming, layouts, guards, and metadata.

Two apps consume the same conventions, at different maturity levels:

| App | Router | Routing mode | Auth | Role in the doctrine |
|---|---|---|---|---|
| `frontend_old/` | `^1.170.32` | File-based, `autoCodeSplitting: true` | OIDC/Keycloak via `react-oidc-context`, multi-tenant | **The implementation target** |
| `frontend/` | `^1.170.32` | File-based, `autoCodeSplitting: true` | None — backend fully open | The plain reference |

**The single-implementation-target doctrine:** every routing feature lands in
`frontend_old`. It carries authentication, multi-tenancy, and every guard, so
a feature proven only in an auth-free app is a feature a real conversion
cannot trust. `frontend/` stays a valid current-state reference for a plain
file-based setup and receives no feature work.

This page teaches the `frontend_old` shape, because it is the shape a porting
reader needs. Where the reference app differs, the difference is a simplification
to remove, not a variant to reproduce.

---

## 2. Setup

### 2.1 The Vite plugin

The router plugin scans `src/routes/` and writes `src/routeTree.gen.ts`.

```ts
// vite.config.ts
import { tanstackRouter } from '@tanstack/router-plugin/vite';
import react from '@vitejs/plugin-react';
import { defineConfig } from 'vite';

export default defineConfig({
  plugins: [
    // TanStack Router — file-based route tree generation.
    // MUST precede react() so route modules are transformed after codegen.
    tanstackRouter({
      target: 'react',
      autoCodeSplitting: true,
      // Colocated `*.unit.test.{ts,tsx}` files sit beside their route
      // files by convention but are not routes themselves.
      routeFileIgnorePattern: '.*\\.unit\\.test\\.[jt]sx?$',
    }),
    react(),
  ],
});
```

Source: `frontend_old/vite.config.ts:15-25` (verbatim, minus the alias and
the React Compiler plugin).

Two rules in that block are load-bearing:

- **`react()` MUST come second.** The plugin transforms route modules after
  codegen has run. Reversing the order produces route files that reference
  routes the generated tree does not contain.
- **`autoCodeSplitting: true` replaces manual lazy loading.** The plugin
  splits every route module into its own chunk. Do **not** add
  `lazyRouteComponent` or hand-rolled `<Suspense>` wrappers inside route
  files — the plugin forbids manual lazy calls there.

`routeFileIgnorePattern` exists because of the colocated-tests doctrine: the
generator treats every file in `src/routes/` as a route and warns on any file
that lacks a `Route` export.

### 2.2 The generated route tree

`src/routeTree.gen.ts` is **generated output**. Never hand-edit it. In the
reference implementation it is gitignored (regenerate, don't commit); in the
secondary consumer it is tracked but still never hand-edited.

It exports a single `routeTree` const that you pass to `createRouter`:

```ts
// src/main.tsx
import { routeTree } from './routeTree.gen';
```

The `Register` module augmentation (below) binds that tree to TypeScript, so
`Link`, `useNavigate`, `useParams`, and `useSearch` are typed against every
known route.

### 2.3 Minimal app skeleton

This is a complete, copy-pasteable starting point. Every file is small on
purpose — the point is the shape, not the feature set.

**`package.json` (dependencies only)**

```json
{
  "dependencies": {
    "@tanstack/react-query": "^5.102.6",
    "@tanstack/react-router": "^1.170.32",
    "react": "^19.2.8",
    "react-dom": "^19.2.8",
    "zod": "^3.25.67"
  },
  "devDependencies": {
    "@tanstack/router-plugin": "^1.168.35",
    "@vitejs/plugin-react": "^6.1.0",
    "typescript": "~6.0.2",
    "vite": "^8.2.2"
  }
}
```

**`src/routerContext.ts`** — the services every route can reach. It lives in
its own module so route files can import it **type-only** without a runtime
cycle through `router.tsx`.

```ts
// src/routerContext.ts
import type { QueryClient } from '@tanstack/react-query';

/**
 * Services injected into every route `beforeLoad` and `loader` via router
 * context.
 *
 * Extend this interface as features add accessors (tenant, auth snapshot,
 * feature flags). The root route declares it with
 * `createRootRouteWithContext`, so the router infers it across the whole
 * tree.
 */
export interface AppRouterContext {
  readonly queryClient: QueryClient;
  /** Resolved tenant — supplies the base tab title and feature flags. */
  readonly tenant?: TenantConfig;
}
```

**`src/router.tsx`** — the router factory. Section 6 covers every option.

```ts
// src/router.tsx
import { createRouter } from '@tanstack/react-router';

import { routeTree } from './routeTree.gen';

import type { AppRouterContext } from './routerContext';
import type { RouterHistory } from '@tanstack/react-router';

export const createAppRouter = (
  context: AppRouterContext,
  options?: { history?: RouterHistory },
) => {
  return createRouter({
    routeTree,
    history: options?.history,
    context,
  });
};

/* TypeScript module augmentation for TanStack Router's type-safety. */
declare module '@tanstack/react-router' {
  interface Register {
    router: ReturnType<typeof createAppRouter>;
  }
}
```

**`src/routes/__root.tsx`** — the root route. `createRootRouteWithContext` is
**mandatory**, not stylistic: router-core v1.170 infers loader context from
the route tree (`InferRouterContext<TRouteTree>` is literally
`TRouteTree['types']['routerContext']`), and no `RouterContext` interface
exists in the installed types to augment.

```tsx
// src/routes/__root.tsx
import { HeadContent, Outlet, createRootRouteWithContext } from '@tanstack/react-router';

import { baseTitle } from './-head';

import type { AppRouterContext } from '../routerContext';

const RootRoute = () => {
  return (
    <>
      <HeadContent />
      <Outlet />
    </>
  );
};

export const Route = createRootRouteWithContext<AppRouterContext>()({
  head: ({ match }) => ({ meta: [{ title: baseTitle(match.context) }] }),
  component: RootRoute,
});
```

Source: `frontend_old/src/routes/__root.tsx:101-106` for the route
declaration; the component body is condensed.

**`src/routes/index.tsx`** — a page route. Note the trailing slash in the
route id: an **index route's id ends with `/`**, distinct from its layout's
id.

```tsx
// src/routes/index.tsx
import { createFileRoute } from '@tanstack/react-router';

import { HomePage } from '../pages/HomePage';

export const Route = createFileRoute('/')({
  component: HomePage,
});
```

**`src/pages/HomePage/index.tsx`** — page components live under `src/pages/`.

```tsx
// src/pages/HomePage/index.tsx
export const HomePage = () => {
  return <h1>Home</h1>;
};
```

**`src/main.tsx`** — the mount.

```tsx
// src/main.tsx
import { QueryClient, QueryClientProvider } from '@tanstack/react-query';
import { RouterProvider, createRouter } from '@tanstack/react-router';
import { StrictMode } from 'react';
import { createRoot } from 'react-dom/client';

import { routeTree } from './routeTree.gen';

const queryClient = new QueryClient();

const router = createRouter({ routeTree, context: { queryClient } });

declare module '@tanstack/react-router' {
  interface Register {
    router: typeof router;
  }
  interface RouteContext {
    queryClient: QueryClient;
  }
}

const rootEl = document.getElementById('root');
if (!rootEl) throw new Error('Root element not found');

createRoot(rootEl).render(
  <StrictMode>
    <QueryClientProvider client={queryClient}>
      <RouterProvider router={router} context={{ queryClient }} />
    </QueryClientProvider>
  </StrictMode>,
);
```

Source: `frontend/src/main.tsx` (verbatim for the router wiring).

---

## 3. File naming conventions

### 3.1 The table

| File | URL path | Notes |
|---|---|---|
| `__root.tsx` | (root) | Double underscore — root route, renders `<Outlet />`; hosts global listeners, `notFoundComponent`, defaults |
| `index.tsx` | `/` | Index route of its parent. Its **route id ends with `/`** |
| `$param.tsx` | `/$param` | Dynamic path parameter; read via `Route.useParams()` |
| `users.invite.tsx` | `/users/invite` | Dot on the final segment only — each dot is a URL segment |
| `_authenticated.tsx` | — | Pathless layout: `_` prefix means no URL segment; wraps children |
| `_authenticated/$.tsx` | catch-all under `/` | `$` alone — splat route; claims any URL under its parent that no static route claims (static routes outrank it) |
| `-redirectStorage.ts` | — | Dash prefix — module in the routes folder that generates **no** route |
| `routeTree.gen.ts` | — | Generated. Never hand-edited |

### 3.2 The folder convention

The reference uses **folder-based nesting**: a layout file sits beside its
same-named folder.

- `_authenticated.tsx` sits next to `_authenticated/`.
- `_app.tsx` sits next to `_app/`.
- The layout guards or wraps everything inside its folder and renders an `<Outlet />`.
- Dots are reserved for the **final** segment: `_admin/users.invite.tsx`, `$id.edit.tsx`.

Route ids and URLs depend only on the id inside `createFileRoute(...)`, not
on file placement — moving a file between conventions never changes its URL.

**A dot-delimited file attaches to the route that shares its prefix.** This
is the rule that surprises people. `_admin/users.invite.tsx` is not a
sibling of `_admin/users.tsx`; it becomes a **child** of it, with the
`invite` segment. The generated tree says so:

```ts
// frontend_old/src/routeTree.gen.ts:62-88
const AuthenticatedAdminUsersRoute = AuthenticatedAdminUsersRouteImport.update({
  id: '/users',
  path: '/users',
  getParentRoute: () => AuthenticatedAdminRoute,
} as any)

const AuthenticatedAdminUsersInviteRoute =
  AuthenticatedAdminUsersInviteRouteImport.update({
    id: '/invite',
    path: '/invite',
    getParentRoute: () => AuthenticatedAdminUsersRoute,   // ← child of users
  } as any)
```

The consequence: the parent route **must render `<Outlet />`**, or the child
matches (the URL changes) and never renders. The reference hit exactly this
bug — `/users/invite` was invisible until `users.tsx` was split into a
layout plus an index.

> **The `_roles.admin` trap.** A leading underscore makes the *segment*
> pathless, but dots after it are still **real path segments**.
> `_roles.admin.users.tsx` produces the URL `/admin/users`, not `/users`.
> Use a single pathless layout (`_authenticated/_admin.tsx`) with children
> like `_authenticated/_admin/users.tsx` (URL `/users`).

### 3.3 Dash-prefixed non-route modules

A file whose name starts with `-` is excluded from route generation. This is
how `frontend_old/src/routes/-redirectStorage.ts` lives next to the routes it
serves without creating a bogus URL.

Use the dash prefix for route-adjacent helpers that must sit in `src/routes/`
for cohesion: redirect storage, loader helpers, nav metadata types, route
constants. The prefix says *"this belongs to the routes folder but is not a
route"*.

The reference ships four of them:

| File | Purpose |
|---|---|
| `routes/-head.ts` | `baseTitle`, `pageHead` — doc-title helpers |
| `routes/-redirectStorage.ts` | `persistRedirectUrl`, `readPersistedRedirect`, `clearPersistedRedirect`, `getSafeRedirectTarget` |
| `routes/-loaderRedirect.ts` | `redirectOnUnauthorized` — loader 401 → landing |
| `routes/-nav.ts` | `RouteNavMeta` types + the `StaticDataRouteOption` module augmentation |

Tests are colocated as `*.unit.test.tsx` beside the file under test and are
kept out of codegen by `routeFileIgnorePattern` (not by a dash prefix —
renaming to `-users.unit.test.tsx` would break the shared colocated-naming
convention).

### 3.4 Route trees

The plain app (`frontend/`), no guards:

```text
frontend/src/routes/
├── __root.tsx                 # Outlet only
├── index.tsx                  # /  → LandingPage (no chrome)
├── _app.tsx                   # pathless layout → AppShell (header + side nav)
└── _app/{dashboard,customers,equipment,sites,technicians,work-orders}/
    ├── index.tsx              # /customers
    ├── $id.tsx                # /customers/$id
    ├── $id.edit.tsx           # /customers/$id/edit
    ├── $id.delete.tsx         # /customers/$id/delete
    └── new.tsx                # /customers/new
```

The gated app (`frontend_old/`), with the three gate containers:

```text
frontend_old/src/routes/
├── __root.tsx        # HeadContent, global listeners, notFoundComponent
├── index.tsx         # /  → LandingPage (post-login restore lives here)
├── _authenticated.tsx # AUTH GATE (pathless) — beside _authenticated/
├── -head.ts  -nav.ts  -redirectStorage.ts  -loaderRedirect.ts
└── _authenticated/
    ├── dashboard.tsx      # → /dashboard, no role gate
    ├── unauthorized.tsx   # → /unauthorized — deliberately OUTSIDE the role gate
    ├── devtools.tsx       # → /devtools — DEV-only; beforeLoad throws notFound() outside DEV
    ├── $.tsx              # catch-all 404 (in-shell)
    ├── _offline.tsx       # OFFLINE GATE (pathless, beforeLoad redirect)
    ├── _offline/
    │   └── outbox.tsx     # → /outbox — inherits offlineOnly from the parent
    └── _admin.tsx         # RBAC GATE (pathless, staticData.roles)
        └── _admin/
            ├── users.tsx  # feature-flag gate on the section layout (<Outlet />)
            │   └── index.tsx  # → /users — validateSearch + loaderDeps + loader
            └── users.invite.tsx  # → /users/invite
```

---

## 4. Route files vs pages

**Route files hold routing only.** A route file is `createFileRoute` + the
route's options + one page import. Page HTML/JSX lives in
`src/pages/<PageName>/index.tsx` with its tests colocated.

```tsx
// frontend_old/src/routes/_authenticated/_admin/users/index.tsx
import { createFileRoute } from '@tanstack/react-router';
import { z } from 'zod';

import { pageHead } from '../../../-head';
import { redirectOnUnauthorized } from '../../../-loaderRedirect';
import { usersQueryOptions } from '../../../../api/users';
import { UsersLoadError, UsersPage } from '../../../../pages/UsersPage';

/** Default page size — enough for tenants with dozens of users. */
const DEFAULT_PAGE_SIZE = 20;

const usersSearchSchema = z.object({
  page: z.number().int().min(1).default(1).catch(1),
});

export const Route = createFileRoute('/_authenticated/_admin/users/')({
  validateSearch: usersSearchSchema,
  loaderDeps: ({ search }) => ({ page: search.page }),
  loader: ({ context: { queryClient }, deps }) =>
    queryClient
      .query({ ...usersQueryOptions(deps.page - 1, DEFAULT_PAGE_SIZE), staleTime: 'static' })
      .catch(redirectOnUnauthorized),
  errorComponent: UsersLoadError,
  head: ({ match }) => pageHead('Users', match.context),
  component: UsersPage,
});
```

Source: `frontend_old/src/routes/_authenticated/_admin/users/index.tsx:25-45`
(verbatim).

**Layout route files keep their component inline.** A guard wrapper plus
`<Outlet />` *is* routing, not a page.

```tsx
// frontend_old/src/routes/_authenticated/_admin.tsx
export const AdminRoleLayout = () => {
  const { roles, isLoading } = useRoles();
  const navigate = useNavigate();
  const canAccess = hasRole(roles, REQUIRED_ROLES);

  useEffect(() => {
    if (!isLoading && !canAccess) {
      void navigate({ to: '/unauthorized', replace: true });
    }
  }, [isLoading, canAccess, navigate]);

  if (isLoading || !canAccess) {
    return <Loading withOverlay description="Checking access…" />;
  }

  return <Outlet />;
};

export const Route = createFileRoute('/_authenticated/_admin')({
  staticData: { roles: REQUIRED_ROLES },
  component: AdminRoleLayout,
});
```

Source: `frontend_old/src/routes/_authenticated/_admin.tsx:33-54` (verbatim).

The rules that came with the split:

1. **Routing in `routes/`, presentation in `pages/`.** If it renders markup, it belongs in `src/pages/<PageName>/index.tsx`.
2. **Layouts stay in `routes/`.** `__root.tsx`, `_authenticated.tsx`, and `_authenticated/_admin.tsx` keep their components inline.
3. **Pages read loader data with `getRouteApi('<route-id>').useLoaderData()`**, never `Route.useLoaderData()` — the route file imports the page, so the reverse import would be circular.
4. **Constants follow their owner.** Loader-owned pagination (`DEFAULT_PAGE_SIZE`) stays in the route file; page-scoped constants move with the page.
5. **A parent route with children must render `<Outlet />`.** Mounting a page component on a route that has child routes makes the children match (URL changes) but never render. Split it: `<name>.tsx` (layout, renders `<Outlet />`) + `<name>/index.tsx` (the page wiring).

---

## 5. The complete per-route options reference

Every option below is accepted on `createFileRoute(...)({ ... })`. "Live" means
the reference implementation ships it.

| Option | What it does | When to use it | Snippet |
|---|---|---|---|
| `component` | The rendered element for this route. Defaults to `<Outlet />`. | Every route with UI. Layouts render a shell + `<Outlet />`; pages render markup. | `component: UsersPage` |
| `loader` | Fetches data before the route renders. Receives `{ context, deps, params, location, abortController, preload, cause }`. | Route-level data the page cannot fetch for itself. | `loader: ({ context: { queryClient }, deps }) => queryClient.query({ ...opts })` |
| `loaderDeps` | Projects validated search into the loader's `deps`. Its output is JSON-hashed into the match id, so a change re-runs the loader. | Any loader that depends on search params. **Loaders have no `search` field in v1.170.42** — this is the only seam. | `loaderDeps: ({ search }) => ({ page: search.page })` |
| `beforeLoad` | Runs before the loader, parent → child. Can `throw redirect({...})` or `throw notFound()`. | Auth/RBAC/offline/feature-flag gates. The primary guard. | `beforeLoad: ({ context }) => { if (!ok) throw redirect({ to: '/login' }) }` |
| `validateSearch` | Parses and validates query params. Accepts a Standard Schema (zod direct — no adapter). | Any route with query params. | `validateSearch: z.object({ page: z.number().default(1) })` |
| `errorComponent` | Boundary for errors thrown in this route's subtree. | When recovery differs from the global default (inline retry beats a full-page reset). | `errorComponent: UsersLoadError` |
| `notFoundComponent` | Boundary for `throw notFound()` in this subtree. | The root route's branded fallback; rarely per-route. | `notFoundComponent: NotFoundFallback` |
| `pendingComponent` | Spinner shown while this route's loader is pending. | When the global overlay is wrong for this route. | `pendingComponent: () => <Spinner />` |
| `pendingMs` | Delay before this route's pending UI appears. | Per-route override of the global default. | `pendingMs: 500` |
| `pendingMinMs` | Minimum time this route's pending UI stays up (anti-flicker). | Per-route override of the global default. | `pendingMinMs: 300` |
| `head` | Declarative `<head>` meta/title from the matched route. Router context arrives via **`match.context`** (no `context` prop). | Doc-title sync, meta tags, canonical URLs. | `head: ({ match }) => pageHead('Users', match.context)` |
| `staticData` | Per-route typed metadata, readable before any route loads, inherited by descendants through the parent chain. | Menu entries, breadcrumb labels, role requirements, feature flags, connectivity axes. | `staticData: { roles: REQUIRED_ROLES }` |
| `staleTime` | How long this route's loader data is considered fresh (ms). | Loader caching policy, per route. | `staleTime: 10_000` |
| `gcTime` | How long unused loader data is kept before collection (ms). | Memory policy for chatty routes. | `gcTime: 5 * 60 * 1000` |
| `shouldReload` | `false` (or a predicate) stops the route reloading on navigation. | Routes whose data must not be refetched on revisit. | `shouldReload: false` |
| `remountDeps` | Remount the route component when these values change. | Reset local component state on a search-param change. | `remountDeps: ({ search }) => ({ page: search.page })` |
| `preload` | Per-route opt-out/override of the router-level `defaultPreload`. | Heavy or one-shot routes you do not want warmed on hover. | `preload: false` |
| `viewTransition` | Per-navigation opt-out of the view transition. | Auth handoffs — a full document load is never animated. | `viewTransition: false` (on `navigate`/`Link`) |
| `ssr` | SSR control for this route. | Server-rendered apps. Not shipped in the reference. | `ssr: false` |
| `context` | A per-route context factory; its return value becomes this route's context for descendants. | Injecting request-scoped services into a subtree. | `context: ({ context }) => ({ ...context, featureFlags })` |

Two ordering rules that catch people:

- **Property order matters for inference.** TanStack's own ESLint rule
  requires: `params`, `validateSearch` → `loaderDeps`, `ssr` → `context` →
  `beforeLoad` → `loader` → `head`, `remountDeps`. Other properties are
  order-insensitive.
- **The `Register` augmentation is what makes navigation typed.** Without it,
  `Link to="/typo"` compiles.

---

## 6. The router factory

The reference implementation builds the router through a factory, because
tenant resolution must finish before the tree mounts.

```ts
// frontend_old/src/router.tsx:65-113
export const createAppRouter = (
  context: AppRouterContext,
  options?: { history?: RouterHistory },
) => {
  return createRouter({
    routeTree,
    history: options?.history,
    context,
    scrollRestoration: true,
    defaultPendingComponent: () => <Loading withOverlay description="Loading…" />,
    defaultPendingMs: 250,
    defaultPendingMinMs: 300,
    defaultPreload: 'intent',
    defaultPreloadStaleTime: 30_000,
    defaultViewTransition: { types: viewTransitionTypes },
    defaultErrorComponent: GlobalErrorPage,
  });
};
```

Every option, with the reference value and what it buys:

| Option | Reference value | What it does |
|---|---|---|
| `routeTree` | generated `routeTree` | The route tree. Always the first argument. |
| `history` | `options?.history` (usually `undefined`) | Inject a history implementation. This is the **test-only seam** — see Section 11. |
| `context` | the `AppRouterContext` | Services available to every `beforeLoad`, `loader`, and `head`. |
| `scrollRestoration` | `true` | Per-URL window scroll, remembered across Back/Forward and across reloads (sessionStorage-backed). |
| `defaultPendingComponent` | Carbon `<Loading withOverlay />` | The global overlay shown while any loader is pending. |
| `defaultPendingMs` | `250` | The overlay appears only after a **slow** navigation (≥ 250 ms). |
| `defaultPendingMinMs` | `300` | The overlay is **held** for at least 300 ms so fast responses do not flicker. |
| `defaultPreload` | `'intent'` | Hover/focus warms the route's loader and chunk after a 50 ms delay, so the click resolves from cache. |
| `defaultPreloadStaleTime` | `30_000` | How long the router reuses a hover→click preload record (30 s of hover→click travel time). |
| `defaultViewTransition` | `{ types: viewTransitionTypes }` | Navigations cross-fade via `document.startViewTransition` where supported; the types function decides per navigation. |
| `defaultErrorComponent` | `GlobalErrorPage` | The global error boundary for anything a route does not handle. |

### 6.1 `defaultPendingMs` vs `defaultPendingMinMs`

They solve opposite problems and both are needed.

- `defaultPendingMs` (250) is a **threshold**: the overlay does not appear at
  all until the navigation has been pending for 250 ms. A loader that
  resolves in 40 ms never shows a spinner.
- `defaultPendingMinMs` (300) is a **floor**: once the overlay does appear,
  it stays for at least 300 ms. Without it, a 260 ms loader would flash the
  overlay for 10 ms — a visible flicker that reads as a glitch.

Set `defaultPendingMs` ≤ `defaultPendingMinMs` or the two will fight. The
reference uses 250/300, which leaves a 50 ms cushion.

### 6.2 `defaultPreload: 'intent'` and the gates

Intent preloading is the closest thing the router has to a "warm the next
route" interceptor, and it has one property that matters enormously for
gated routes:

> **`beforeLoad` gates still run on preload.** Hovering a role-restricted
> link executes the route's `beforeLoad` — the gate redirects before any
> loader runs, so a visitor never pre-fetches data they cannot see.

That is the whole reason the offline gate is safe to ship alongside intent
preloading: hovering the Outbox link runs the connectivity gate, so a
preload never moves past it.

The preload also composes with the query cache. Preloaded loader data lands
in the *same* `QueryClient` the loaders run against, and the reference
loaders use `staleTime: 'static'`, so the clicked navigation resolves from
cache with zero refetch.

`defaultPreloadStaleTime` is **router bookkeeping, not cache policy** — it
governs only how long the router reuses its own hover→click preload record.
Data freshness stays with the `staleTime` each loader sets.

Per-route opt-out: `preload: false` on genuinely heavy or one-shot routes.
The reference documents the seam but ships nothing dead — the invite route
has no loader, so disabling its preload would only cost the code-split chunk.

### 6.3 `scrollRestoration: true`

One option does the whole job. The v1.170 mechanics:

- **`onBeforeLoad`** snapshots `scrollX`/`scrollY` of the tracked scroll
  targets (the window by default), keyed by `getKey(location)` — which
  defaults to `state.__TSR_key`, falling back to the location `href`.
- **`onRendered`** restores the saved offset for the *destination* key, or
  scrolls to top when no position was stored.
- Positions are written to `sessionStorage` on `pagehide`, so they survive
  reloads.
- The router sets `history.scrollRestoration` to `'manual'` so the native
  history scroll does not race the router's restore.

Two consequences: a **fresh** navigation starts at the top (an OIDC round
trip restoring a deep page lands at the top by construction), and
**Back/Forward** returns to the previous offset.

The per-location opt-out is the *function* form of the option —
`scrollRestoration: ({ location }) => boolean` — for modal-style flows.
(The `<ScrollRestoration />` component is deprecated in v1.170; the router
option is the modern API.)

### 6.4 `defaultViewTransition` and the reduced-motion guard

```ts
// frontend_old/src/router.tsx:29-51
const prefersReducedMotion = (): boolean =>
  (globalThis as { matchMedia?: (query: string) => { matches: boolean } }).matchMedia?.(
    '(prefers-reduced-motion: reduce)',
  ).matches ?? false;

export const viewTransitionTypes = (change: ViewTransitionChangeInfo): string[] | false => {
  if (prefersReducedMotion()) return false;
  if (!change.pathChanged) return false;
  return [];
};
```

- **Reduced motion → `false`** — the router runs the navigation plainly, no
  transition started.
- **Search/hash-only change → `false`** — the page itself did not change, so
  a paginated table swap must not cross-fade.
- **Path change → `[]`** — the browser's default cross-fade.

`matchMedia` is read **structurally** (`globalThis.matchMedia?.(...)`) —
lib.dom types it as always present, but non-DOM embeddings may genuinely lack
it. The guard is two-layered: the JS check above, plus the UA stylesheet's own
`prefers-reduced-motion` rule in browsers that never call the types function.

---

## 7. Route middleware: the interceptor toolkit

### 7.1 There is no middleware pipeline — and that is the design

State this plainly, because it is the fact most often assumed away:

- There is **no** `router.use(fn)`.
- There is **no** ordered global handler list with a `next()` chain.
- There is **no** per-request context object that flows through handlers.

What the router offers instead is a set of **independent extension seams**.
Each one fires at a different point in the navigation lifecycle, each one
sees a different amount of information, and each one can do a different set
of things. Composing them gives you interceptor-like behaviour, but the
composition is a convention you enforce, not a mechanism the router enforces.

The twelve seams. The subsections that follow walk them in this order:

| # | Seam | Fires | Can redirect? | Can block? | Sees context? |
|---|---|---|---|---|---|
| 1 | `beforeLoad` | Before the loader, parent → child | Yes — `throw redirect()` | Yes — the throw cancels the navigation | Yes |
| 2 | Pathless layout route | As a route in the tree | Yes (via its `beforeLoad`) | Yes | Yes |
| 3 | Router context | Never "fires" — it is read | No | No | It *is* the context |
| 4 | Router events (`router.subscribe`) | Around the load and the render | No | **No** | No — only the location |
| 5 | History events (`router.history.subscribe`) | On every history mutation | No | No | No |
| 6 | Error and not-found boundaries | On failure | No | No | Yes |
| 7 | `staticData` | Never "fires" — it is read | No | No | It *is* the policy |
| 8 | `loader` + `loaderDeps` | Before render | Yes — `throw redirect()` | Yes | Yes |
| 9 | `router.invalidate()` / `router.load()` | On demand | No | No | Yes |
| 10 | `useBlocker` | Before a navigation commits | No | **Yes** | No |
| 11 | `useRouterState` / `router.state` | Continuously — a subscription | No | No | Reads the state |
| 12 | Context injection (`beforeLoad` return value) | During the match | No | No | It *creates* the context |

Read the "Can block?" column first. **Two seams can stop a navigation**
(`beforeLoad`, and `useBlocker`), and **two can redirect**
(`beforeLoad`, `loader`). The event seams can do neither — they observe.

### 7.2 Seam 1 — `beforeLoad`: the per-route guard

**What it is.** A route option that runs before the route's loader, before
the route renders, and before any of its children load. Parent routes run
before their children.

**What it can do.**

- `throw redirect({ to: '/somewhere', replace: true })` — cancel the
  navigation and go somewhere else.
- `throw notFound()` — cancel the navigation and render the not-found
  boundary.
- `return { ... }` — return a value that becomes the route's **context** for
  its descendants (see [7.9](#713-seam-12--context-injection-into-beforeload-and-loaders)).
- Read the router context, the validated search, the params, the abort
  controller, and the pending parent match.

**What it cannot do.** Call React hooks. `beforeLoad` is not a component.

```ts
// frontend_old/src/routes/_authenticated/_admin/users.tsx:33-48
export const Route = createFileRoute('/_authenticated/_admin/users')({
  staticData: {
    nav: { label: 'Users', icon: UserMultiple, order: 20 },
    breadcrumb: 'Users',
    featureFlag: FEATURES.USER_MANAGEMENT,
  },
  beforeLoad: ({ context }) => {
    if (!context.tenant?.features?.[FEATURES.USER_MANAGEMENT]) {
      // TanStack's not-found protocol: notFound() returns a plain marker
      // object (not an Error subclass) that the router recognises.
      throw notFound();
    }
  },
  component: UsersLayout,
});
```

Source: `frontend_old/src/routes/_authenticated/_admin/users.tsx:33-48`
(verbatim).

The `notFound()` protocol detail matters: `notFound()` returns a **plain
marker object**, not an `Error` subclass. Throwing it is the protocol; the
router recognises the marker and routes to the nearest `notFoundComponent`.
That is why the reference carries an `eslint-disable` for
`@typescript-eslint/only-throw-error` on those lines.

**`beforeLoad` receives typed search.** `BeforeLoadContextOptions` extends
`FullSearchSchemaOption`, so a gate can read validated search params.

**The `cause` field.** `beforeLoad` receives `cause: 'preload' | 'enter' | 'stay'`.
A gate that should only run on real navigation can check it. The reference
does not use this; it is a documented seam.

### 7.3 Seam 2 — pathless layout routes as gate containers

**What it is.** A route whose filename starts with `_` contributes **no URL
segment** but wraps its children. It is the natural home for a gate: one
check for a whole subtree, and the URL stays clean.

**What it can do.** Everything a `beforeLoad` can do, plus render a shell,
plus hold a loading state while an async check resolves.

**The reference's three gate containers:**

| Container | Route id | Gate | Children |
|---|---|---|---|
| `_authenticated.tsx` | `/_authenticated` | Authentication (effect-based — see [8.1](#81-auth-gate)) | `dashboard`, `unauthorized`, `devtools`, `$.tsx`, `_offline`, `_admin` |
| `_admin.tsx` | `/_authenticated/_admin` | `ADMIN` role (effect-based) | `users.tsx`, `users.invite.tsx` |
| `_offline.tsx` | `/_authenticated/_offline` | Connectivity (`beforeLoad` redirect) | `outbox.tsx` |

**Why this is the right shape.** A gate per child route is a gate that gets
forgotten on the next route somebody adds. A gate on a layout is a gate that
covers everything under it by construction. And because the layout is
pathless, the URL is unaffected: `/users` stays `/users`.

**A pathless layout still needs `<Outlet />`.** A parent route that does not
render `<Outlet />` matches its children but never renders them.

**Section layouts compose with pathless layouts.** `_authenticated/_admin/users.tsx`
is a *section* layout: it contributes the `users` URL segment and renders
`<Outlet />` so its children can render. The generated tree shows the whole
shape:

```ts
// frontend_old/src/routeTree.gen.ts:62-88
const AuthenticatedAdminUsersRoute = AuthenticatedAdminUsersRouteImport.update({
  id: '/users',
  path: '/users',
  getParentRoute: () => AuthenticatedAdminRoute,
} as any)

const AuthenticatedAdminUsersIndexRoute =
  AuthenticatedAdminUsersIndexRouteImport.update({
    id: '/',
    path: '/',
    getParentRoute: () => AuthenticatedAdminUsersRoute,
  } as any)

const AuthenticatedAdminUsersInviteRoute =
  AuthenticatedAdminUsersInviteRouteImport.update({
    id: '/invite',
    path: '/invite',
    getParentRoute: () => AuthenticatedAdminUsersRoute,
  } as any)
```

Note the third block: `users.invite.tsx` is **not** a sibling of
`users.tsx`. The dot-delimited name attaches to the existing `users` route
as a **child** with the `invite` segment. That is why the users section
needed the `users.tsx` → `<Outlet />` split in the first place: without a
parent that renders an outlet, `/users/invite` would match and never
render.

Route ids and full paths in that tree:

| Route id | Full path | URL |
|---|---|---|
| `/_authenticated/_admin` | `/` | — (pathless) |
| `/_authenticated/_admin/users` | `/users` | `/users` |
| `/_authenticated/_admin/users/` | `/users/` | `/users` (index) |
| `/_authenticated/_admin/users/invite` | `/users/invite` | `/users/invite` |

### 7.4 Seam 3 — router context

**What it is.** A single object passed to `createRouter({ context })` and
available to every route's `beforeLoad`, `loader`, and `head`.

**What it can do.** Carry services (query client, tenant, feature-flag
source, an auth snapshot) to every route without prop drilling.

**The type is declared on the root route**, not on the router:

```ts
// frontend_old/src/routerContext.ts:19-23
export interface AppRouterContext {
  readonly queryClient: QueryClient;
  /** Resolved tenant — supplies the base tab title from the root `head`. */
  readonly tenant?: TenantConfig;
}
```

```tsx
// frontend_old/src/routes/__root.tsx:101
export const Route = createRootRouteWithContext<AppRouterContext>()({ /* ... */ });
```

**Why the root route and not the router.** Router-core v1.170 infers the
context type from the route tree — `InferRouterContext<TRouteTree>` is
literally `TRouteTree['types']['routerContext']` — and `createRouter`'s
`context` option is typed as that inference. There is no `RouterContext`
interface in the installed types to augment; `createRootRouteWithContext` is
the mechanism.

**Limitation: the router context is static.** It is captured when the router
is created. A signed-out → signed-in transition does not change it. For
dynamic auth state, use the route-context seam ([7.9](#713-seam-12--context-injection-into-beforeload-and-loaders))
or a store outside React.

### 7.5 Seam 4 — router events: the true interceptor seam

**What it is.** `router.subscribe(eventType, listener)` — a typed, event-name
dispatcher on the router itself. Returns an unsubscribe function.

**The exact event names available in v1.170** (verified against the
installed `@tanstack/router-core` types and the Context7 `RouterEventsType`
doc — they agree):

| Event | Fires |
|---|---|
| `onBeforeNavigate` | Before the router starts working on a new location |
| `onBeforeLoad` | Before the matches are loaded |
| `onLoad` | After the loaders complete, before the route is mounted |
| `onBeforeRouteMount` | Before a route is mounted |
| `onResolved` | After the navigation location is fully committed and the router status is `idle` |
| `onRendered` | After the render |

**The payload shape is the same for every event** — a `NavigationEventInfo`:

```ts
type NavigationEventInfo = {
  fromLocation?: ParsedLocation
  toLocation: ParsedLocation
  pathChanged: boolean
  hrefChanged: boolean
  hashChanged: boolean
}
```

Each event also carries a `type` discriminant equal to its own name, so a
listener can discriminate.

`fromLocation` is `undefined` on the first navigation.

```ts
const unsubscribe = router.subscribe('onBeforeNavigate', (event) => {
  console.info({
    from: event.fromLocation?.href,
    to: event.toLocation.href,
    pathChanged: event.pathChanged,
    hrefChanged: event.hrefChanged,
    hashChanged: event.hashChanged,
  })
})
```

**What it can do.** Anything that is a side effect: telemetry, analytics,
session timing, an auth-token refresh kick, a scroll-restoration hook, a
devtools overlay.

**What it cannot do.** **Stop the navigation.** An event listener is
notified; it is not consulted. There is no `return false` and no
`preventDefault`. If you need to veto a navigation, you need `beforeLoad`
(throw) or `useBlocker` (block).

This is the single most important limitation to internalize, because it is
the one people assume away.

### 7.6 Seam 5 — history events

`router.history` is the underlying `@tanstack/history` instance. Its
`subscribe` is **not** event-name based — it takes a single callback:

```ts
// @tanstack/history 1.162.5 — RouterHistory
subscribe: (cb: (opts: SubscriberArgs) => void) => () => void

type SubscriberArgs = {
  location: HistoryLocation
  action: SubscriberHistoryAction   // { type: 'PUSH' } | { type: 'REPLACE' } | { type: 'GO', index } | …
}
```

So the correct call is:

```ts
// illustrative — the reference implementation does not use this seam
const unsubscribe = router.history.subscribe(({ location, action }) => {
  console.debug('[history]', action.type, location.href)
})
```

> **Correction to a common assumption.** `history.subscribe('onBeforeNavigate', fn)`
> does not exist in this version. The history package's `subscribe` accepts
> one callback; the event-name dispatch lives on the **router**
> (`router.subscribe(eventType, fn)`). Verified against
> `@tanstack/history` 1.162.5's `RouterHistory` type and the installed
> `@tanstack/router-core` `subscribe` implementation.

**When to use it rather than a router event.** The history seam fires on
**every** history mutation, including ones the router did not initiate (a
raw `history.pushState` from a third-party widget, a browser back button
before the router sees it). The router events fire only for router-driven
navigations. For telemetry that must not miss an off-router URL change, the
history seam is the lower level and the earlier one.

**Limits.** No `from` location — the history subscriber sees only the new
location and the action. No match ids, no route metadata.

### 7.7 Seam 6 — error and not-found boundaries

**What they are.** Router-level defaults plus per-route overrides.

```ts
// global defaults
createRouter({
  defaultErrorComponent: GlobalErrorPage,
  defaultNotFoundComponent: NotFoundFallback,
})
```

Per route:

```ts
createFileRoute('/_authenticated/_admin/users/')({
  errorComponent: UsersLoadError,
})
```

**`notFoundMode`** controls how the router decides that nothing matched. It
accepts `'root'` or `'fuzzy'`, and **defaults to `'fuzzy'`**. Under `'fuzzy'`
the router walks up the tree looking for a route that can handle the
not-found; under `'root'` it goes straight to the root route's
`notFoundComponent`.

**What they can do.** Turn a thrown error into a recovery UI. The reference's
global error page offers a retry; the users route overrides with an inline
notification in the table area, because a full-page reset when only the list
failed to load is a worse experience.

**What they cannot do.** Redirect. An error component renders; it does not
navigate. If the error is a 401, catch it in the **loader** and
`throw redirect(...)` instead — see [9.1](#91-redirect-hardening-and-persistrestore).

### 7.8 Seam 7 — `staticData`

**What it is.** Per-route metadata attached to the route *definition*. It is
readable before any route loads — no `loaderData`, no component mount. That
is exactly why TanStack designed it for menu and breadcrumb metadata.

**What it can do.** Declare policy that other code reads. This is the seam
that makes the menu and the gate structurally incapable of drifting apart.

**The typed augmentation.** The interface that must be augmented lives in
`@tanstack/router-core` (`@tanstack/react-router` only re-exports the type):

```ts
// frontend_old/src/routes/-nav.ts:32-63
declare module '@tanstack/router-core' {
  interface StaticDataRouteOption {
    /** Menu entry — presence makes the route a side-nav item. */
    nav?: RouteNavMeta;
    /** Breadcrumb label for the matched route. */
    breadcrumb?: string;
    /**
     * Connectivity axis (inherited down the route tree like `roles`):
     * the route is only useful while OFFLINE.
     */
    offlineOnly?: boolean;
    /**
     * The route works (and stays in the menu) while OFFLINE.
     * Marker only: it never restricts rendering.
     */
    offlineReady?: boolean;
    /**
     * Required roles (any-of). Inherited by descendants: the route that
     * enforces the role owns the declaration, so the nav gate can never
     * drift from the route gate.
     */
    roles?: readonly [AppRole, ...AppRole[]];
    /** Tenant feature flag — filtered by the same source as route gates. */
    featureFlag?: FeatureFlagName;
  }
}
```

Source: `frontend_old/src/routes/-nav.ts:32-63` (verbatim, JSDoc trimmed).

**Inheritance.** `staticData` is **not** merged automatically. A descendant
does not see its ancestor's `roles` unless something walks the parent chain.
The reference does that walk explicitly:

```ts
// frontend_old/src/components/layouts/useNavEntries.ts
export const requiredRoles = (
  route: NavSourceRoute,
): readonly [AppRole, ...AppRole[]] | undefined => {
  let current: NavSourceRoute | undefined = route;
  while (current !== undefined) {
    const roles = current.options.staticData?.roles;
    if (roles !== undefined) return roles;
    current = 'parentRoute' in current ? current.parentRoute : undefined;
  }
  return undefined;
};
```

Source: `frontend_old/src/components/layouts/useNavEntries.ts`
(`requiredRoles`, verbatim).

**Limits.** `staticData` is metadata, not a hook. Nothing in the router reads
it for you — the route gate, the nav filter, and the breadcrumb builder all
read it explicitly.

### 7.9 Seam 8 — `loader` + `loaderDeps`

**What they are.** `loader` fetches data before the route renders.
`loaderDeps` projects validated search into the loader's `deps`.

**The v1.170.42 rule that catches everyone:** loaders have **no `search`
field**. Neither in the type (`LoaderFnContext`) nor at runtime. The only
seam is `loaderDeps` → `deps`.

```ts
export const Route = createFileRoute('/_authenticated/_admin/users/')({
  validateSearch: usersSearchSchema,
  loaderDeps: ({ search }) => ({ page: search.page }),
  loader: ({ context: { queryClient }, deps }) =>
    queryClient
      .query({ ...usersQueryOptions(deps.page - 1, DEFAULT_PAGE_SIZE), staleTime: 'static' })
      .catch(redirectOnUnauthorized),
});
```

Source: `frontend_old/src/routes/_authenticated/_admin/users/index.tsx:29-39`
(verbatim).

**Why `loaderDeps` gives you invalidation for free.** `loaderDeps` runs right
after validation during match construction, and its output is JSON-hashed
into the match id (`matchId = route.id + interpolatedPath + loaderDepsHash`).
A search change therefore creates a **new match** and re-runs the loader.
That is the correct pagination invalidation semantics without any extra
machinery.

**The loader context shape** (v1.170.42):

```ts
interface LoaderFnContext {
  abortController: AbortController
  preload: boolean
  params: Expand<ResolveAllParamsFromParent<...>>
  deps: TLoaderDeps
  context: Expand<ResolveAllContext<...>>
  location: ParsedLocation
  navigate: (opts: NavigateOptions<AnyRouter>) => Promise<void> | void
  parentMatchPromise: Promise<...>
  cause: 'preload' | 'enter' | 'stay'
  route: AnyRoute
}
```

Note the deliberate omission of `search` — the router-core comment on
`location` says it outright: *"Do not supply search schema here so as to
demotivate people from trying to shortcut loaderDeps."*

### 7.10 Seam 9 — `router.invalidate()` and `router.load()`

**`router.invalidate()`** marks the selected matches (or all of them) stale
and forces a revalidation on the next load. The router decides when to
publish pending UI, so invalidating does not mutate the currently rendered
status.

```ts
// illustrative — revalidate the current route's loaders
await router.invalidate()
```

**`router.load()`** re-resolves the current location, re-running the match
and load pipeline. It accepts `{ sync, action, _signal }`.

```ts
// illustrative — force a full re-resolve of the current location
await router.load()
```

**When to use which.**

| Need | Call |
|---|---|
| Refetch after a mutation, keeping the current URL | `await router.invalidate()` |
| Re-run the whole match/load pipeline for the current URL | `await router.load()` |
| Re-run only the matches you care about | `await router.invalidate({ filter: (match) => match.routeId === '/_authenticated/_admin/users/' })` |

`invalidate` takes an optional `{ filter, sync, forcePending }`. The
`filter` predicate receives each match, so it is how you scope a
revalidation to one route.

**Limits.** `invalidate()` re-runs loaders; it does not re-run `beforeLoad`
gates, because a gate is a navigation decision, not a data dependency.

### 7.11 Seam 10 — `useBlocker`

**What it is.** The one seam that can **stop** a navigation. It is a React
hook, so it must live in a component.

```tsx
// illustrative — block navigation away from a dirty form
import { useBlocker } from '@tanstack/react-router';

const EditForm = () => {
  const [formIsDirty, setFormIsDirty] = useState(false);

  const { proceed, reset, status } = useBlocker({
    shouldBlockFn: () => formIsDirty,
    withResolver: true,
  });

  return (
    <>
      <form>{/* ... */}</form>
      {status === 'blocked' && (
        <div>
          <p>Are you sure you want to leave?</p>
          <button onClick={proceed}>Yes</button>
          <button onClick={reset}>No</button>
        </div>
      )}
    </>
  );
};
```

The options object:

| Option | Type | Meaning |
|---|---|---|
| `shouldBlockFn` | `({ current, next, action }) => boolean \| Promise<boolean>` | Return `true` to block. `current`/`next` carry `routeId`, `fullPath`, `pathname`, `params`, `search`. |
| `withResolver` | `boolean` | `true` returns `{ status, current, next, action, proceed, reset }`; `false` (default) returns `void`. |
| `enableBeforeUnload` | `boolean \| (() => boolean)` | Also block a full document unload. |
| `disabled` | `boolean` | Turns the blocker off without unmounting it. |

**Limits.** It is a hook — it cannot be used from a `beforeLoad`. It blocks
*client-side* navigation only; a full document navigation (a raw `<a href>`,
an external link) is handled by `enableBeforeUnload` or not at all.

**The deprecated form.** `useBlocker(blockerFn, condition)` still exists but
is deprecated in favour of the options object. Do not copy the deprecated
signature.

### 7.12 Seam 11 — `useRouterState` and `router.state`

**`useRouterState`** subscribes a component to a slice of router state:

```tsx
// frontend_old/src/routes/_authenticated.tsx:22
const { pathname, searchStr } = useRouterState({ select: (s) => s.location });
```

Source: `frontend_old/src/routes/_authenticated.tsx:22` (verbatim).

With no `select`, it returns the whole `RouterState`. With `select`, it
returns the selected slice and re-renders only when that slice changes.

**`router.state`** is the same object read outside React — the telemetry
module reads it in an event listener:

```ts
// frontend_old/src/telemetry/routeTelemetry.ts
routeIds: router.state.matches.map((match) => match.routeId),
```

**`useMatchRoute`** answers "would this link be active?" without rendering
it. It returns `false` when the location does not match, and the resolved
params when it does:

```tsx
const matchRoute = useMatchRoute();
const params = matchRoute({ to: '/users/$id', params: { id } });
const isActive = params !== false;
```

`useMatchRoute` subscribes the component to the matching state, so its
identity changes when the router state does. For an imperative check inside
an event handler, use `useRouter()` and call `router.matchRoute(...)` to
avoid the subscription.

**Which slice to read.**

| Consumer | Read | Why |
|---|---|---|
| Breadcrumbs | `state.matches` | A trail is the current branch — the ancestors of the page you are on. |
| Side-nav menu | `router.routesById` | A menu lists destinations you are **not** on. `matches` would only ever show the current page. |
| Route telemetry | `router.state.matches` | The matched chain identifies the page. |

That distinction is not a style preference — reading `matches` for a menu is
a bug that produces a one-item menu.

### 7.13 Seam 12 — context injection into `beforeLoad` and loaders

There are **three** ways to get a service into a route, and they are not
interchangeable.

**(a) Router context — static, available everywhere.**

```ts
createRouter({ context: { queryClient, tenant } })
```

Declared on the root route with `createRootRouteWithContext<AppRouterContext>()`.
Read in a route as `({ context }) => context.tenant`.

**(b) Route context — dynamic, inherited down the tree.**

A route's `beforeLoad` may **return** a value, and that value becomes the
route's context for its descendants. A parent route's `beforeLoad` return
value flows into the child's `context` — this is `InferAllContext` in the
type system.

```ts
// illustrative — a parent resolves the session once; children read it
export const Route = createFileRoute('/_authenticated')({
  beforeLoad: async ({ context }) => {
    const session = await getSession();          // async is allowed
    if (!session) throw redirect({ to: '/signin' });
    return { session };                            // ← becomes child context
  },
  component: AuthenticatedLayout,
});

// A descendant reads it:
export const Route = createFileRoute('/_authenticated/_admin')({
  beforeLoad: ({ context }) => {
    // context.session is available here, typed
    if (!context.session.groups.includes('ADMIN')) {
      throw redirect({ to: '/unauthorized', replace: true });
    }
  },
  component: AdminLayout,
});
```

**(c) The `context` route option — a per-route factory.**

```ts
// illustrative
export const Route = createFileRoute('/_authenticated/_admin')({
  context: ({ context }) => ({ ...context, requiredRoles: REQUIRED_ROLES }),
  component: AdminLayout,
});
```

**When to use which.**

| Need | Mechanism |
|---|---|
| A service that never changes (query client, tenant config) | (a) router context |
| A value resolved per navigation (session, entitlements, feature flags) | (b) `beforeLoad` return value |
| A value derived from the route's own options | (c) the `context` option |

**The limit that matters:** router context is captured at router creation.
If your auth state changes, put the *snapshot* in a store outside React and
read it synchronously from `beforeLoad`, or use (b) so it is re-resolved on
every navigation.

### 7.14 A reusable gate helper

A gate that lives inline in a route file is a gate you cannot unit-test in
isolation. Factoring the **policy** into a factory gives you one function
that is testable on its own, and a one-liner at the route.

```ts
// src/routing/gates/createRoleGate.ts
import { redirect } from '@tanstack/react-router';

import { hasGroup } from '@/auth/groups';

import type { AppGroup } from '@/auth/groups';
import type { AppRouterContext } from '../routerContext';

export interface RoleGatePolicy {
  /** Any-of requirement. A non-empty tuple so `required` cannot be empty. */
  readonly roles: readonly [AppGroup, ...AppGroup[]];
  /** Where a denied user lands. */
  readonly redirectTo: string;
}

/**
 * Builds a `beforeLoad` that enforces a role requirement.
 *
 * The returned function is a plain `beforeLoad`: it reads the granted
 * groups from the route context, and throws a redirect when the
 * requirement is not met. Because the policy is a value and the guard is
 * a pure function of it, the policy is testable without a router.
 *
 * @param policy - The requirement and the denial destination.
 * @returns A `beforeLoad` suitable for `createFileRoute(...)({ beforeLoad })`.
 */
export const createRoleGate = (policy: RoleGatePolicy) => {
  return ({ context }: { context: AppRouterContext & { groups: readonly AppGroup[] } }) => {
    if (!hasGroup(context.groups, policy.roles)) {
      throw redirect({ to: policy.redirectTo, replace: true });
    }
  };
};
```

At the route, it is a one-liner:

```ts
// src/routes/_authenticated/_admin.tsx
import { createFileRoute } from '@tanstack/react-router';

import { createRoleGate } from '@/routing/gates/createRoleGate';

import type { AppGroup } from '@/auth/groups';

/** Groups that may enter this layout (any-of). Declared once. */
const REQUIRED_GROUPS: readonly [AppGroup, ...AppGroup[]] = ['ADMIN'];

export const Route = createFileRoute('/_authenticated/_admin')({
  staticData: { roles: REQUIRED_GROUPS },
  beforeLoad: createRoleGate({ roles: REQUIRED_GROUPS, redirectTo: '/unauthorized' }),
  component: AdminGroupLayout,
});
```

**The same shape works for the other two gates.** The factory differs; the
call site does not.

```ts
// illustrative — a feature-flag gate
export const createFeatureGate = (flag: FeatureFlagName, tenantOf: (c: AppRouterContext) => TenantConfig | undefined) => {
  return ({ context }: { context: AppRouterContext }) => {
    if (!isFeatureEnabled(tenantOf(context), flag)) {
      throw notFound();
    }
  };
};

// illustrative — an offline gate
export const createOfflineGate = (redirectTo: string) => {
  return () => {
    if (onlineStore.getState().isOnline) {
      throw redirect({ to: redirectTo, replace: true });
    }
  };
};
```

**Why this is worth the indirection.** The gate's *policy* (which roles,
which destination) becomes a value you can assert on. The gate's *behaviour*
(throwing a redirect) becomes a function you can call directly in a test —
see [11.2](#112-testing-a-gate-in-isolation).

### 7.15 Composing guards

**The ordering rule:** a route's own `beforeLoad` runs **after** its
ancestors'. The full sequence on a navigation is:

```text
validateSearch → loaderDeps (hashes into the match id) → beforeLoad (parents before children)
  → loader (parallel, reads `deps`) → pendingComponent while pending → component
Errors at any stage → nearest errorComponent (default: GlobalErrorPage)
```

So for the reference tree, a hit on `/users` runs, in order:

1. `__root`'s `beforeLoad` (if any)
2. `_authenticated`'s `beforeLoad`
3. `_admin`'s `beforeLoad`
4. `users`'s `beforeLoad` (the feature-flag gate)
5. `users/index`'s `beforeLoad` (if any)
6. then the loaders

**Each gate short-circuits the ones after it.** A `throw redirect()` in
`_admin` means the feature-flag gate never runs, and no loader ever fires.

**The gate chain, end to end:**

```text
auth  →  RBAC  →  feature flag  →  offline
 │         │          │              │
 └─ deny → redirect   └─ deny → notFound()
```

Each of those three denial actions is a different destination:

| Gate | Denial action | Why |
|---|---|---|
| Auth | `throw redirect({ to: '/signin' })` | The user is not signed in; send them to sign in, then back. |
| RBAC | `throw redirect({ to: '/unauthorized', replace: true })` | The user is signed in but not allowed. The denial page must live **outside** the gate, or it would be gated too. |
| Feature flag | `throw notFound()` | The feature is off for this tenant. It is not a permission problem — the route should look like it does not exist. |

**`replace: true` on denials.** Without it, Back returns the user to the
denied URL, the gate fires again, and they bounce. The reference uses
`replace: true` on the offline and RBAC redirects for exactly this reason.

### 7.16 A global interceptor

A global interceptor is a **router event subscription** that runs for every
navigation. The reference's telemetry module is the canonical example — it
is attached in `main.tsx`, outside React, so the instrumentation never
touches a render path.

```ts
// frontend_old/src/telemetry/routeTelemetry.ts
export const attachRouteTelemetry = (
  router: AppRouter,
  options: AttachRouteTelemetryOptions,
): (() => void) => {
  const transport = options.transport ?? consoleTransport;
  const sessionId = getSessionId();

  const started = new Map<string, number>();
  let lastHref: string | undefined;

  const unsubscribeStart = router.subscribe('onBeforeNavigate', (event) => {
    started.set(event.toLocation.href, performance.now());
  });

  const unsubscribeRender = router.subscribe('onRendered', (event) => {
    const href = event.toLocation.href;
    const startedAt = started.get(href);
    started.clear();

    if (href === lastHref) return;
    lastHref = href;

    transport.send({
      name: 'route_change',
      from: event.fromLocation?.pathname,
      to: event.toLocation.pathname,
      routeIds: router.state.matches.map((match) => match.routeId),
      loadMs: startedAt === undefined ? undefined : Math.round(performance.now() - startedAt),
      tenant: options.tenant,
      sessionId,
    });
  });

  return () => {
    unsubscribeStart();
    unsubscribeRender();
  };
};
```

Source: `frontend_old/src/telemetry/routeTelemetry.ts` (verbatim for the
subscription body).

Three properties of this shape are worth copying:

- **It is outside React.** The router's typed lifecycle events fire whether
  or not a component tree is mounted, and the module imports the router
  factory only as a **type** — no runtime cycle.
- **It emits on `onRendered`, not `onBeforeNavigate`.** Emitting only on
  render means intent preloads (no render) are structurally silent.
- **It deduplicates by href.** A same-href re-render (e.g. after
  `router.invalidate()`) produces one event per destination href, not one
  per render.

**A second global interceptor shape — an auth-refresh hook:**

```ts
// illustrative — refresh the session before a navigation commits
const unsubscribe = router.subscribe('onBeforeLoad', (event) => {
  if (!event.pathChanged) return;
  void ensureFreshSession();
});
```

**What a global interceptor cannot do.** It cannot stop the navigation, and
it cannot see the route's `beforeLoad` result. If you need "redirect to
login if the session died," that is a `beforeLoad` gate, not an event
listener. An event listener that calls `router.navigate()` during
`onBeforeNavigate` is fighting the router for control of the navigation.

### 7.17 The `staticData` single-source-of-truth pattern

This is the pattern that most rewards attention, because it removes a whole
class of bug rather than managing one.

**The problem.** A route is guarded by a role check. A menu shows a link to
that route. Two implementations of "does this user have the role" now exist —
one in the route, one in the menu — and they will drift. The user sees a
link they cannot use, or is denied a page the menu never offered.

**The fix.** Declare the requirement **once**, on the route that enforces
it, and have both consumers read that declaration.

**Step 1 — one constant, declared by the enforcer:**

```ts
// frontend_old/src/routes/_authenticated/_admin.tsx:18
const REQUIRED_ROLES: readonly [AppRole, ...AppRole[]] = ['ADMIN'];
```

**Step 2 — the route publishes it as `staticData`:**

```ts
// frontend_old/src/routes/_authenticated/_admin.tsx:51-54
export const Route = createFileRoute('/_authenticated/_admin')({
  staticData: { roles: REQUIRED_ROLES },
  component: AdminRoleLayout,
});
```

**Step 3 — the gate reads the same constant:**

```ts
// frontend_old/src/routes/_authenticated/_admin.tsx:36
const canAccess = hasRole(roles, REQUIRED_ROLES);
```

**Step 4 — the menu reads the same constant, through the parent chain:**

```ts
// frontend_old/src/components/layouts/useNavEntries.ts
const required = requiredRoles(route);
if (required !== undefined && !hasRole(roles, required)) continue;
```

**The payoff.** Removing the `REQUIRED_ROLES` declaration removes the menu
entry **and** the gate, at the same time, from one edit. There is no second
place to forget. The reference calls this the *single-declaration doctrine*.

**The same pattern for connectivity and feature flags:**

```ts
// frontend_old/src/routes/_authenticated/_offline.tsx:13,27-34
const OFFLINE_ONLY = true;

export const Route = createFileRoute('/_authenticated/_offline')({
  staticData: { offlineOnly: OFFLINE_ONLY },
  beforeLoad: () => {
    if (onlineStore.getState().isOnline) {
      throw redirect({ to: '/dashboard', replace: true });
    }
  },
  component: OfflineLayout,
});
```

```ts
// frontend_old/src/routes/_authenticated/_admin/users.tsx:34-38
staticData: {
  nav: { label: 'Users', icon: UserMultiple, order: 20 },
  breadcrumb: 'Users',
  featureFlag: FEATURES.USER_MANAGEMENT,
},
```

…with the gate reading the **same** `FEATURES` constant:

```ts
// frontend_old/src/routes/_authenticated/_admin/users.tsx:39-46
beforeLoad: ({ context }) => {
  if (!context.tenant?.features?.[FEATURES.USER_MANAGEMENT]) {
    throw notFound();
  }
},
```

---

## 8. The three cross-cutting concerns, end to end

### 8.1 Auth gate

**The reference implementation** — a pathless layout under the root that
persists the attempted URL and starts the OIDC sign-in.

```tsx
// frontend_old/src/routes/_authenticated.tsx:19-55
export const AuthenticatedLayout = () => {
  const auth = useAuth();
  const navigate = useNavigate();
  const { pathname, searchStr } = useRouterState({ select: (s) => s.location });

  useEffect(() => {
    if (!auth.isLoading && !auth.isAuthenticated) {
      /* Persist the attempted URL — path AND query string — so we can
         restore it after OIDC login completes. The landing page reads
         this value post-login, sanitises it, and navigates there.
         `navigate` is intentionally unused in the dependency list:
         signinRedirect() leaves the SPA entirely. */
      if (pathname !== '/login') {
        persistRedirectUrl(`${pathname}${searchStr}`);
      }
      void auth.signinRedirect();
    }
  }, [auth, pathname, searchStr, navigate]);

  if (auth.isLoading) {
    return <Loading withOverlay description="Loading authentication…" />;
  }

  if (!auth.isAuthenticated) {
    return <Loading withOverlay description="Redirecting to sign in…" />;
  }

  return (
    <AppShell>
      <Outlet />
    </AppShell>
  );
};

export const Route = createFileRoute('/_authenticated')({
  component: AuthenticatedLayout,
});
```

Source: `frontend_old/src/routes/_authenticated.tsx:19-55` (verbatim).

**What to notice.**

- The guard is **effect-based**, not `beforeLoad`. The reason is specific:
  `beforeLoad` cannot call hooks, and the reference's auth state lives in
  React (`useAuth()` from `react-oidc-context`). The redirect therefore
  happens after the first paint.
- The attempted URL is persisted with **path AND query string** —
  `${pathname}${searchStr}` — so `/users?page=2` comes back as
  `/users?page=2`, not `/users`.
- The `/login` path is excluded from persistence to avoid storing a
  redirect to the sign-in page itself.

**The Cognito/Amplify port.** The shape is identical; the sign-in call and
the session read change.

```tsx
// src/routes/_authenticated.tsx — Cognito variant (illustrative)
import { createFileRoute, Outlet, useRouterState } from '@tanstack/react-router';
import { signInWithRedirect } from 'aws-amplify/auth';
import { useEffect } from 'react';

import { useCognitoSession } from '@/auth/useCognitoSession';

import { persistRedirectUrl } from './-redirectStorage';

export const AuthenticatedLayout = () => {
  const { isLoading, isAuthenticated } = useCognitoSession();
  const { pathname, searchStr } = useRouterState({ select: (s) => s.location });

  useEffect(() => {
    if (!isLoading && !isAuthenticated) {
      if (pathname !== '/signin') {
        persistRedirectUrl(`${pathname}${searchStr}`);
      }
      // Cognito hosted UI — the Amplify v6 equivalent of signinRedirect().
      void signInWithRedirect();
    }
  }, [isLoading, isAuthenticated, pathname, searchStr]);

  if (isLoading) {
    return <Loading withOverlay description="Loading authentication…" />;
  }
  if (!isAuthenticated) {
    return <Loading withOverlay description="Redirecting to sign in…" />;
  }

  return (
    <AppShell>
      <Outlet />
    </AppShell>
  );
};

export const Route = createFileRoute('/_authenticated')({
  component: AuthenticatedLayout,
});
```

**Or — the stronger `beforeLoad` form.** Because Cognito's session is
readable from a plain async function (`fetchAuthSession()`), the port does
**not** have to use an effect. It can resolve the session in `beforeLoad` and
redirect before the first paint:

```ts
// src/routes/_authenticated.tsx — Cognito variant, beforeLoad gate (illustrative)
import { createFileRoute, Outlet, redirect } from '@tanstack/react-router';
import { fetchAuthSession } from 'aws-amplify/auth';

export const Route = createFileRoute('/_authenticated')({
  beforeLoad: async () => {
    const session = await fetchAuthSession();
    if (!session.tokens?.accessToken) {
      throw redirect({ to: '/signin', replace: true });
    }
  },
  component: AuthenticatedLayout,
});
```

> **The Cognito ID-token vs access-token difference.** The **access token**
> is what an API validates, and it renews silently: `fetchAuthSession()`
> refreshes the session whenever the tokens have expired and a valid refresh
> token is present. The **ID token** carries the identity claims
> (`cognito:groups`, `email`, `username`, `auth_time`) and rides the same
> session, so a refresh renews it too — but it is the token that most often
> needs a **real re-sign-in**: a backend that validates it usually cares about
> claims a refresh does not restore, and an ID token minted for the wrong
> audience stays wrong after a refresh. Practically: a 401 from the API is
> not a plain expiry (the access token was already fresh); sign out, then
> sign in again. The full recipe is in
> [Porting the HTTP Layer to Another Project](Porting-HTTP-Layer-to-Another-Project).

**The root route's global 401 listener.** The reference registers a window
listener that starts the sign-in flow when the API reports a 401:

```tsx
// frontend_old/src/routes/__root.tsx:74-86
const RootRoute = () => {
  const auth = useAuth();

  /* Redirect to Keycloak when a 401 is received from the API. */
  useEffect(() => {
    const handleUnauthorized = () => {
      void auth.signinRedirect();
    };
    globalThis.addEventListener('auth:unauthorized', handleUnauthorized);
    return () => {
      globalThis.removeEventListener('auth:unauthorized', handleUnauthorized);
    };
  }, [auth]);

  return (
    <>
      <HeadContent />
      <Outlet />
    </>
  );
};
```

Source: `frontend_old/src/routes/__root.tsx:74-98` (the `RootRoute` body,
condensed).

### 8.2 RBAC gate

**The claim seam — the one place that knows the IdP's token shape.**

```ts
// frontend_old/src/auth/roles.ts
export const ROLES = ['ADMIN', 'VIEWER', 'AUDITOR', 'SUBMITTER'] as const;

export type AppRole = (typeof ROLES)[number];

const ROLE_SET: ReadonlySet<string> = new Set(ROLES);

const isAppRole = (value: string): value is AppRole => ROLE_SET.has(value);

const isRecord = (value: unknown): value is Record<string, unknown> =>
  typeof value === 'object' && value !== null && !Array.isArray(value);

export const extractRoles = (profile: UserProfile | undefined): readonly AppRole[] => {
  if (!isRecord(profile)) return [];

  const realmAccess = profile.realm_access;
  if (!isRecord(realmAccess)) return [];

  const rawRoles = realmAccess.roles;
  if (!Array.isArray(rawRoles)) return [];

  return rawRoles.filter((role): role is AppRole => typeof role === 'string' && isAppRole(role));
};

export const hasRole = (
  roles: readonly AppRole[],
  required: readonly [AppRole, ...AppRole[]],
): boolean => required.some((role) => roles.includes(role));
```

Source: `frontend_old/src/auth/roles.ts` (verbatim, JSDoc trimmed).

The JSDoc on `extractRoles` names it as *the single seam between the
identity provider's token shape and the rest of the application*.

**The hook.**

```ts
// frontend_old/src/auth/useRoles.ts
export const useRoles = (): UseRolesResult => {
  const auth = useAuth();
  return useMemo(
    () => ({
      roles: extractRoles(auth.user?.profile),
      isLoading: auth.isLoading,
    }),
    [auth.user, auth.isLoading],
  );
};
```

Source: `frontend_old/src/auth/useRoles.ts` (verbatim, JSDoc trimmed).

**The gate layout.** `_admin` is pathless, so `/users` stays `/users`.

```tsx
// frontend_old/src/routes/_authenticated/_admin.tsx:33-54
export const AdminRoleLayout = () => {
  const { roles, isLoading } = useRoles();
  const navigate = useNavigate();
  const canAccess = hasRole(roles, REQUIRED_ROLES);

  useEffect(() => {
    if (!isLoading && !canAccess) {
      void navigate({ to: '/unauthorized', replace: true });
    }
  }, [isLoading, canAccess, navigate]);

  if (isLoading || !canAccess) {
    return <Loading withOverlay description="Checking access…" />;
  }

  return <Outlet />;
};

export const Route = createFileRoute('/_authenticated/_admin')({
  staticData: { roles: REQUIRED_ROLES },
  component: AdminRoleLayout,
});
```

Source: `frontend_old/src/routes/_authenticated/_admin.tsx:33-54` (verbatim).

**The denial route must live outside the gate.** `/unauthorized` sits under
`_authenticated` but **not** under `_admin`, so a denied user can always
reach it. If it lived under `_admin`, the denial page would be gated by the
same rule that produced the denial.

**The Cognito claim swap.** Keycloak's `realm_access.roles` becomes
Cognito's `cognito:groups`.

| | Reference (Keycloak) | Port (Cognito) |
|---|---|---|
| Claim path | `profile.realm_access.roles` | `token.payload['cognito:groups']` |
| Where it lives | the decoded OIDC profile | the JWT payload — present in **both** the access token and the ID token |
| Normaliser | `extractRoles(profile)` | `extractGroups()` |

```ts
// src/auth/groups.ts — Cognito variant (illustrative)
import { fetchAuthSession } from 'aws-amplify/auth';

/** Application groups defined in the Cognito user pool. */
export const GROUPS = ['ADMIN', 'VIEWER', 'AUDITOR', 'SUBMITTER'] as const;

export type AppGroup = (typeof GROUPS)[number];

const GROUP_SET: ReadonlySet<string> = new Set(GROUPS);

const isAppGroup = (value: unknown): value is AppGroup =>
  typeof value === 'string' && GROUP_SET.has(value);

/**
 * Extract the application groups from the current session.
 *
 * Cognito puts `cognito:groups` in both the access token and the ID token.
 * This reads the access token; switch to `idToken` if the pool issues
 * groups only in the ID token.
 */
export const extractGroups = async (): Promise<readonly AppGroup[]> => {
  try {
    const session = await fetchAuthSession();
    const raw = session.tokens?.accessToken?.payload?.['cognito:groups'];
    if (!Array.isArray(raw)) return [];
    return raw.filter(isAppGroup);
  } catch {
    return [];
  }
};

export const hasGroup = (
  groups: readonly AppGroup[],
  required: readonly [AppGroup, ...AppGroup[]],
): boolean => required.some((group) => groups.includes(group));
```

**The hook shape** for the Cognito port. Note that Cognito's session read is
async, which is what makes the `beforeLoad` gate viable:

```ts
// src/auth/useCognitoSession.ts — illustrative
import { fetchAuthSession } from 'aws-amplify/auth';
import { useEffect, useState } from 'react';

export interface CognitoSessionState {
  readonly groups: readonly AppGroup[];
  readonly isLoading: boolean;
  readonly isAuthenticated: boolean;
}

export const useCognitoSession = (): CognitoSessionState => {
  const [state, setState] = useState<CognitoSessionState>({
    groups: [],
    isLoading: true,
    isAuthenticated: false,
  });

  useEffect(() => {
    let cancelled = false;
    void (async () => {
      try {
        const session = await fetchAuthSession();
        const raw = session.tokens?.accessToken?.payload?.['cognito:groups'];
        if (cancelled) return;
        setState({
          groups: Array.isArray(raw) ? raw.filter(isAppGroup) : [],
          isLoading: false,
          isAuthenticated: Boolean(session.tokens?.accessToken),
        });
      } catch {
        if (!cancelled) {
          setState({ groups: [], isLoading: false, isAuthenticated: false });
        }
      }
    })();
    return () => {
      cancelled = true;
    };
  }, []);

  return state;
};
```

**The `beforeLoad` variant is stronger** — it denies before the first paint
and before any loader fires:

```ts
// src/routes/_authenticated/_admin.tsx — Cognito variant (illustrative)
import { createFileRoute, Outlet, redirect } from '@tanstack/react-router';

import { extractGroups, hasGroup } from '@/auth/groups';

const REQUIRED_GROUPS = ['ADMIN'] as const;

export const Route = createFileRoute('/_authenticated/_admin')({
  staticData: { roles: REQUIRED_GROUPS },
  beforeLoad: async () => {
    const groups = await extractGroups();
    if (!hasGroup(groups, REQUIRED_GROUPS)) {
      throw redirect({ to: '/unauthorized', replace: true });
    }
  },
  component: () => <Outlet />,
});
```

### 8.3 Offline gate

**The reference implementation** — the one gate in the reference that is
already a `beforeLoad`.

```ts
// frontend_old/src/routes/_authenticated/_offline.tsx:25-36
export const OfflineLayout = () => <Outlet />;

export const Route = createFileRoute('/_authenticated/_offline')({
  staticData: { offlineOnly: OFFLINE_ONLY },
  beforeLoad: () => {
    if (onlineStore.getState().isOnline) {
      // eslint-disable-next-line @typescript-eslint/only-throw-error -- TanStack Router treats a thrown Redirect as navigation control flow, not an error.
      throw redirect({ to: '/dashboard', replace: true });
    }
  },
  component: OfflineLayout,
});
```

Source: `frontend_old/src/routes/_authenticated/_offline.tsx:25-36` (verbatim).

**Why a `beforeLoad` gate is stronger than a post-paint HOC guard.** The
upstream reference implementation this was ported from used a
`withOfflineSupport` higher-order component that redirects in a
`useLayoutEffect` — **after** the first paint, rendering `null` meanwhile.
The `beforeLoad` gate is:

- **Pre-render.** The subtree never mounts, so nothing flashes and the
  user never sees a half-rendered offline page.
- **Deterministic.** The decision is made once, from a synchronous read of
  the connectivity store, before any async work begins.
- **Loader-proof.** No loader for the offline subtree ever runs, so no
  network request is made for a page the user cannot use.
- **Back-proof.** `replace: true` keeps the browser Back button from
  re-entering the gated URL, which would otherwise bounce the user through
  the gate again.

**The connectivity store lives outside React.** A `beforeLoad` has no
component instance and no hook, so it reads the store synchronously.

```ts
// frontend_old/src/offline/onlineStore.ts
let isOnline: boolean = navigator.onLine;

const setOnline = (value: boolean): void => {
  if (isOnline === value) return;   // change-only notification
  isOnline = value;
  for (const listener of listeners) listener();
};

window.addEventListener('online', () => { setOnline(true); });
window.addEventListener('offline', () => { setOnline(false); });

export const useOnlineMode = (): boolean =>
  useSyncExternalStore(onlineStore.subscribe, onlineStore.getSnapshot);
```

Source: `frontend_old/src/offline/onlineStore.ts` (core, verbatim).

**The gate is nested under the auth layout**, so an offline page still
renders inside the app shell and auth still gates it. Offline is not a
substitute for authentication.

**The nav side.** The connectivity axis is inherited the same way roles are:

```ts
// frontend_old/src/components/layouts/useNavEntries.ts
const offlineOnly = inheritFlag(route, 'offlineOnly');
if (isOnline ? offlineOnly : !(inheritFlag(route, 'offlineReady') || offlineOnly)) {
  continue;
}
```

Source: `frontend_old/src/components/layouts/useNavEntries.ts` (verbatim).

The rule: **online** hides `offlineOnly` entries; **offline** keeps only
`offlineReady || offlineOnly` — anything needing live data would fail its
loader.

**`offlineReady` marks; `offlineOnly` gates.** `offlineReady` is a marker
with no render restriction: it keeps a menu entry visible while offline,
asserting that the route's shell is precached and its data path is queue- or
cache-based.

---

## 9. The other yards

### 9.1 Redirect hardening and persist/restore

The whole policy is one function.

```ts
// frontend_old/src/routes/-redirectStorage.ts:58-69
export const getSafeRedirectTarget = (value: string | null): string | null => {
  if (!value || !value.startsWith('/') || value.startsWith('//')) return null;

  try {
    const parsed = new URL(value, globalThis.location.origin);
    if (parsed.origin !== globalThis.location.origin) return null;
    if (parsed.pathname === '/' || parsed.pathname === '/dashboard') return null;
    return `${parsed.pathname}${parsed.search}${parsed.hash}`;
  } catch {
    return null;
  }
};
```

Source: `frontend_old/src/routes/-redirectStorage.ts:58-69` (verbatim).

Rejection cases:

| Rejected value | Why |
|---|---|
| `null` / empty | nothing stored |
| `https://evil.example/...` | absolute URL — **any origin, including the current one**; strict path-only policy |
| `//evil.example/...` | protocol-relative URL, treated as absolute by browsers |
| `javascript:...`, `evil.com` | no leading `/` |
| `/` and `/dashboard` | restore-loop protection — those routes mount the restore logic |

The storage helpers (`persistRedirectUrl`, `readPersistedRedirect`,
`clearPersistedRedirect`) are all try/catch-safe, so private-browsing quota
failures do not break the app.

### 9.2 Route loaders and pending states

The loader pattern, in full:

```ts
// frontend_old/src/routes/_authenticated/dashboard.tsx
export const Route = createFileRoute('/_authenticated/dashboard')({
  loader: ({ context: { queryClient } }) =>
    queryClient.query({ ...meQueryOptions(), staleTime: 'static' }).catch(redirectOnUnauthorized),
  component: DashboardPage,
});
```

The 401 handling is a dash-prefixed helper:

```ts
// frontend_old/src/routes/-loaderRedirect.ts:24-33
export const redirectOnUnauthorized = (error: unknown): never => {
  if (error instanceof HttpError && error.status === 401) {
    // eslint-disable-next-line @typescript-eslint/only-throw-error -- TanStack Router treats a thrown Redirect as navigation control flow, not an error.
    throw redirect({ to: '/' });
  }
  if (error instanceof Error) {
    throw error;
  }
  throw new Error('Route loader failed with a non-Error value');
};
```

Source: `frontend_old/src/routes/-loaderRedirect.ts:24-33` (verbatim).

**The pending overlay** is the three router options from Section 6:
`defaultPendingComponent`, `defaultPendingMs: 250`, `defaultPendingMinMs: 300`.

**Loader data is read by the page**, never by the route file:

```tsx
// frontend_old/src/pages/UsersPage/index.tsx:95
const usersPageData = routeApi.useLoaderData();
// usersPageData.content is the paginated list
```

where `routeApi` is created once at module scope:

```tsx
// frontend_old/src/pages/UsersPage/index.tsx:37
const routeApi = getRouteApi('/_authenticated/_admin/users/');
```

`Route.useLoaderData()` is not an option in a split file — the route file
imports the page, so the reverse import would be circular. `getRouteApi` is
the documented pattern for split files, and the route id must match exactly
— including the trailing slash on an index route
(`/_authenticated/_admin/users/`, not `/_authenticated/_admin/users`).

**Loader caching:** `staleTime: 'static'` on the query options means the
loader never refetches on a cached navigation. `staleTime`/`gcTime` on the
route options are the router-level equivalents for routes that use the
router's own loader cache rather than a query client.

### 9.3 Per-route error components

The global default:

```ts
// frontend_old/src/router.tsx:111
defaultErrorComponent: GlobalErrorPage,
```

The per-route override:

```ts
// frontend_old/src/routes/_authenticated/_admin/users/index.tsx:42
errorComponent: UsersLoadError,
```

The rationale: when only the list failed to load, an inline notification in
the table area beats a full-page reset that throws away the page shell.

> **Splitter gotcha.** `autoCodeSplitting` wraps a route file's `component`
> **and** `errorComponent` references in a `Lazy` dynamic-import wrapper, so
> `Route.options.errorComponent` in a test is the wrapper, not the component.
> Assert wiring on the route
> (`expect(Route.options.errorComponent).toBeDefined()`) and test behavior by
> importing the component from its page module.

### 9.4 The branded catch-all 404

```tsx
// frontend_old/src/routes/_authenticated/$.tsx:18-21
export const Route = createFileRoute('/_authenticated/$')({
  head: ({ match }) => pageHead('Page not found', match.context),
  component: NotFoundPage,
});
```

Source: `frontend_old/src/routes/_authenticated/$.tsx:18-21` (verbatim).

Why it lives **inside** the auth layout:

- Unknown URLs never reach the root's `notFoundComponent` — the catch-all
  claims them first, inside the shell, with full navigation.
- The `_authenticated` guard still runs first, so an unauthenticated hit
  redirects to sign-in instead of showing a 404.
- Static routes always outrank a catch-all, so real pages are unaffected.

The root's `notFoundComponent` remains the safety net for explicit
`throw notFound()` markers (flag-gated sections):

```tsx
// frontend_old/src/routes/__root.tsx:39-61, 105
const NotFoundFallback = () => {
  const auth = useAuth();

  useEffect(() => {
    if (!auth.isLoading && !auth.isAuthenticated) {
      void auth.signinRedirect();
    }
  }, [auth]);

  if (auth.isLoading) return <Loading withOverlay description="Loading…" />;
  if (!auth.isAuthenticated) return null; // signing in…

  return (
    <AppShell>
      <NotFoundPage />
    </AppShell>
  );
};

export const Route = createRootRouteWithContext<AppRouterContext>()({
  head: ({ match }) => ({ meta: [{ title: baseTitle(match.context) }] }),
  component: RootRoute,
  notFoundComponent: NotFoundFallback,
});
```

Source: `frontend_old/src/routes/__root.tsx:39-61` and `:101-106` (verbatim,
the devtools `<Suspense>` block omitted).

> **A thrown `notFound()` unmounts the matched child subtree.** The parent
> layouts do **not** stay mounted, so the fallback supplies its own
> `AppShell`. This surprises people who expect the shell to survive.

### 9.5 The side-nav registry

The registry reads `router.routesById` — **not** `router.state.matches`.

```ts
// frontend_old/src/components/layouts/useNavEntries.ts
export const useNavEntries = (): NavMenuItem[] => {
  const router = useRouter();
  const { roles } = useRoles();
  const tenant = useTenant();
  const isOnline = useOnlineMode();

  return useMemo(
    () => buildNavEntries(Object.values(router.routesById), roles, tenant, isOnline),
    [router, roles, tenant, isOnline],
  );
};
```

Source: `frontend_old/src/components/layouts/useNavEntries.ts` (verbatim).

The pure projection:

```ts
// frontend_old/src/components/layouts/useNavEntries.ts
export const buildNavEntries = (
  routes: readonly NavSourceRoute[],
  roles: readonly AppRole[],
  tenant: TenantConfig | undefined,
  isOnline: boolean,
): NavMenuItem[] => {
  const entries: NavMenuItem[] = [];

  for (const route of routes) {
    const nav = route.options.staticData?.nav;
    if (nav === undefined) continue;

    const flag = route.options.staticData?.featureFlag;
    if (flag !== undefined && !isFeatureEnabled(tenant, flag)) continue;

    const required = requiredRoles(route);
    if (required !== undefined && !hasRole(roles, required)) continue;

    const offlineOnly = inheritFlag(route, 'offlineOnly');
    if (isOnline ? offlineOnly : !(inheritFlag(route, 'offlineReady') || offlineOnly)) {
      continue;
    }

    entries.push({ ...nav, to: route.fullPath });
  }

  return entries.sort((a, b) => a.order - b.order);
};
```

Source: `frontend_old/src/components/layouts/useNavEntries.ts` (verbatim).

Three rules:

- **`staticData.nav` presence is the visibility axis.** A route without it
  is never a menu entry. There is no second list anywhere.
- **Order numbers leave gaps** (10, 20, …) so entries can be inserted
  without renumbering.
- **`to` projects `fullPath` with pathless segments excluded** — `/users`,
  not `/_authenticated/_admin/users`.

### 9.6 Feature flags per route

```ts
// frontend_old/src/routes/_authenticated/_admin/users.tsx:39-46
beforeLoad: ({ context }) => {
  if (!context.tenant?.features?.[FEATURES.USER_MANAGEMENT]) {
    throw notFound();
  }
},
```

The doctrine:

- **The gate reads `FEATURES` constants, never raw strings.** The same
  constant is the nav filter's `featureFlag` value, so the menu and the gate
  cannot disagree.
- **It fails closed.** A missing tenant or a missing flag entry is treated
  as disabled.
- **The flag gate lives on the section layout, not on `_admin`.** Feature
  flags never leak into the RBAC role guard.

### 9.7 Scroll restoration

Covered in [6.3](#63-scrollrestoration-true). The wiring is one option;
the behaviour is per-URL.

### 9.8 Intent preloading

Covered in [6.2](#62-defaultpreload-intent-and-the-gates). The wiring is two
options; the important property is that `beforeLoad` gates still run on
preload.

### 9.9 View transitions

Covered in [6.4](#64-defaultviewtransition-and-the-reduced-motion-guard).
The per-navigation opt-out:

```ts
// illustrative — the post-login landing → app redirect opts out
void navigate({ to: '/dashboard', replace: true, viewTransition: false });
```

A full document load (an OIDC or Cognito round trip) is structurally never
animated, so the opt-out matters mostly for in-app transitions that follow a
sign-in.

### 9.10 Head and doc-title sync

The root route supplies the base title; each page supplies its own.

```ts
// frontend_old/src/routes/-head.ts
export const baseTitle = (context: TitleContext): string =>
  context?.tenant?.displayName ?? FALLBACK_BASE_TITLE;

export const pageHead = (title: string, context: TitleContext) => ({
  meta: [{ title: `${title} · ${baseTitle(context)}` }],
});
```

Source: `frontend_old/src/routes/-head.ts` (verbatim, types trimmed).

**Title precedence.** TanStack resolves head entries leaf → root and keeps
the **first** title, so the deepest match wins. Page titles are
self-contained (`"Users · Forest"`), and the root's plain base title only
shows on routes that declare no `head`.

**`match.context`, not `context`.** The router context arrives in a route's
`head()` through the **match**, not as a `context` prop:

```tsx
head: ({ match }) => pageHead('Users', match.context),
```

**`HeadContent` materialises the tags.** React 19 hoists them into
`<head>`:

```tsx
// frontend_old/src/routes/__root.tsx:88-98
return (
  <>
    <HeadContent />
    <Outlet />
  </>
);
```

### 9.11 Route telemetry

Covered in [7.16](#716-a-global-interceptor). The privacy ladder is worth
stating on its own:

- **Pathnames only.** Never query values, never tokens, never profile data.
- **`routeIds`** are the stable matched-route chain (root → leaf).
- **`sessionId`** is an opaque per-tab identifier (a random UUID in
  `sessionStorage`), never a user identity.
- **Timing** is `onBeforeNavigate` → `onRendered` in milliseconds.

---

## 10. Typed search params

The full flow, in four steps:

```text
URL ?page=2
  → validateSearch (Standard Schema; zod direct, no adapter)
  → typed search object
  → loaderDeps: ({ search }) => ({ page: search.page })
  → loader receives { deps: { page } }     ← loaders have NO `search` field
  → component reads it with Route.useSearch()
```

**The schema** goes straight into `validateSearch` — Standard Schema is
native in this router version, so there is **no `@tanstack/zod-adapter`** and
no adapter package of any kind:

```ts
const usersSearchSchema = z.object({
  page: z.number().int().min(1).default(1).catch(1),
});
```

**The router's `defaultParseSearch` is `parseSearchWith(JSON.parse)`.** So
`?page=2` arrives as the number `2`, and a letter-starting value
(`?page=oops`) stays a string. A plain `z.number()` is correct — no
`z.coerce` needed.

**`search.strict` defaults to `false`**, so unknown params are tolerated.
Validation runs **per match, parent → child**.

**`beforeLoad` DOES receive typed search** (`BeforeLoadContextOptions`
extends `FullSearchSchemaOption`), so a gate can read it.

**The real hook is `Route.useSearch()`.** There is no
`Route.useValidatedSearch()` — the stub that cited it cited a phantom API.

**`.default(1)` keeps the default out of the URL** — `/users` stays `/users`,
and `/users?page=2` is explicit. **`.catch(1)` absorbs garbage** — a
hand-edited URL never breaks navigation.

For the full treatment — schema design, per-param coercion, the headless
URL test suite, and the "no adapter" rule with its provenance — see
[Typed Query String URLs](Typed-Query-String-URLs).

---

## 11. Testing

### 11.1 The memory-history seam

The router factory takes an optional `history`, which is the seam that makes
real URLs testable headlessly.

```ts
// frontend_old/src/router.tsx:65-72
export const createAppRouter = (
  context: AppRouterContext,
  options?: { history?: RouterHistory },
) => {
  return createRouter({
    routeTree,
    history: options?.history,
    context,
    // ...
  });
};
```

```ts
// frontend_old/src/main.tsx — production: no history override
const router = createAppRouter({ queryClient, tenant });
```

A headless test drives a real URL string through a real router:

```ts
// illustrative — a full router test over a real URL
import { createMemoryHistory } from '@tanstack/history';
import { describe, expect, it } from 'vitest';

import { createAppRouter } from '../router';

const makeRouter = (url: string) =>
  createAppRouter(
    { queryClient },
    { history: createMemoryHistory({ initialEntries: [url] }) },
  );

describe('the users route', () => {
  it('validates the page search param and renders the right page', async () => {
    const router = makeRouter('/users?page=2');
    await router.load();

    const match = router.state.matches.find(
      (m) => m.routeId === '/_authenticated/_admin/users/',
    );

    expect(match?.search).toEqual({ page: 2 });
    expect(router.state.location.href).toBe('/users?page=2');
  });

  it('normalises a hand-edited page param instead of failing', async () => {
    const router = makeRouter('/users?page=oops');
    await router.load();

    const match = router.state.matches.find(
      (m) => m.routeId === '/_authenticated/_admin/users/',
    );

    expect(match?.search).toEqual({ page: 1 });
  });
});
```

`createMemoryHistory({ initialEntries: [url] })` is exported by
`@tanstack/history` and takes an array of initial URL strings. `await
router.load()` resolves the current location, running the whole match →
validate → beforeLoad → loader pipeline.

### 11.2 Testing a gate in isolation

A `beforeLoad` is a plain function. Call it directly and assert on what it
throws.

```ts
// illustrative — gate unit test, no router needed
import { describe, expect, it } from 'vitest';

import { createRoleGate } from '@/routing/gates/createRoleGate';

const REQUIRED = ['ADMIN'] as const;

describe('createRoleGate', () => {
  it('passes when the user holds a required role', () => {
    const gate = createRoleGate({ roles: REQUIRED, redirectTo: '/unauthorized' });
    expect(() => gate({ context: { groups: ['ADMIN'] } })).not.toThrow();
  });

  it('throws a redirect when the user lacks the role', () => {
    const gate = createRoleGate({ roles: REQUIRED, redirectTo: '/unauthorized' });
    expect(() => gate({ context: { groups: ['VIEWER'] } })).toThrow();
  });
});
```

**The stronger version — assert the redirect target, not just that it
threw.** The thrown value is a redirect object; its `to` is the destination.

```ts
// illustrative
try {
  gate({ context: { groups: ['VIEWER'] } });
  expect.unreachable('the gate should have thrown');
} catch (error) {
  expect(error).toMatchObject({ to: '/unauthorized' });
}
```

**The integration version — a full router over a real URL:**

```ts
// illustrative — the offline gate redirects an online visitor
const router = createAppRouter(
  { queryClient },
  { history: createMemoryHistory({ initialEntries: ['/outbox'] }) },
);
await router.load();

expect(router.state.location.pathname).toBe('/dashboard');
```

### 11.3 What to test where

| Kind of test | Where it lives | What it proves |
|---|---|---|
| Gate policy | Beside the gate factory | The policy, with no router |
| Route wiring | Beside the route file | `Route.options.beforeLoad` exists, `loaderDeps` projects correctly |
| Full navigation | Beside the route file | A real URL resolves to the right match, search, and href |
| Component behaviour | Beside the page | Rendering, user interaction, error states |

**The `autoCodeSplitting` caveat applies to tests too.** Assert wiring on the
route (`expect(Route.options.errorComponent).toBeDefined()`), and test
behaviour by importing the component from its page module.

---

## 12. Anti-patterns

### 12.1 A guard implemented as a component effect

```tsx
// ✗ WRONG — the page paints before the redirect
export const BadAdminLayout = () => {
  const { roles, isLoading } = useRoles();
  const navigate = useNavigate();

  useEffect(() => {
    if (!isLoading && !hasRole(roles, REQUIRED_ROLES)) {
      void navigate({ to: '/unauthorized', replace: true });
    }
  }, [isLoading, roles, navigate]);

  return <Outlet />;   // ← children render before the effect runs
};
```

**Why this is wrong:** the children mount and their loaders may already be
in flight before the effect runs. The user sees a flash of the guarded
content, and the loader has already fetched data the user is not allowed to
see. The `beforeLoad` gate has neither problem.

**The honest caveat:** this is the shape the reference implementation ships
for the auth and RBAC gates, because those gates depend on React-only state
(`useAuth()`, `useRoles()`) that `beforeLoad` cannot read. The fix is not
"never use an effect" — it is **move the state out of React first** so the
gate can run pre-render. In the Cognito port, `fetchAuthSession()` is a
plain async function, so the gate *can* be a `beforeLoad`.

### 12.2 Gate logic duplicated between the route and the menu

```tsx
// ✗ WRONG — two implementations of one policy
// route gate:
const canAccess = hasRole(roles, ['ADMIN']);
// menu filter, in another file:
if (!roles.includes('ADMIN')) continue;
```

**Why this is wrong:** the two copies drift. Someone adds a second role to
the route gate and forgets the menu, or vice versa. The user sees a link
they cannot use, or is denied a page the menu offered. Declare the
requirement once and let `staticData` carry it — see
[7.17](#717-the-staticdata-single-source-of-truth-pattern).

### 12.3 A loader reading `search`

```ts
// ✗ WRONG — `search` does not exist on the loader context in v1.170.42
export const Route = createFileRoute('/users/')({
  loader: ({ search }) => fetchUsers(search.page),
});
```

**Why this is wrong:** `LoaderFnContext` has no `search` field — neither in
its type nor at runtime. The loader silently receives `undefined` (or a
type error). The seam is `loaderDeps` → `deps`:

```ts
// ✓ RIGHT
export const Route = createFileRoute('/users/')({
  validateSearch: usersSearchSchema,
  loaderDeps: ({ search }) => ({ page: search.page }),
  loader: ({ deps }) => fetchUsers(deps.page),
});
```

### 12.4 Hand-editing `routeTree.gen.ts`

```ts
// ✗ WRONG — routeTree.gen.ts is generated output
// (manual edit) export const routeTree = ... // hand-written children
```

**Why this is wrong:** the next codegen run overwrites it, silently
reverting whatever you changed. The file is regenerated on every dev-server
start and every build, so the change may not even survive the next
`npm run dev`.

### 12.5 Registering a route by hand

```ts
// ✗ WRONG — mixing the code-based and file-based models
import { createRoute, rootRouteWithContext } from '@tanstack/react-router';

const LegacyRoute = createRoute({
  getParentRoute: () => rootRouteWithContext(),
  path: '/legacy',
  component: LegacyPage,
});

// and then hand-merging it into the generated tree
```

**Why this is wrong:** a file-based project has exactly one source of truth
for its routes — the files in `src/routes/`. A hand-registered route is
invisible to the codegen, so it does not get code-split, it does not get a
typed id, and a `Link` to it fails to compile because the generated
`FileRoutesByPath` union does not contain it.

The migration path runs the other way: convert the code-based route into a
file (`src/routes/legacy.tsx` exporting a `createFileRoute`) and let the
plugin pick it up. The upstream reference app this project was ported from
is entirely code-based — that is the shape being moved away from, not a
pattern to reintroduce.

### 12.6 `beforeLoad` doing data fetching

```ts
// ✗ WRONG — a gate that fetches
export const Route = createFileRoute('/_authenticated/_admin/users')({
  beforeLoad: async ({ context }) => {
    const users = await fetchUsers();        // ← a loader's job
    if (!users.length) throw notFound();
  },
});
```

**Why this is wrong:** a `beforeLoad` runs on every navigation, including
**preloads**. A hover on a link fires the gate, so the fetch happens on
hover, and it happens again on the click if the preload was not reused. It
also blocks the whole navigation on a network round trip, and it makes the
gate untestable without a network. Put the fetch in the `loader` and the
decision in the `beforeLoad` — the loader's result is available to the
component, and the gate stays a pure function of local state.

### 12.7 A gate that redirects to the page it is guarding

```ts
// ✗ WRONG — infinite redirect loop
export const Route = createFileRoute('/_authenticated/_admin')({
  beforeLoad: ({ context }) => {
    if (!isAdmin(context)) {
      throw redirect({ to: '/_authenticated/_admin', replace: true });
    }
  },
});
```

**Why this is wrong:** the guard rejects the user, then sends them back to
the guarded URL, which rejects them again — forever. The destination must
be a route that is **not** under the gate. The reference puts
`/unauthorized` under `_authenticated` but outside `_admin` for exactly
this reason.

### 12.8 Blocking navigation without `useBlocker`

```ts
// ✗ WRONG — a hand-rolled guard against navigation
export const Route = createFileRoute('/_authenticated/_admin/users/$id/edit')({
  beforeLoad: ({ context }) => {
    if (context.formIsDirty) {
      throw redirect({ to: '/users' });   // ← discards the user's work
    }
  },
});
```

**Why this is wrong:** it does not block the navigation — it *redirects* it,
which silently discards whatever the user was editing. The router has a real
blocking seam: `useBlocker` with `shouldBlockFn`, which stops the
navigation and lets the app ask the user. See
[7.11](#711-seam-10--useblocker).

### 12.9 An event listener that tries to control the navigation

```ts
// ✗ WRONG — an event listener is not a veto
router.subscribe('onBeforeNavigate', (event) => {
  if (!isAuthenticated) {
    void router.navigate({ to: '/signin' });   // ← racing the router
  }
});
```

**Why this is wrong:** the listener is notified, not consulted. It cannot
stop the navigation it was told about; it can only start another one. The
result is a navigation storm (the new navigation fires the same event) and
a confusing history. Use a `beforeLoad` gate for auth decisions.

### 12.10 A menu built from `router.state.matches`

```ts
// ✗ WRONG
const entries = useRouterState({ select: (s) => s.matches })
  .filter((m) => m.routeId !== '__root__')
  .map((m) => m.fullPath);
```

**Why this is wrong:** `matches` holds only the **current branch** — the
ancestors of the page you are on. Projected as a menu, `/dashboard` would
list Dashboard and nothing else. A menu lists destinations you are *not* on.
Read `router.routesById` instead.

---

## 13. Copy-paste checklist

Standing up a new app's router with auth + RBAC + offline gating:

1. **Install** `@tanstack/react-router@^1.170.32`, `@tanstack/router-plugin`, `@tanstack/react-query`, and `zod`.
2. **Configure the Vite plugin** with `tanstackRouter({ target: 'react', autoCodeSplitting: true, routeFileIgnorePattern: '.*\\.unit\\.test\\.[jt]sx?$' })` **before** `react()`.
3. **Declare the router context** in `src/routerContext.ts` — an interface with the services every route needs (query client, tenant, feature-flag source).
4. **Create the root route** with `createRootRouteWithContext<AppRouterContext>()`, render `<HeadContent />` and `<Outlet />`, and set the base `head`.
5. **Add the `Register` augmentation** — `declare module '@tanstack/react-router' { interface Register { router: ... } }` — so navigation is typed.
6. **Create the router factory** `createAppRouter(context, options?)` with `scrollRestoration: true`, the pending trio, `defaultPreload: 'intent'`, `defaultPreloadStaleTime: 30_000`, `defaultViewTransition`, and `defaultErrorComponent`.
7. **Add the `_authenticated` layout** beside an `_authenticated/` folder. Persist the attempted URL (path **and** query string) before redirecting to sign-in.
8. **Sanitize the restore target** with a path-only open-redirect guard that rejects absolute URLs, protocol-relative URLs, and the landing page itself.
9. **Add the `_admin` layout** beside an `_admin/` folder. Declare `REQUIRED_ROLES` once, publish it as `staticData.roles`, and consume it in the gate.
10. **Put the denial route outside the gate** — under `_authenticated`, not under `_admin`.
11. **Add the `_offline` layout** with a `beforeLoad` that throws `redirect({ to: '/dashboard', replace: true })` when the device is online, and `staticData: { offlineOnly: true }`.
12. **Make the connectivity state readable outside React** — an external store with `getState()` for the gate and `useSyncExternalStore` for components.
13. **Extend `StaticDataRouteOption`** in `@tanstack/router-core` with your `nav`, `breadcrumb`, `roles`, `featureFlag`, `offlineOnly`, and `offlineReady` fields.
14. **Build the nav registry** from `router.routesById`, with the parent-chain inheritance walks, and sort by `order`.
15. **Add the catch-all** `_authenticated/$.tsx` and a branded `notFoundPage`; keep the root `notFoundComponent` for `throw notFound()` markers.
16. **Add the loader seam** — `validateSearch` (zod direct), `loaderDeps`, `loader` reading `deps`, and `.catch(redirectOnUnauthorized)`.
17. **Wire the pending overlay** — `defaultPendingComponent`, `defaultPendingMs: 250`, `defaultPendingMinMs: 300`.
18. **Attach the global interceptor** — `router.subscribe('onBeforeNavigate', ...)` and `router.subscribe('onRendered', ...)` in `main.tsx`, outside React, with an unsubscribe teardown.
19. **Wire the memory-history test seam** — `createAppRouter(context, { history: createMemoryHistory({ initialEntries: [url] }) })` + `await router.load()`.
20. **Write the gate tests** — the policy in isolation (call the `beforeLoad`, assert the throw) and the route in integration (drive a real URL).

---

## 14. Related patterns and see also

### Sibling patterns

- [Porting the HTTP Layer to Another Project](Porting-HTTP-Layer-to-Another-Project) — the transport port for the same Cognito/Amplify target: token provider, 401 handling, RBAC claim swap, offline queue.
- [Typed Query String URLs](Typed-Query-String-URLs) — the full typed-search treatment: schema design, coercion, and the headless URL suite.
- [Middleware Authoring Guide](Middleware-Authoring-Guide) — the HTTP-side middleware pipeline. The router has no equivalent; this is what the router's seams are replacing on the client side.
- [Resource Pattern Guide](Resource-Pattern-Guide) — typed resource classes that the loaders call.
- [API Connection Layer Pattern](API-Connection-Layer-Pattern) — the full architecture of the HTTP pipeline.

### In-repo routing documentation (deep dives)

- [File-Based Routing](File-Based-Routing) — the conventions guide: codegen loop, file naming, per-route API table, layout nesting.
- [Routing Overview](Routing-Overview) — the single-implementation-target doctrine and the two route trees.
- [RBAC Role-Based Layouts](Routing-Planned-RBAC-Layouts) — the claim seam, `useRoles`, the `_admin` layout, the test matrix.
- [Offline and PWA Route Gating](Routing-Planned-Offline-PWA-Route-Gating) — the connectivity store, the `_offline` group, the mutation queue, the hand-rolled service worker.
- [Redirect Hardening](Routing-Planned-Redirect-Hardening) — the open-redirect guard rules and the post-login restore flow.
- [Route Loaders and Pending States](Routing-Planned-Route-Loaders) — the loader lifecycle and the pending-state design.
- [Route Error Component](Routing-Planned-Route-Error-Component) — the error boundary design and the message ladder.
- [Catch-All 404](Routing-Planned-Catch-All-404) — the branded not-found fallback and the shell doctrine.
- [Side-Nav Registry](Routing-Planned-Side-Nav-Registry) — the `staticData` projection and the filter axes.
- [Route Feature Flags](Routing-Planned-Route-Feature-Flags) — the per-tenant flag gate.
- [Validate Search with Zod](Routing-Planned-Validate-Search-Zod) — the Standard Schema rules and the `loaderDeps` seam.
- [Scroll Restoration](Routing-Planned-Scroll-Restoration) — the v1.170 save/restore mechanics.
- [Intent-Based Preloading](Routing-Planned-Intent-Preloading) — the hover-to-click warm-up and the gates-on-preload rule.
- [ViewTransition Page Transitions](Routing-Planned-View-Transition-Page-Transitions) — the types decision function and the reduced-motion guard.
- [Head and Doc-Title Sync](Routing-Planned-Head-Doc-Title-Sync) — the title precedence rules.
- [Route Telemetry](Routing-Planned-Route-Telemetry) — the typed lifecycle events and the privacy payload ladder.
- [Breadcrumbs](Routing-Planned-Breadcrumbs) — the `matches`-based consumer of `staticData`.

### Source files in the reference implementation

| File | Key symbols |
|---|---|
| `frontend_old/src/router.tsx` | `createAppRouter`, `viewTransitionTypes`, `prefersReducedMotion`, the `Register` augmentation |
| `frontend_old/src/routerContext.ts` | `AppRouterContext` |
| `frontend_old/src/routes/__root.tsx` | `createRootRouteWithContext`, `HeadContent`, the root `head`, `notFoundComponent`, the `auth:unauthorized` listener |
| `frontend_old/src/routes/_authenticated.tsx` | `AuthenticatedLayout` — the auth gate and the persist call site |
| `frontend_old/src/routes/_authenticated/_admin.tsx` | `REQUIRED_ROLES`, `AdminRoleLayout`, `staticData.roles` |
| `frontend_old/src/routes/_authenticated/_offline.tsx` | `OFFLINE_ONLY`, the `beforeLoad` redirect, `staticData.offlineOnly` |
| `frontend_old/src/routes/_authenticated/$.tsx` | the catch-all 404 |
| `frontend_old/src/routes/_authenticated/_admin/users/index.tsx` | `validateSearch`, `loaderDeps`, `loader`, `errorComponent`, `head` |
| `frontend_old/src/routes/-redirectStorage.ts` | `persistRedirectUrl`, `getSafeRedirectTarget` |
| `frontend_old/src/routes/-loaderRedirect.ts` | `redirectOnUnauthorized` |
| `frontend_old/src/routes/-nav.ts` | `RouteNavMeta` and the `StaticDataRouteOption` augmentation |
| `frontend_old/src/routes/-head.ts` | `baseTitle`, `pageHead` |
| `frontend_old/src/auth/roles.ts` | `ROLES`, `extractRoles`, `hasRole` — the single IdP claim seam |
| `frontend_old/src/auth/useRoles.ts` | `useRoles` |
| `frontend_old/src/offline/onlineStore.ts` | `onlineStore`, `useOnlineMode` |
| `frontend_old/src/components/layouts/useNavEntries.ts` | `buildNavEntries`, `requiredRoles`, `inheritFlag` |
| `frontend_old/src/telemetry/routeTelemetry.ts` | `attachRouteTelemetry` — the global interceptor |
| `frontend/src/routes/` | the plain reference app's tree |
| `frontend/src/main.tsx` | the inline router creation and the `Register` augmentation |
