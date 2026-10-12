---
type: Reference
title: Route Feature Flags
description: Implemented per-tenant feature-flag route gating in frontend_old — fail-closed beforeLoad on the users section layout, gate-placement doctrine, and the Outlet bugfix that rode along
last_updated: '2026-10-10'
---

# Route Feature Flags

**Status: Implemented** in `frontend_old` — tsc clean, eslint clean, 226/226
vitest tests passing (28 files; 5 new for this feature). This page was
originally a planned stub; the filename keeps its `Routing-Planned-` prefix
because the wiki updates stubs in place (code → test → document). All paths
below are under `frontend_old/src/`.

## How It Works

```text
/users deep link
  → users section layout beforeLoad                users.tsx
      context.tenant?.features?.[FEATURES.USER_MANAGEMENT] missing/false
        → throw notFound()   (fail-closed)
  → root notFoundComponent renders (auth-aware NotFoundFallback →
    branded NotFoundPage wrapped in the AppShell — see Catch-All 404)
  → disabled feature looks like a 404 — same as the reference app
```

The gate lives on the users **section layout** —
`routes/_authenticated/_admin/users.tsx`:

```typescript
export const Route = createFileRoute('/_authenticated/_admin/users')({
  beforeLoad: ({ context }) => {
    if (!context.tenant?.features?.[FEATURES.USER_MANAGEMENT]) {
      // TanStack's not-found protocol: notFound() returns a plain
      // marker object (not an Error subclass) that the router recognises.
      // eslint-disable-next-line @typescript-eslint/only-throw-error
      throw notFound();
    }
  },
  component: UsersLayout,
});
```

- **Fail-closed**: missing tenant, missing `features`, or an absent flag
  entry all throw. Only an explicit `true` passes.
- **Flag names from `FEATURES`** (`tenant/features.ts`) — never raw strings.
- **Stub step 1 was already done** by Head/Doc-Title Sync: `tenant` flows
  through `AppRouterContext` (`main.tsx` →
  `createAppRouter({ queryClient, tenant })`). The stub's "augment
  `RouteContext`" pseudo-code is obsolete — router context replaced it; no
  separate module augmentation is needed.
- **Lint note**: `throw notFound()` carries an inline
  `eslint-disable @typescript-eslint/only-throw-error` because `notFound()`
  returns a plain marker object (`NotFoundError` type in router-core
  `not-found.d.ts`), not an `Error` subclass. Do not "fix" the disable.

## Gate Placement Doctrine

**The flag gate is on the section layout, deliberately NOT on `_admin`.**
`_admin` stays purely RBAC (role check → redirect to `/unauthorized`);
feature flags must not leak into the role guard. Two guards, two concerns:

| Concern | Mechanism | Flag-off/denied outcome |
|---|---|---|
| Role | `_admin.tsx` layout guard | redirect to `/unauthorized` |
| Feature flag | `users.tsx` `beforeLoad` | `notFound()` → 404 |

**One gate covers the subtree.** Both children — the list route
(`users/index.tsx`) and `users/invite.tsx` — hang off the gated layout
(verified in `routeTree.gen.ts`: `parentRoute: typeof AuthenticatedAdminUsersRoute`
for both). A parent `beforeLoad` runs before child loaders, so a
flag-off deep link never fetches `/api/users`.

`isFeatureEnabled` (`tenant/useFeature.ts`) is the single pure flag check —
`useFeature` and the side-nav registry's filter both run through it
(`SideNavLayout`'s inline predicates were deleted when the registry
shipped). One flag, two enforcement points (nav visibility + route gate).

## 🐛 The Bugfix That Rode Along: `/users/invite` Had Never Rendered

Shipped with this feature — structural, not flag-specific, but discovered
here and fixed in the same change:

**The bug.** Invite is a *child* of the `/users` route, but `users.tsx`
mounted `UsersPage` directly as its `component` with **no `<Outlet />`**.
Child routes still matched (the URL changed to `/users/invite`) but the
invite form never displayed — `/users/invite` had **never rendered** in the
app. Proven empirically with a synthetic router test (`child rendered: false`)
before the fix.

