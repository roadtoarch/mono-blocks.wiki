---
type: Reference
title: Route Loaders and Pending States
description: Implemented TanStack route loaders in frontend_old — QueryClient on router context, query-options factories, fail-fast 401 handling, and the global pending overlay
last_updated: '2026-10-11'
---

# Route Loaders and Pending States

**Status: Implemented** in `frontend_old` — `tsc -b` clean, `eslint src/`
clean, 195/195 vitest tests passing (18 new for this feature; the suite was
177 before). This page was originally a planned stub; the filename keeps its
`Routing-Planned-` prefix because the wiki updates stubs in place
(code → test → document). All paths below are under `frontend_old/src/`.

The target design was followed with two deviations, both forced by installed
library versions (see the Deviations section below). Route-tree regeneration was
confirmed byte-identical, and `-loaderRedirect.ts` is correctly not
code-generated (dash prefix).

## How It Works

```text
main.tsx            new QueryClient() → createAppRouter({ queryClient })
router.tsx          createRouter({ routeTree, context, defaultPending* })
__root.tsx          createRootRouteWithContext<AppRouterContext>()
route file          loader: queryClient.query({ ...options, staleTime: 'static' })
                        .catch(redirectOnUnauthorized)
page                getRouteApi(...).useLoaderData()   (no client-side fetch)
pending UI          global overlay after 250 ms, held ≥ 300 ms
```

## Router Context

`src/routerContext.ts` (new) declares the shape:

```typescript
export interface AppRouterContext {
  readonly queryClient: QueryClient;
}
```

It lives in its own module so route files can import it **type-only** without
a runtime cycle through `router.tsx`. `src/main.tsx` calls
`createAppRouter({ queryClient })`; the factory passes `context` to
`createRouter`.

### Why `createRootRouteWithContext` is mandatory

`src/routes/__root.tsx` declares the root route with
`createRootRouteWithContext<AppRouterContext>()` (was `createRootRoute({})`).
This is **not stylistic**: router-core v1.170 infers loader context from the
route tree — `InferRouterContext<TRouteTree>` is literally
`TRouteTree['types']['routerContext']`, and `createRouter`'s `context` option
is typed as that inference. Augmenting a `RouterContext` interface does not
work in this version: **no such interface exists in the installed types**
(verified by grep across `@tanstack/react-router` and `@tanstack/router-core`
dist). This is Deviation #1 from the stub, which did not know this.

## The Loaders

Query-options factories in `src/api/` are shared by loaders and components:

```typescript
// src/api/me.ts
export const meQueryOptions = () => ({
  queryKey: ['me'] as const,
  queryFn: ({ signal }: { signal: AbortSignal }) => meResource.me(signal),
});
```

- Query keys are now **token-free** (`['me']`, `['users', page, size]` —
  previously the access token was part of the key): the API client pipeline
  attaches the current token to every request (`setDefaultTokenProvider`), so
  the key never needed it.
- The old `useMeQuery`/`useUsersQuery` hooks were removed (their sole
  consumers converted). Mutation hooks in `src/api/users.ts` are unchanged —
  their `invalidateQueries({ queryKey: ['users'] })` prefix still matches the
  new key.

Both routed pages load through the route file:

```typescript
// src/routes/_authenticated/dashboard.tsx
export const Route = createFileRoute('/_authenticated/dashboard')({
  loader: ({ context: { queryClient } }) =>
    queryClient.query({ ...meQueryOptions(), staleTime: 'static' }).catch(redirectOnUnauthorized),
  component: DashboardPage,
});
```

The users route is identical in shape with
`usersQueryOptions(0, DEFAULT_PAGE_SIZE)` (`DEFAULT_PAGE_SIZE = 20`, kept in
the route file because the loader owns pagination). Pages then read loader
data with `getRouteApi('<route-id>').useLoaderData()` — data is guaranteed
present at render. (`Route.useLoaderData()` is not an option: the route file
imports the page, so the reverse import would be circular; `getRouteApi` is
the documented pattern for split files — see
[Route Files vs Pages](File-Based-Routing).) The users page dropped its `Loading` overlay and inline load-error
branches (the global pending overlay and route error handling supersede them);
the remaining `InlineNotification`s are mutation feedback (status/roles
success and failure) and are untouched.

`DashboardPage` and `UsersPage` are exported from their page modules
(`pages/<Name>/index.tsx`) so their tests can render them; the route files
themselves export only `Route` (see
[Route Files vs Pages](File-Based-Routing)).

### Deviation #2: `query()` instead of `ensureQueryData`

The stub specified `ensureQueryData`. The installed react-query (v5.102.6)
marks it deprecated with the exact replacement the code now uses:

> `@deprecated Use queryClient.query({ ...options, staleTime: 'static' }) instead.`

`query()` has identical cached-or-fetch semantics (fresh cache → return
cached data, stale → fetch) and additionally defaults `retry: false` when
`retry` is unset (`queryClient.js`: `if (defaultedOptions.retry === void 0)
defaultedOptions.retry = false`) — loaders therefore fail fast instead of
sitting through three backed-off retries during navigation.

## Unauthenticated Direct Hits — `routes/-loaderRedirect.ts`

`_authenticated`'s guard is effect-based, so a cold direct hit runs route
loaders before the guard renders. The dash-prefixed helper closes the gap:

```typescript
export const redirectOnUnauthorized = (error: unknown): never => {
  if (error instanceof HttpError && error.status === 401) {
    throw redirect({ to: '/' });
  }
  if (error instanceof Error) throw error;
  throw new Error('Route loader failed with a non-Error value');
};
```

- HTTP 401 → `redirect({ to: '/' })` (landing → guard → Keycloak).
- This **complements, not replaces,** the pre-existing `auth:unauthorized`
  window-event listener in `__root.tsx`, which still calls `signinRedirect()`
  on API 401s observed elsewhere.
- Any other error is rethrown unchanged for route-level error handling —
  the nearest `errorComponent`, by default the global `GlobalErrorPage`
  ([Route Error Component](Routing-Planned-Route-Error-Component)). Non-`Error`
  rejection values are wrapped in an `Error`.

## Pending States

`src/router.tsx` sets the global pending behaviour on `createRouter`:

| Option | Value | Effect |
|---|---|---|
| `defaultPendingComponent` | Carbon `<Loading withOverlay description="Loading…" />` | Global overlay while any loader is pending |
| `defaultPendingMs` | `250` | Overlay only appears after a slow (≥250 ms) navigation |
| `defaultPendingMinMs` | `300` | Held ≥300 ms so fast responses don't flicker |

## Lifecycle

```text
validateSearch → loaderDeps → beforeLoad (parents first) → loader (parallel, reads `deps`)
  → pending UI once pendingMs elapses → page reads getRouteApi().useLoaderData()
Errors → nearest errorComponent (default: GlobalErrorPage)
```

`beforeLoad` runs before `loader` (parents before children), and throwing in
`beforeLoad` prevents children from loading — the gate the
[Feature Flags](Routing-Planned-Route-Feature-Flags) stub will use. No route
calls `beforeLoad` yet (verified by grep); `loader` is live on dashboard and
users.

## Deviations from the Stub

1. **`createRootRouteWithContext` on the root route** — mandatory; context is
   inferred from the route tree in router-core v1.170 and no `RouterContext`
   interface exists to augment.
2. **`queryClient.query({ ...options, staleTime: 'static' })` instead of
   `ensureQueryData`** — the latter is deprecated in react-query v5.102 and
   `query()` adds fail-fast (`retry: false`) semantics loaders want.

## Tests

18 new tests across six suites (suite total 195/195):

| File | Count | Covers |
|---|---|---|
| `api/me.unit.test.ts` | 2 | Token-free query key; delegation to `MeResource` with caller signal |
| `api/users.unit.test.ts` | 2 | Cache key by page/size; delegation to `UserResource` |
| `routes/-loaderRedirect.unit.test.ts` | 4 | 401 → redirect to landing; HTTP 500 rethrow; network-error rethrow; non-Error wrapping |
| `routes/_authenticated/dashboard.unit.test.tsx` | 4 | Loader resolves `/api/me` into cache; cache-hit → single request; 401 → redirect; non-auth failure rethrow |
| `routes/_authenticated/_admin/users/index.unit.test.tsx` | 3 | First page at 0/20; cache-hit → single request; 401 → redirect (moved from `users.unit.test.tsx` in the layout/index split) |
| `router.unit.test.tsx` | 3 | Context identity exposed to loaders; 250/300 ms timing values; pending overlay renders |

## Source Files

| File | Key symbols |
|---|---|
| `routerContext.ts` | `AppRouterContext` — the single router context type |
| `router.tsx` | `createAppRouter`, default pending component and 250/300 ms timings |
| `routes/__root.tsx` | `createRootRouteWithContext<AppRouterContext>()` |
| `routes/-loaderRedirect.ts` | `redirectOnUnauthorized` — loader 401 → landing |
| `api/me.ts` | `meQueryOptions` (token-free `['me']` key) |
| `api/users.ts` | `usersQueryOptions(page, size)` (token-free `['users', page, size]`) |
| `routes/_authenticated/dashboard.tsx` + `pages/DashboardPage/index.tsx` | loader wiring / `getRouteApi` consumer |
| `routes/_authenticated/_admin/users/index.tsx` + `pages/UsersPage/index.tsx` | loader wiring / `getRouteApi` consumer (trailing-slash index id) |

Every file above carries a `// Wiki:` header line pointing back to this
page. Keep this filename stable — if the page is renamed, those code
pointers need updating too.

## Conventions Established

- One query-options factory per resource in `src/api/`, shared by loader and
  components; keys never carry tokens.
- Loaders fail fast: `query()` + `staleTime: 'static'`, no retries during
  navigation.
- Every loader chains `.catch(redirectOnUnauthorized)`; 401 is navigation
  control flow, everything else is route-level error handling.
- Pages read loader data via `getRouteApi(...)`; page-level fetching and
  hand-rolled loading overlays are gone from routed pages.
- Router context is declared once in `routerContext.ts` and grows by field as
  later features need it.

## Related Pages

- [Routing Inventory — frontend_old](Routing-Inventory-Frontend-Old) — where this sits in the app
- [File-Based Routing](File-Based-Routing) — lifecycle order and the export rule
- [Route Error Component](Routing-Planned-Route-Error-Component) — where these loader errors land (`GlobalErrorPage` + per-route overrides)
- [Intent-Based Preloading](Routing-Planned-Intent-Preloading) — preloads these loaders
