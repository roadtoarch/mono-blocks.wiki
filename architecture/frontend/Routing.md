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

File-based routing powered by [TanStack Router](https://tanstack.com/router) v1.x with auto-generated route tree. All routes live under `src/routes/` — each file (or directory with index files) maps to a URL path.

## Route Tree

```mermaid
graph TD
    __root["/__root.tsx"] --> idx["/ index.tsx<br/>Landing + auth redirect"]
    __root --> auth["/_authenticated.tsx<br/>Auth guard + AppShell"]
    auth --> dash["/dashboard<br/>DashboardPage"]
    auth --> users["/users<br/>UsersPage + DataTable"]
    auth --> invite["/users/invite<br/>InviteUserPage form"]
```

| Route | File | Component | Guard |
|---|---|---|---|
| `/` | `routes/index.tsx` | IndexPage (Landing) | Redirects authenticated → `/dashboard`; shows landing when unauthenticated |
| `/_authenticated` | `routes/_authenticated.tsx` | Layout only (`<AppShell><Outlet />`) | Authenticates; persists pathname before Keycloak redirect; redirects unauthenticated to `/login` |
| `/dashboard` | `routes/_authenticated.dashboard.tsx` | DashboardPage | Requires authentication (via `_authenticated`) |
| `/users` | `routes/_authenticated.users.tsx` | UsersPage (DataTable, activate/deactivate modal, role assignment) | Requires authentication (via `_authenticated`) |
| `/users/invite` | `routes/_authenticated.users.invite.tsx` | InviteUserPage (form with validation) | Requires authentication (via `_authenticated`) |

## Key Files

### `__root.tsx` — Root Route

Creates the root TanStack Router route with two pieces of behavior:

**No page-title sync.** Despite earlier claims on this page, `__root.tsx` contains no `matches` scan or title update — the only title logic in the app is `document.title = tenant.displayName` in `main.tsx` (set once at boot). Per-route titles are tracked in [Head and Doc-Title Sync](Routing-Planned-Head-Doc-Title-Sync).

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

`frontend_old/src/router.tsx` exports a **factory**, not a singleton. This snapshot's snippet is outdated — the factory now takes a context argument and sets the global defaults (`defaultPendingComponent`/`defaultPendingMs`/`defaultPendingMinMs`, `defaultErrorComponent`, `scrollRestoration: true`, `defaultPreload: 'intent'` with a 30s reuse window; verified 2026-10-12 — see [Routing Documentation](Routing-Index) for the current baseline):

```typescript
import { createRouter } from '@tanstack/react-router';
import { routeTree } from './routeTree.gen';

export const createAppRouter = () => {
  return createRouter({ routeTree });
};

declare module '@tanstack/react-router' {
  interface Register {
    router: ReturnType<typeof createAppRouter>;
  }
}
```

The `Register` interface enables fully type-safe navigation across the app — `useNavigate()` and `<Link to="...">` components are checked at compile time against all known paths.

### `index.tsx` — Landing Page with Post-Login Redirect

Handles two scenarios in a single component:

1. **Unauthenticated visitor**: Shows the branded `LandingPage` with a "Sign in" button that calls `auth.signinRedirect()`.
2. **Authenticated visitor arriving via OIDC callback**: Reads `redirectAfterLogin` from sessionStorage, clears it, and navigates either to the stored URL or to `/dashboard`. Uses `useRef(false)` to ensure this logic runs only once per mount.

```typescript
// Post-login redirect flow in index.tsx
const hasHandledRedirect = useRef(false);
useEffect(() => {
  if (!auth.isAuthenticated || hasHandledRedirect.current) return;
  hasHandledRedirect.current = true;

  const storedUrl = readPersistedRedirect();
  clearPersistedRedirect();

  if (storedUrl && storedUrl !== '/') {
    void navigate({ to: storedUrl as '/', replace: true });
    return;
  }
  void navigate({ to: '/dashboard' });
}, [auth.isAuthenticated, navigate]);
```

### `_authenticated.tsx` — Auth Guard Layout Route

This is a pathless layout route (`_` prefix denotes a layout route in TanStack Router convention). It wraps all child routes in the `AppShell` visual container while enforcing authentication:

**Behavior**:

- While auth context is loading → shows `<Loading withOverlay>`
- Auth resolved but user not logged in → persists current `pathname` via `persistRedirectUrl(pathname)`, then calls `auth.signinRedirect()` to redirect to Keycloak
- Authenticated → renders `<AppShell><Outlet /></AppShell>` allowing children to render inside the shell

**Pathname persistence** uses `useRouterState({ select: s => s.location })` to read the current path. Skips persistence when already on `/login` to prevent overwriting the real intent URL with the login endpoint itself.

### `-redirectStorage.ts` — Session Storage Helpers

Portable utility copied from nr-waste-plus. The file name is **dash-prefixed** so TanStack Router's file-based codegen skips it — it lives in `src/routes/` but generates no route. Three pure functions wrapping `sessionStorage`:

```typescript
persistRedirectUrl(url: string)   // Write the pre-login URL
readPersistedRedirect(): string | null  // Read and consume it
clearPersistedRedirect()          // Delete the stored value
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
    Landing->>Landing: clearPersistedRedirect()
    Landing->>User: navigate('/users')
    User->>Route: Navigate to /users (now authenticated)
    Route->>Route: Auth passes → show AppShell + UsersPage
```

## Error Handling

| Scenario | Behavior |
|---|---|
| Route not found (404) | Unknown URL → `_authenticated/$.tsx` catch-all → branded `NotFoundPage` inside the AppShell. Explicit `throw notFound()` → `NotFoundFallback` in `__root.tsx` — unauthenticated → Keycloak, authenticated → same branded page, shell supplied by the fallback |
| Unhandled JS error | No global handler — `router.tsx` sets no `defaultErrorComponent` (gap tracked in [Routing Migration Guide](Routing-Migration-Guide)) |
| Loading spinner | No router-level pending component; pages render their own `Loading withOverlay` |
| 401 from backend API | Dispatched `auth:unauthorized` event → caught by root route's `useEffect` → `signinRedirect()` re-authenticates |

## Design Decisions

| Decision | Rationale |
|---|---|
| File-based routing with auto-generated tree | Type-safe navigation at zero cost — `routeTree.gen.ts` builds types from filenames; no manual path unions needed |
| Pathless layout route (`_authenticated.tsx`) for auth guards | Auth check executes once per subtree instead of repeating per-route HOC pattern (which was the approach in nr-waste-plus). Eliminates guard boilerplate and nesting overhead |
| Pathname persistence via sessionStorage (not localStorage) | Session-scoped — automatically cleared on tab close. Prevents stale redirect URLs after password resets or forced logouts |
| One-time execution guard (`useRef(false)`) in index.tsx | Prevents duplicate redirects if `auth.isAuthenticated` toggles during OIDC callback processing |
| Separate `redirectStorage.ts` utility | Standalone — zero dependencies on routing code. Can be imported from any module (guards, hooks, components) without circular imports |
| `notFoundComponent` on root vs inline 404 pages | Single source of truth for missing-route UX. Catches any unmatched path regardless of route structure changes |
| Global `auth:unauthorized` event for session expiration | Decouples token refresh from individual API calls — one listener handles all 401 responses across the app |

## See Also

- [Router Pattern Guide](Router-Pattern-Guide) — how to stand up a file-based TanStack Router app and bolt cross-cutting route concerns (offline gating, RBAC, redirect hardening, feature flags, telemetry) onto the router's real extension seams
- [Typed Query-String URLs](Typed-Query-String-URLs) — the query string as a typed contract: zod schema, `validateSearch`, `loaderDeps`, typed `Link`/`navigate` writers
- [Routing Documentation](Routing-Index) — the full routing baseline for both frontend apps, superseding this snapshot
