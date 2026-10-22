---
type: Architecture
title: Routing Architecture
description: File-based route tree, auth guard layout, post-login redirect flow, session storage helpers
last_updated: '2026-10-21'
---

# Routing Architecture

> **Superseded for new work.** This page is a snapshot of the auth app
> (`frontend_old`) as of 2026-09-04. The full routing documentation baseline —
> both frontend apps, conventions guide, reference inventory, migration guide,
> and planned features — lives under
> [Routing Documentation](Routing-Index).
>
> Facts below were re-verified against `frontend_old/src/` on 2026-10-21.

File-based routing powered by [TanStack Router](https://tanstack.com/router) v1.x with auto-generated route tree. All routes live under `src/routes/` — each file (or directory with index files) maps to a URL path.

## Route Tree

```mermaid
graph TD
    __root["/__root.tsx"] --> idx["/ index.tsx<br/>LandingPage"]
    __root --> auth["/_authenticated.tsx<br/>Auth guard + AppShell"]
    auth --> dash["/dashboard<br/>DashboardPage"]
    auth --> unauthorized["/unauthorized<br/>UnauthorizedPage"]
    auth --> devtools["/devtools<br/>Route devtools (DEV only)"]
    auth --> splat["/$ catch-all<br/>NotFoundPage"]
    auth --> admin["/_admin.tsx<br/>ADMIN role gate"]
    admin --> users["/users.tsx<br/>Layout + feature-flag gate"]
    users --> usersidx["/users/ index.tsx<br/>UsersPage"]
    users --> invite["/users/invite.tsx<br/>InviteUserPage"]
    auth --> offline["/_offline.tsx<br/>Offline-only gate"]
    offline --> outbox["/outbox.tsx<br/>OfflineOutboxPage"]
```

| Route | File | Component | Guard |
|---|---|---|---|
| `/` | `routes/index.tsx` | LandingPage (`pages/LandingPage/index.tsx`) | Unauthenticated → branded sign-in panel; authenticated → post-login restore to the persisted URL, or `/dashboard` |
| `/_authenticated` | `routes/_authenticated.tsx` | Layout only (`<AppShell><Outlet />`) | Authenticates; persists `pathname` + `searchStr` before the Keycloak redirect, then calls `auth.signinRedirect()` — there is no `/login` route |
| `/dashboard` | `routes/_authenticated/dashboard.tsx` | DashboardPage | Requires authentication (via `_authenticated`) |
| `/users` | `routes/_authenticated/_admin/users/index.tsx` | UsersPage (DataTable, activate/deactivate modal, role assignment) | Requires authentication, the `ADMIN` role (via `_admin`), and the `userManagement` feature flag (via `users.tsx`) |
| `/users/invite` | `routes/_authenticated/_admin/users.invite.tsx` | InviteUserPage (form with validation) | Requires authentication, the `ADMIN` role (via `_admin`), and the `userManagement` feature flag (via `users.tsx`) |
| `/unauthorized` | `routes/_authenticated/unauthorized.tsx` | UnauthorizedPage | Requires authentication only — deliberately outside `_admin` so a denied user can still reach it |
| `/devtools` | `routes/_authenticated/devtools.tsx` | TanStackNrRouteDevtoolsPanel | Requires authentication; DEV-only — a production visit throws `notFound()` |
| `/outbox` | `routes/_authenticated/_offline/outbox.tsx` | OfflineOutboxPage | Requires authentication; offline-only — `_offline` redirects to `/dashboard` while the browser is online |
| `/$` (catch-all) | `routes/_authenticated/$.tsx` | NotFoundPage (branded, inside the AppShell) | Requires authentication — the guard runs first, so an unauthenticated hit redirects to sign-in instead of showing a 404 |

## Key Files

### `__root.tsx` — Root Route

Creates the root TanStack Router route with three pieces of behavior:

**Page titles are declarative, not imperative.** The root route declares `head: ({ match }) => ({ meta: [{ title: baseTitle(match.context) }] })`, and each page route declares its own `head` through `pageHead('<Page>', match.context)` from `routes/-head.ts`, which builds `"<page> · <tenant>"`. TanStack resolves head entries leaf → root and keeps the first title, so the deepest match wins and the root's tenant-aware base title covers routes that declare none. `main.tsx` no longer touches `document.title` at all — it states that "the root route's `head` owns it". Per-route titles are tracked in [Head and Doc-Title Sync](Routing-Planned-Head-Doc-Title-Sync).

**notFoundComponent: NotFoundFallback** — Auth-aware 404 handler:

- Unauthenticated user sees Keycloak sign-in flow (`signinRedirect()`).
- Authenticated user sees the branded `NotFoundPage` wrapped in the AppShell (Feature #8 — the fallback supplies the shell itself because an explicit `throw notFound()` unmounts the matched subtree; see [Catch-All Branded 404](Routing-Planned-Catch-All-404)). Unknown URLs hit the `_authenticated/$.tsx` catch-all inside the shell instead of reaching this fallback.

**Global auth event listener** — listens for `auth:unauthorized` events dispatched when API calls return 401:

```mermaid
sequenceDiagram
    participant API as Backend API
    participant Hook as useAuth hook
    participant Root as __root.tsx
    participant KC as Keycloak
    
    API->>Hook: HTTP 401 response
    Hook->>Root: dispatch('auth:unauthorized')
    Root->>KC: signinRedirect()
```

### `router.tsx` — Router Factory

`frontend_old/src/router.tsx` exports a **factory**, not a singleton. The factory takes an `AppRouterContext` argument (the query client and the resolved tenant) and sets the global defaults — `defaultPendingComponent`/`defaultPendingMs`/`defaultPendingMinMs`, `defaultErrorComponent`, `scrollRestoration: true`, `defaultPreload: 'intent'` with a 30s reuse window, and the view-transition `types` function. `options.history` allows tests to drive real URL strings headlessly:

```typescript
export const createAppRouter = (
  context: AppRouterContext,
  options?: { history?: RouterHistory },
) => {
  return createRouter({
    routeTree,
    history: options?.history,
    context,
    /* Scroll restoration: remember per-URL window scroll so browser
       Back/Forward returns to the previous offset instead of the top. */
    scrollRestoration: true,
    /* Global pending state for route loaders: the overlay only appears
       after `defaultPendingMs` (slow navigation) and is held for at
       least `defaultPendingMinMs` to avoid flicker on fast responses. */
    defaultPendingComponent: () => <Loading withOverlay description="Loading…" />,
    defaultPendingMs: 250,
    defaultPendingMinMs: 300,
    /* Intent-based preloading: hovering/focusing any Link warms its
       route's loader (and code-split component chunk). */
    defaultPreload: 'intent',
    /* Reuse a preloaded response for 30s of hover→click travel time. */
    defaultPreloadStaleTime: 30_000,
    /* View transitions: navigations cross-fade via
       document.startViewTransition where the browser supports it. */
    defaultViewTransition: { types: viewTransitionTypes },
    /* Global error boundary: any error escaping a route's own handling
       (loader failures, render crashes) lands here with a retry. */
    defaultErrorComponent: GlobalErrorPage,
  });
};

declare module '@tanstack/react-router' {
  interface Register {
    router: ReturnType<typeof createAppRouter>;
  }
}
```

The real file carries longer explanatory comments on each option, and the `viewTransitionTypes` helper is defined above the factory (it returns `false` for reduced motion and for search/hash-only changes, `[]` for a path change).

The `Register` interface enables fully type-safe navigation across the app — `useNavigate()` and `<Link to="...">` components are checked at compile time against all known paths.

### `index.tsx` — Landing Page with Post-Login Redirect

`routes/index.tsx` is a thin route wrapper (`head` + `component: LandingPage`); the page component itself lives in `pages/LandingPage/index.tsx`. It handles two scenarios in a single component:

1. **Unauthenticated visitor**: Shows the branded sign-in panel with a "Sign in" button that calls `auth.signinRedirect()`.
2. **Authenticated visitor arriving via OIDC callback**: Reads `redirectAfterLogin` from sessionStorage, sanitises it, clears it, and navigates either to the stored URL or to `/dashboard`. Uses `useRef(false)` to ensure this logic runs only once per mount.

```typescript
// Post-login redirect flow in pages/LandingPage/index.tsx
const hasHandledRedirect = useRef(false);
useEffect(() => {
  if (!auth.isAuthenticated || hasHandledRedirect.current) return;
  hasHandledRedirect.current = true;

  const target = getSafeRedirectTarget(readPersistedRedirect());
  clearPersistedRedirect();

  if (target) {
    void navigate({ to: target as never, replace: true, viewTransition: false });
    return;
  }
  void navigate({ to: '/dashboard', replace: true, viewTransition: false });
}, [auth.isAuthenticated, navigate]);
```

`getSafeRedirectTarget()` is the open-redirect guard: it rejects anything that is not a same-origin path (no `//` prefix, no foreign origin) and returns `null` for `/` and `/dashboard`, which prevents a restore loop.

### `_authenticated.tsx` — Auth Guard Layout Route

This is a pathless layout route (`_` prefix denotes a layout route in TanStack Router convention). It wraps all child routes in the `AppShell` visual container while enforcing authentication:

**Behavior**:

- While auth context is loading → shows `<Loading withOverlay description="Loading authentication…" />`
- Auth resolved but user not logged in → persists the current `pathname` **and** query string with `persistRedirectUrl()`, then calls `auth.signinRedirect()` to hand the user off to Keycloak. There is no `/login` route in this app — the guard leaves the SPA entirely rather than navigating internally.
- Authenticated → renders `<AppShell><Outlet /></AppShell>` allowing children to render inside the shell

**Path and query persistence** uses `useRouterState({ select: s => s.location })` to read `pathname` and `searchStr`. The stored value is skipped when the path is already `/login` so the login endpoint is never overwritten with itself — a vestigial guard, since the route tree declares no `/login` route.

### `-redirectStorage.ts` — Session Storage Helpers

Portable utility copied from nr-waste-plus. The file name is **dash-prefixed** so TanStack Router's file-based codegen skips it — it lives in `src/routes/` but generates no route. Four pure functions wrapping `sessionStorage`:

```typescript
persistRedirectUrl(url: string)   // Write the pre-login URL (path + query)
readPersistedRedirect(): string | null  // Read the stored value
clearPersistedRedirect()          // Delete the stored value
getSafeRedirectTarget(value: string | null): string | null  // Validate + sanitise before navigating
```

All operations catch storage errors silently (private-browsing mode may throw) rather than failing the application.

## Authentication Flow Diagram

Complete end-to-end flow from navigating a protected route to post-login restoration:

```mermaid
sequenceDiagram
    participant User
    participant Route as _authenticated route
    participant SS as sessionStorage
    participant KC as Keycloak
    participant Landing as index.tsx
    
    User->>Route: Navigate to /users
    Route->>Route: Check auth (not logged in)
    Route->>SS: persistRedirectUrl('/users')
    Route->>KC: auth.signinRedirect()
    KC->>User: Open Keycloak login page
    User->>KC: Enters credentials
    KC->>User: Returns to app
    User->>Landing: Callback to / (index)
    Landing->>Landing: auth.isAuthenticated = true
    Landing->>SS: readPersistedRedirect()
    SS-->>Landing: '/users'
    Landing->>Landing: getSafeRedirectTarget() sanitises the target
    Landing->>Landing: clearPersistedRedirect()
    Landing->>User: navigate('/users')
    User->>Route: Navigate to /users (now authenticated)
    Route->>Route: Auth passes → show AppShell + UsersPage
```

## Error Handling

| Scenario | Behavior |
|---|---|
| Route not found (404) | Unknown URL → `_authenticated/$.tsx` catch-all → branded `NotFoundPage` inside the AppShell. Explicit `throw notFound()` → `NotFoundFallback` in `__root.tsx` — unauthenticated → Keycloak, authenticated → same branded page, shell supplied by the fallback |
| Unhandled JS error | Router-level boundary: `router.tsx` sets `defaultErrorComponent: GlobalErrorPage`, so a loader failure or render crash renders "Something went wrong" with a "Try again" button that calls the router's `reset`. A route may override it with its own `errorComponent` where recovery differs |
| Loading spinner | Router-level pending component: `router.tsx` sets `defaultPendingComponent: () => <Loading withOverlay description="Loading…" />`, gated by `defaultPendingMs: 250` and held for `defaultPendingMinMs: 300` so the overlay appears on slow navigations without flickering on fast ones |
| 401 from backend API | Dispatched `auth:unauthorized` event → caught by root route's `useEffect` → `signinRedirect()` re-authenticates |

## Design Decisions

| Decision | Rationale |
|---|---|
| File-based routing with auto-generated tree | Type-safe navigation at zero cost — `routeTree.gen.ts` builds types from filenames; no manual path unions needed |
| Pathless layout route (`_authenticated.tsx`) for auth guards | Auth check executes once per subtree instead of repeating per-route HOC pattern (which was the approach in nr-waste-plus). Eliminates guard boilerplate and nesting overhead |
| Path and query persistence via sessionStorage (not localStorage) | Session-scoped — automatically cleared on tab close. Prevents stale redirect URLs after password resets or forced logouts |
| One-time execution guard (`useRef(false)`) in index.tsx | Prevents duplicate redirects if `auth.isAuthenticated` toggles during OIDC callback processing |
| Separate `-redirectStorage.ts` utility | Standalone — zero dependencies on routing code. The dash prefix keeps the file-based codegen from turning it into a route, and it can be imported from any module (guards, hooks, components) without circular imports |
| `notFoundComponent` on root vs inline 404 pages | Single source of truth for missing-route UX. Catches any unmatched path regardless of route structure changes |
| Global `auth:unauthorized` event for session expiration | Decouples token refresh from individual API calls — one listener handles all 401 responses across the app |

## See Also

- [Router Pattern Guide](Router-Pattern-Guide) — how to stand up a file-based TanStack Router app and bolt cross-cutting route concerns (offline gating, RBAC, redirect hardening, feature flags, telemetry) onto the router's real extension seams
- [Typed Query-String URLs](Typed-Query-String-URLs) — the query string as a typed contract: zod schema, `validateSearch`, `loaderDeps`, typed `Link`/`navigate` writers
- [Routing Documentation](Routing-Index) — the full routing baseline for both frontend apps, superseding this snapshot