**The fix.** `users.tsx` became a thin layout (`UsersLayout = () => <Outlet />`)
carrying only the flag gate, and the list page moved to the new
`users/index.tsx`, which now owns `loader`, `DEFAULT_PAGE_SIZE`,
`errorComponent: UsersLoadError`, `head`, and `component: UsersPage`.

**The rule (also recorded in [File-Based Routing](File-Based-Routing)):**

> A route file that has child routes **must render `<Outlet />`**. The
> moment a route needs both children and its own page content, split into
> `<name>.tsx` (layout/guards) + `<name>/index.tsx` (page wiring).

**Trailing-slash trap.** The index route's id is
`/_authenticated/_admin/users/` — **with a trailing slash** — distinct from
the layout's `/_authenticated/_admin/users`. `getRouteApi` in
`pages/UsersPage/index.tsx` was updated to the index id
(`getRouteApi('/_authenticated/_admin/users/')`). Callers and migrators must
use the exact id for the index route.

## Tests (+5 → 226/226)

| Suite | Tests | What it proves |
|---|---|---|
| `routes/_authenticated/_admin/users.unit.test.tsx` (rewritten) | 4 + 1 | Gate: flag off → `isNotFound`; tenant without flags → throws (fails closed); no tenant → throws (fails closed); flag on → `undefined`. Plus the Outlet render regression (`renders its Outlet so child routes (users/invite) can appear`). Mock strategy: real `createFileRoute`/`notFound`/`isNotFound`, only `Outlet` stubbed — same pattern as `_authenticated.unit.test.tsx` |
| `routes/_authenticated/_admin/users/index.unit.test.tsx` (moved) | 3 + 1 | Loader: first page at 0/20; cache-hit → single request; 401 → redirect. Plus errorComponent wiring assertion |
| `routes/-head.unit.test.ts` (updated import) | — | `UsersRoute` now imported from `users/index` (the head moved with the page wiring) |

## Source Files

| File | Key symbols |
|---|---|
| `routes/_authenticated/_admin/users.tsx` | `UsersLayout` (`<Outlet />`), flag `beforeLoad` gate |
| `routes/_authenticated/_admin/users/index.tsx` | list route wiring — loader, `errorComponent`, `head`, `UsersPage` (id `…/users/`) |
| `routes/_authenticated/_admin/users.unit.test.tsx` | gate cases + Outlet regression |
| `routes/_authenticated/_admin/users/index.unit.test.tsx` | loader + errorComponent wiring tests |
| `tenant/features.ts` | `FEATURES.USER_MANAGEMENT` — the flag-name constants |
| `tenant/useFeature.ts` | `useFeature` — component-level checks (nav visibility) |
| `pages/UsersPage/index.tsx` | `getRouteApi('/_authenticated/_admin/users/')` — trailing-slash index id |

Every file above carries a `// Wiki:` header line pointing back to this
page. Keep this filename stable — if the page is renamed, those code
pointers need updating too.

## Conventions Established

- **Flag gates are fail-closed `beforeLoad`s on the section layout** —
  `FEATURES` constants, `notFound()` for the disabled outcome.
- **Flags never live in the role guard** — `_admin` stays RBAC-only; the
  flag gate sits one level down.
- **A parent route with children must render `<Outlet />`** — split into
  layout + `<name>/index.tsx` when a route needs both children and content
  (see the bugfix above).
- **Index-route ids carry a trailing slash** (`…/users/`) — `getRouteApi`
  must match exactly.
- **`notFound()` is not an `Error`** — the `only-throw-error` disable on
  `throw notFound()` is deliberate.

## Related Pages

- [RBAC Role-Based Layouts](Routing-Planned-RBAC-Layouts) — the role guard
  the flag gate deliberately sits below
- [Head and Doc-Title Sync](Routing-Planned-Head-Doc-Title-Sync) — feature
  #5, which put `tenant` on router context (this feature's prerequisite)
- [Side-Nav Registry](Routing-Planned-Side-Nav-Registry) — derives nav
  filtering from the same flag source (shipped; registry filter runs
  through `isFeatureEnabled`)
- [File-Based Routing](File-Based-Routing) — layout+index split rule,
  `beforeLoad` semantics
