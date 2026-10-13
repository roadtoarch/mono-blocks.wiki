---
type: Reference
title: Side-Nav Registry
description: Implemented route-driven side navigation in frontend_old — staticData nav metadata projected from router.routesById with inherited-role, fail-closed feature-flag, and (since Feature #15) connectivity filtering
last_updated: '2026-10-12'
---

# Side-Nav Registry

**Status: Implemented** in `frontend_old` — tsc clean, eslint clean,
the 243/243 vitest suite grew to **254/254** passing (33 files; 11 new for this
feature: 8 pure projection-matrix tests + 3 full-router shell tests). This
page was originally a planned stub; the filename keeps its
`Routing-Planned-` prefix because the wiki updates stubs in place (code →
test → document). All paths below are under `frontend_old/src/`.

## How It Works

Routes declare their menu entry in `staticData`; the shell projects the
whole registered tree and filters it:

```typescript
// routes/-nav.ts — types + module augmentation
export interface RouteNavMeta {
  /** Menu label. */
  readonly label: string;
  /** Carbon icon (same components the shell passes to `renderIcon`). */
  readonly icon: typeof Home;
  /** Lower numbers sort first — 10, 20, … leaving gaps for insertion. */
  readonly order: number;
}

declare module '@tanstack/router-core' {
  interface StaticDataRouteOption {
    /** Menu entry — presence makes the route a side-nav item. */
    nav?: RouteNavMeta;
    /** Required roles (any-of), inherited by descendants. */
    roles?: readonly [AppRole, ...AppRole[]];
    /** Tenant feature flag — filtered by the same source as route gates. */
    featureFlag?: FeatureFlagName;
  }
}
```

The declarations shipped on the three page-bearing routes:

```typescript
// routes/_authenticated/dashboard.tsx
staticData: { nav: { label: 'Dashboard', icon: Home, order: 10 } },

// routes/_authenticated/_admin/users.tsx — flag axis shares the gate's constant
staticData: {
  nav: { label: 'Users', icon: UserMultiple, order: 20 },
  featureFlag: FEATURES.USER_MANAGEMENT,
},

// routes/_authenticated/_admin.tsx — roles declared once, on the enforcing layout
const REQUIRED_ROLES: readonly [AppRole, ...AppRole[]] = ['ADMIN'];
staticData: { roles: REQUIRED_ROLES },
```

- **`nav` presence is the visibility axis.** A route without
  `staticData.nav` is never a menu entry — guards, layouts, the splat, and
  the landing page stay out of the menu by declaring nothing.
- **Projection** lives in `components/layouts/useNavEntries.ts`. The pure
  `buildNavEntries(routes, roles, tenant, isOnline)` filters (flag, then
  roles, then connectivity) and sorts by `order`; the `useNavEntries` hook
  feeds it `Object.values(router.routesById)` plus `useRoles()`,
  `useTenant()`, and `useOnlineMode()`. The fourth parameter and its filter
  arrived later, with Feature #15 (deviation 3). `SideNavLayout` renders
  the result — its hardcoded link list and inline
  `useFeature`/`hasRole` predicates are gone. Adding a route never means
  editing the layout.

## ⚠ Doctrine: the Menu Reads `router.routesById`, NOT `routerState.matches`

The stub told the shell to project `useRouterState(s => s.matches)`. That
is wrong for menus, and the implementation deviates deliberately:

- `matches` holds only the **current branch** — the ancestors of the page
  you are on. Projected as a menu, `/dashboard` would list Dashboard and
  nothing else. A navigation menu exists to list destinations you are
  *not* on.
- `routesById` is the **full registered tree**, keyed by route id, and
  `staticData` is readable before any route loads (no `loaderData`, no
  component mount) — the metadata seam TanStack designed for menus and
  breadcrumbs.
- Breadcrumbs invert the trade: they *want* the current branch, so
  [Breadcrumbs](Routing-Planned-Breadcrumbs) legitimately reads `matches`.
  The two consumers take different slices of the same router state on
  purpose.

## ⚠ Deviations from the Stub's Target Design

1. **Roles: one declaration on the enforcing route, inherited by
   descendants** — stronger than the stub's per-entry `roles` example.
   `_admin.tsx` exports `REQUIRED_ROLES` and feeds it to *both*
   `AdminRoleLayout`'s `hasRole` gate and `staticData.roles`;
   `buildNavEntries` resolves a route's requirement by walking
   `parentRoute` upward to the nearest self-or-ancestor declaration
   (`requiredRoles(...)`). One constant, two consumers: the menu can never
   disagree with the route gate, and deleting the declaration fails closed
   at the gate. A per-entry `roles` array still works for a leaf route
   that needs its own requirement.
2. **Feature flags: `isFeatureEnabled` is the single pure
   implementation.** Extracted in `tenant/useFeature.ts` as
   `tenant?.features?.[name] ?? false` — fail-closed on a missing tenant
   or a missing flag entry. `useFeature(name)` and the registry's
   `featureFlag` filter both run through it, so the nav filter and the
   users section's `beforeLoad` gate cannot drift apart. Routes reference
   the typed `FeatureFlagName` union (`FEATURES.USER_MANAGEMENT`), never
   a raw string.
3. **Connectivity / `offlineReady` axis: deferred at this flip, shipped
   with Feature #15.** The stub's four-axis target first shipped three —
   visibility, roles, flags — because nothing else consumed the marker.
   The fourth axis landed with
   [Offline and PWA Route Gating](Routing-Planned-Offline-PWA-Route-Gating):
   `buildNavEntries` takes `isOnline` and applies the reference's
   `getMenuEntries` rule verbatim (online hides `offlineOnly`; offline
   keeps only `offlineReady || offlineOnly`), and `inheritFlag` walks the
   parent chain exactly like `requiredRoles`. The augmentation snippet
   above records this page's flip state — `breadcrumb` joined with
   Breadcrumbs (#11) and the two connectivity fields with #15.
4. **`TopNavLayout` is a documented exemption.** It renders a header only;
   no nav menu exists there to filter. If a `top-nav` tenant ever gets
   one, it must consume `useNavEntries` — not a fresh hardcoded list.

## Implementation Notes

- **The module augmentation targets `@tanstack/router-core`.**
  `@tanstack/react-router` only re-exports the `StaticDataRouteOption`
  type; the interface that must be augmented lives in router-core, and
  the augmentation applies app-wide once `routes/-nav.ts` is imported.
- **`AnyRoute`'s defaulted generics collapse `fullPath`/`parentRoute` to
  `any`**, which trips `no-unsafe-assignment` on direct projection. The
  hook's slice is typed as a narrow structural `NavSourceRoute` interface
  (`fullPath`, `options.staticData`, optional `parentRoute`) — registered
  routes satisfy it, and the pure `buildNavEntries` tests can pass
  synthetic route objects through the same signature.
- **Carbon `<SideNav>` queries `matchMedia`** (via `useMatchMedia`);
  jsdom has none, so `SideNavLayout.unit.test.tsx` installs a stub in
  `beforeAll`. The full-router shell tests also mock `useAuth` and the
  `me` resource, and wrap `RouterProvider` in `TenantProvider` to mirror
  the production mount order.

## Tests (+11 → 254/254)

| File | Tests | What it proves |
|---|---|---|
| `components/layouts/useNavEntries.unit.test.tsx` | 8 | **Real tree (5):** flag-on ADMIN sees Dashboard + Users in declared order; flag-off hides Users; a tenant with no `features` config fails closed; VIEWER sees Dashboard only; `to` projects `fullPath` with pathless segments excluded (`/users`, not `/_authenticated/_admin/users`). **Synthetic (3):** sorting ignores tree order; roles inherit from an ancestor layout's declaration; routes without `nav` never appear |
| `components/layouts/SideNavLayout.unit.test.tsx` | 3 | Full router at `/dashboard`: flag-on ADMIN gets both links; flag-off hides Users; non-ADMIN hides Users — the registry wired through the real shell, not just the pure function |

## Source Files

| File | Key symbols |
|---|---|
| `routes/-nav.ts` | `RouteNavMeta`, `NavMenuItem`, `FeatureFlagName`; `StaticDataRouteOption` augmentation — `nav`/`roles`/`featureFlag` at this flip, joined later by `breadcrumb` (#11) and `offlineOnly`/`offlineReady` (#15) |
| `components/layouts/useNavEntries.ts` | `buildNavEntries` (pure projection), `requiredRoles` (ancestor walk), `useNavEntries` (`routesById` projection) |
| `components/layouts/SideNavLayout.tsx` | Registry-driven `SideNavLink` list — hardcoded links and inline predicates removed |
| `routes/_authenticated/dashboard.tsx` | `staticData.nav` — Dashboard, Home, order 10 |
| `routes/_authenticated/_admin/users.tsx` | `staticData.nav` — Users, UserMultiple, order 20 — plus `featureFlag: FEATURES.USER_MANAGEMENT` |
| `routes/_authenticated/_admin.tsx` | `REQUIRED_ROLES` — single roles declaration feeding both the gate and `staticData.roles` |
| `tenant/useFeature.ts` | `isFeatureEnabled` — the one flag check behind `useFeature` and the registry filter |

The first two files carry a `// Wiki:` header line pointing back to this
page. Keep this filename stable — if the page is renamed, those code
pointers need updating too.

## Conventions Established

- **Menus read the registered tree, never `matches`** — `router.routesById`
  plus `staticData` for destinations; `matches` serves the current branch
  (breadcrumbs), not the menu.
- **`staticData.nav` presence is menu visibility** — no declaration, no
  entry; there is no second list anywhere.
- **Role and flag metadata live with the enforcement point** — the layout
  or section that enforces the rule owns the declaration (`REQUIRED_ROLES`,
  `FEATURES` constants), and the nav filter consumes it. A second copy is
  drift waiting to happen.
- **Flags run through `isFeatureEnabled`** — fail-closed, one
  implementation, never a raw flag string in a route file.
- **Order numbers leave gaps** (10, 20, …) so entries can be inserted
  without renumbering.

## Related Pages

- [Route Feature Flags](Routing-Planned-Route-Feature-Flags) — the
  `beforeLoad` gate whose flag constant the registry filter shares
- [RBAC Role-Based Layouts](Routing-Planned-RBAC-Layouts) — the `_admin`
  gate; its `REQUIRED_ROLES` now feeds the nav filter too
- [Offline and PWA Route Gating](Routing-Planned-Offline-PWA-Route-Gating) —
  where the deferred connectivity axis shipped: the `isOnline` filter and
  the `offlineOnly`/`offlineReady` inheritance
- [NR Route Devtools](Routing-Planned-NR-Route-Devtools) — the inspector's
  verdict view runs this page's own helpers (`requiredRoles`, `inheritFlag`,
  `isFeatureEnabled`); any future filter axis added to `buildNavEntries`
  must extend `registryVerdicts` in the same change
- [Breadcrumbs](Routing-Planned-Breadcrumbs) — the `matches`-based
  consumer; shares the `staticData` augmentation seam
- [File-Based Routing](File-Based-Routing) — per-route API table
  (`staticData` row), dash-prefix rule for `routes/-nav.ts`

## References

- Upstream reference builder (the pattern ported here):
  `getMenuEntries` / `isRouteAccessible` in
  `nr-waste-plus/frontend/src/routes/routePaths.tsx`, rendered by
  `components/Layout/LayoutSideNav/index.tsx`
