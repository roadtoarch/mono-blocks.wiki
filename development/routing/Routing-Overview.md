---
type: Architecture
title: Routing Overview
description: TanStack Router file-based routing in the mono-blocks codebase — one convention set, two consumers, and the single implementation target doctrine
last_updated: '2026-10-12'
---

# Routing Overview

mono-blocks has **one routing system**: [TanStack Router](https://tanstack.com/router) v1.170.x with file-based routing. Route files live in `src/routes/`, a Vite plugin generates the typed route tree, and one set of conventions governs naming, layouts, guards, and metadata. The [nr-waste-plus frontend](https://github.com/bcgov/nr-waste-plus) is kept as the **upstream reference** — it carries the mature feature set (guards, offline gating, redirect hardening) in a code-based tree, and the [Routing Migration Guide](Routing-Migration-Guide) documents how to port it into our conventions.

## One Convention Set, Two Consumers

The codebase contains two apps that consume the same conventions:

| App | Path | Router | Routing mode | Auth |
|---|---|---|---|---|
| `frontend_old` | `frontend_old/` in mono-blocks | `^1.170.32` | File-based, `autoCodeSplitting: true` | OIDC/Keycloak via `react-oidc-context`, multi-tenant |
| `frontend` | `frontend/` in mono-blocks | `^1.170.32` | File-based, `autoCodeSplitting: true` | None — backend fully open |

They are at different maturity levels, not different systems. Both run the same router plugin in their `vite.config.ts`:

```typescript
tanstackRouter({ target: 'react', autoCodeSplitting: true }),
react(), // MUST come second — route modules transform after codegen
```

`frontend_old` additionally loads the React Compiler through `@rolldown/plugin-babel`.

## Single Implementation Target Doctrine

**Every routing feature lands in `frontend_old`.** Ten features have
shipped — [RBAC layouts](Routing-Planned-RBAC-Layouts),
[redirect hardening](Routing-Planned-Redirect-Hardening),
[route loaders with pending states](Routing-Planned-Route-Loaders),
[per-route error components](Routing-Planned-Route-Error-Component),
[head/doc-title sync](Routing-Planned-Head-Doc-Title-Sync),
[route feature flags](Routing-Planned-Route-Feature-Flags),
[typed search params](Routing-Planned-Validate-Search-Zod), the
[catch-all branded 404](Routing-Planned-Catch-All-404), the
[side-nav registry](Routing-Planned-Side-Nav-Registry), and
[scroll restoration](Routing-Planned-Scroll-Restoration). The
remaining framework features — offline/PWA gating,
breadcrumbs, intent preloading,
ViewTransition, and route telemetry — are being added there too. Each upcoming
feature has a [planned stub](Routing-Planned-Index) with `frontend_old`-specific
implementation steps; shipped features are updated in place on their stub page.

The rationale: **one reference beats two.** When the time comes to convert nr-waste-plus (and any future app) to our conventions, `frontend_old` is the single codebase to consult — it will demonstrate every convention with authentication and multi-tenancy in the picture, which is the hard case. A feature proven only in an auth-free app is a feature the reference conversion cannot trust.

Consequences of the doctrine:

- `frontend` is a **secondary consumer**. It keeps working as-is and stays a valid current-state reference for plain file-based setups, but receives no feature work in this cycle. See [Routing Inventory — frontend](Routing-Inventory-Frontend).
- Conventions described on the guide pages apply to both apps; implementation steps name `frontend_old` paths (`_authenticated/` route folders, `router.tsx`, `main.tsx`, the tenant module).
- Shared modules follow the dash-prefix rule (`-redirectStorage.ts`) in whichever app hosts them.

## Current State: Route Trees

`frontend_old` (the implementation target) nests routes in folders under its auth layout — a layout file beside its same-named folder:

```text
frontend_old/src/routes/            frontend_old/src/pages/
├── __root.tsx        # listeners    ├── LandingPage/index.tsx (+ test)
├── index.tsx  # 11 lines → Landing    ├── DashboardPage/index.tsx
├── _authenticated.tsx # guard        ├── UsersPage/index.tsx
├── -redirectStorage.ts               ├── InviteUserPage/index.tsx
├── -loaderRedirect.ts                ├── UnauthorizedPage/index.tsx (+ test)
├── -nav.ts  # nav metadata types + StaticDataRouteOption augmentation
└── _authenticated/                   └── NotFoundPage/index.tsx (+ test)
    ├── dashboard.tsx   # → DashboardPage
    ├── unauthorized.tsx # → UnauthorizedPage
    ├── $.tsx   # catch-all 404 (in-shell, Feature #8)
    ├── _admin.tsx      # pathless ADMIN role layout (inline)
    └── _admin/
        ├── users.tsx   # flag-gated layout (<Outlet />)
        │   └── index.tsx # → /users, 45 lines: validateSearch + loaderDeps + loader
        └── users.invite.tsx # → InviteUserPage, 9 lines
```

Route files are thin wiring (`createFileRoute` + options + page import);
page components live in `src/pages/<PageName>/` with their colocated tests.
Layout files (`__root.tsx`, `_authenticated.tsx`, `_authenticated/_admin.tsx`)
keep their components inline — a guard wrapper is routing. Route and helper
tests stay beside the route files.

Folder-based nesting: a layout file sits beside its same-named folder
(`_authenticated.tsx` + `_authenticated/`), and only the final segment uses
dots (`_admin/users.invite.tsx`). Route ids and URLs are unaffected by file
placement.

`frontend` (secondary consumer) uses a pathless chrome layout with entity folders:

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

Both apps now use the same folder-based convention: a layout file beside its same-named folder, with dots reserved for the final segment (`$id.edit.tsx`, `users.invite.tsx`).

The upstream nr-waste-plus reference inverts the model: all routes are direct children of the root route in `nr-waste-plus/frontend/src/routes/routeTree.tsx`, built from a `RouteDescription[]` registry with HOC guards. See [Routing Reference Inventory](Routing-Reference-Inventory).

## Where To Go Next

| Page | Covers |
|---|---|
| [File-Based Routing](File-Based-Routing) | Conventions guide: file naming, codegen, typed navigation, per-route APIs |
| [Routing Inventory — frontend_old](Routing-Inventory-Frontend-Old) | The implementation target's current state, with source citations |
| [Routing Inventory — frontend](Routing-Inventory-Frontend) | The secondary consumer's current state |
| [Routing Reference Inventory](Routing-Reference-Inventory) | nr-waste-plus feature catalog and its non-compliance list |
| [Routing Migration Guide](Routing-Migration-Guide) | Code-based → file-based conversion, targeting `frontend_old` |
| [Planned Features Index](Routing-Planned-Index) | Ten features shipped (RBAC, redirect hardening, route loaders, error components, head/doc-title sync, feature flags, validateSearch, catch-all 404, side-nav registry, scroll restoration); 5 planned stubs, all landing in `frontend_old` |
