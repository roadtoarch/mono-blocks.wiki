---
type: Planned
title: Planned — Breadcrumbs from Route Matches
description: Planned routing feature for frontend_old — breadcrumbs derived from useRouterState matches and per-route staticData
last_updated: '2026-10-09'
---

# Planned: Breadcrumbs from Route Matches

**Status: Planned.** Implementation target: `frontend_old` — the single
reference codebase for all routing features
([doctrine](Routing-Overview)). Update this page in place when implemented.

## Current State

- No breadcrumbs in either consuming app; no shell region exists for them.
- The reference app has no breadcrumb component either, but its `id` fields
  on `RouteDescription` and the `matches`-scan in `RootLayout` show the
  intended data source: per-route display labels resolved from the matched
  tree.

## Target Design

Per-route label in `staticData`, rendered from the matched route chain —
sharing the same metadata object as the
[side-nav registry](Routing-Planned-Side-Nav-Registry):

```typescript
// frontend_old/src/routes/_authenticated/_admin/users.invite.tsx
export const Route = createFileRoute('/_authenticated/_admin/users/invite')({
  staticData: { breadcrumb: 'Invite user' },
  component: InviteUserPage,
});
```

```tsx
function Breadcrumbs() {
  const matches = useRouterState({ select: (s) => s.matches });
  const crumbs = matches
    .map((m) => m.route.options.staticData?.breadcrumb)
    .filter(Boolean);
  return <nav aria-label="Breadcrumb">…</nav>;
}
```

Mount once in the shell — above the `<Outlet />` in `AppShellRouter` /
`SideNavLayout`, so both `side-nav` and `top-nav` tenants get it. Because
labels come from `matches`, breadcrumbs, the side-nav registry, and
[doc titles](Routing-Planned-Head-Doc-Title-Sync) share one metadata source —
do not add a parallel registry.

## How To Add

1. Extend the `staticData` shape with `breadcrumb` (string or param-aware
   function); augment `StaticDataRouteOption`.
2. Build the `Breadcrumbs` component; render it in the layout wrappers from
   `frontend_old/src/components/layouts/` (hide on `/` and `/dashboard`).
3. Add labels to the existing routes (Dashboard, Users, Invite) first; param
   labels matter once more dynamic routes arrive.
4. Unit tests: matches → crumb list; layout renders breadcrumbs above the
   outlet for both nav variants.

## References

- Shell to mount into: `frontend_old/src/components/layouts/AppShellRouter.tsx`,
  `SideNavLayout.tsx`, `TopNavLayout.tsx`
- Data-source pattern: `RootLayout` matches scan in
  `nr-waste-plus/frontend/src/routes/routeTree.tsx`
- Metadata plan: [Side-Nav Registry](Routing-Planned-Side-Nav-Registry)
