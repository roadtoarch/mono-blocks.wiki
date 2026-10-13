---
type: Reference
title: Breadcrumbs
description: Implemented route-match breadcrumbs in frontend_old — staticData labels shared with the side-nav registry, pure buildCrumbs projection, Carbon trail without nested anchors, single-crumb hiding
last_updated: '2026-10-12'
---

# Breadcrumbs

**Status: Implemented** in `frontend_old` — tsc clean, eslint clean, the
256/256 vitest suite grew to **262/262** passing (35 files; 6 new in
`components/layouts/Breadcrumbs.unit.test.tsx`). This page was originally a
planned stub; the filename keeps its `Routing-Planned-` prefix because the
wiki updates stubs in place (code → test → document). All paths below are
under `frontend_old/src/`.

## How It Works

Routes declare their crumb label in the same `staticData` object the
[side-nav registry](Routing-Planned-Side-Nav-Registry) reads — the
augmentation in `routes/-nav.ts` carries `breadcrumb` alongside
`nav`/`roles`/`featureFlag`, so menus, breadcrumbs, and
[doc titles](Routing-Planned-Head-Doc-Title-Sync) keep one metadata source
and no parallel registry exists:

```typescript
// routes/_authenticated/_admin/users.tsx — beside staticData.nav and featureFlag
staticData: {
  nav: { label: 'Users', icon: UserMultiple, order: 20 },
  featureFlag: FEATURES.USER_MANAGEMENT,
  breadcrumb: 'Users',
},

// routes/_authenticated/_admin/users.invite.tsx — the route's only declaration
staticData: { breadcrumb: 'Invite user' },
```

The trail is a pure projection over the router's match chain:

```tsx
// components/layouts/Breadcrumbs.tsx
export const buildCrumbs = (matches: readonly CrumbSourceMatch[]): Crumb[] => {
  const crumbs: Crumb[] = [];
  for (const match of matches) {
    const label = match.staticData?.breadcrumb;
    if (label !== undefined) crumbs.push({ label, to: match.pathname });
  }
  return crumbs;
};
```

`CrumbSourceMatch` is the narrow structural slice the trail reads
(`pathname` + optional `staticData`); real v1.170 matches satisfy it, and
the pure tests can pass synthetic objects through the same signature. The
component feeds it `useRouterState({ select: (s) => s.matches })` inside a
`useMemo`, and **`crumbs.length <= 1` renders null** — the single-crumb
hiding rule that keeps `/dashboard` and the `/users` index trail-free
without per-route special cases (those routes declare no breadcrumb
metadata at all).

Carbon's `<Breadcrumb>` renders the `nav[aria-label="Breadcrumb"]`
landmark itself. Two `BreadcrumbItem` shapes do the work:

- a **string child** renders Carbon `Text` carrying `aria-current="page"`
  — the current crumb, plain text;
- an **element child** is cloned with Carbon's `--link` class, so putting
  a TanStack `<Link>` as the child yields SPA ancestor crumbs **without
  nested anchors** (Carbon never receives an `href` of its own). The
  dynamic `to={string}` on `Link` passes tsc — the registered-path literal
  constraint (`ConstrainLiteral`) resolves through JSX.

Mounting is one line in one place: `AppShellRouter` renders
`<Breadcrumbs />` once above `{children}` inside both branch wrappers, so
the `side-nav` and `top-nav` variants get the trail without per-layout
edits.

## Doctrine: the Pair — `matches` for the Current Branch, `routesById` for the Tree

The [Side-Nav Registry](Routing-Planned-Side-Nav-Registry) records the
other half of this rule; together they are the full doctrine:

- **`matches` is the correct source for current-branch consumers.**
  Breadcrumbs describe exactly the chain of routes the visitor is on —
  the current page and its ancestors. `matches` holds precisely that, in
  order, with resolved `pathname`s.
- **`router.routesById` is the correct source for full-tree consumers.**
  A menu lists destinations you are *not* on, so it must project the whole
  registered tree. The same `staticData` object backs both consumers;
  only the slice of router state differs, on purpose.

## ⚠ Deviations from the Stub's Target Design

1. **The stub's sketch API predates the v1.170 match flattening.**
   `matches.map((m) => m.route.options.staticData?.breadcrumb)` is wrong
   for the installed router: `RouteMatch` carries `staticData` (and
   `pathname`) **directly** — `m.staticData`, no `route.options` hop. The
   shipped projection and its structural type follow the flattened shape,
   and links use `match.pathname` (params substituted at match time), not
   the route pattern.
2. **No param-aware function label shipped — string only.** The stub
   allowed `breadcrumb` to be a string or a param-aware function; no
   dynamic routes exist in the app yet, so a function form would be dead
   code. When a `$param` route arrives, its label can become a function
   then (ship-nothing-dead).
3. **Mounting lives in `AppShellRouter`, not the layout wrappers.** The
   stub's step 2 said to render the trail "in the layout wrappers"
   (`SideNavLayout` / `TopNavLayout`). One mount in `AppShellRouter` —
   which already wraps both branches — gives every variant the trail from
   a single wiring point.
4. **Hiding is the generic single-crumb rule, not per-route flags.** The
   stub said "hide on `/` and `/dashboard`". The shipped rule — a trail of
   one crumb or fewer renders nothing — hides both routes and every future
   index page with no declaration and no special case.

## Tests (+6 → 262/262)

| File | Tests | What it proves |
|---|---|---|
| `components/layouts/Breadcrumbs.unit.test.tsx` | 6 | **Pure projection (2):** breadcrumb-declaring matches keep match order and link `match.pathname` (`/users`, `/users/invite`); matches with no labels yield `[]`. **Full router (4):** at `/users/invite` both nav variants render the `nav[aria-label="Breadcrumb"]` landmark with an SPA `Users` link (`href="/users"`) and the current crumb `Invite user` carrying `aria-current="page"`; `/dashboard` renders no breadcrumb landmark (nothing declared); `/users` renders nothing — the single-crumb trail is hidden |

## Source Files

| File | Key symbols |
|---|---|
| `routes/-nav.ts` | `StaticDataRouteOption` augmentation — `breadcrumb` declared beside `nav`/`roles`/`featureFlag` (one metadata source) |
| `components/layouts/Breadcrumbs.tsx` | `buildCrumbs` (pure trail projection), `CrumbSourceMatch` (structural match slice), `Breadcrumbs` (matches → Carbon trail) |
| `components/layouts/AppShellRouter.tsx` | The single `<Breadcrumbs />` mount, above `{children}` in both nav-variant branches |
| `routes/_authenticated/_admin/users.tsx` | `staticData.breadcrumb: 'Users'` — declared beside `nav` and `featureFlag` |
| `routes/_authenticated/_admin/users.invite.tsx` | `staticData.breadcrumb: 'Invite user'` — the route's only declaration |
| `components/layouts/Breadcrumbs.unit.test.tsx` | The six tests above; `buildCrumbs` imported directly for the pure cases |

`Breadcrumbs.tsx` carries a `// Wiki:` header line pointing back at this
page, and an eslint-disable for `react-refresh/only-export-components` —
the pure `buildCrumbs` builder is deliberately colocated with its single
consumer because the tests import it directly. `routes/-nav.ts`'s header
points at the Side-Nav Registry page. Keep both filenames stable; a
rename would break those code pointers.

## Conventions Established

- **Breadcrumbs read `matches`; menus read `router.routesById`** — the
  doctrine pair, with the same `staticData` object behind both.
- **`staticData.breadcrumb` presence opts a route into the trail** — no
  declaration, no crumb; there is no second label source anywhere.
- **Links carry `match.pathname`** — the resolved path with params
  substituted, never the route pattern with `$param` placeholders.
- **One crumb or fewer renders nothing** — generic hiding, no per-route
  exceptions.
- **Ancestor crumbs are TanStack `<Link>` children of `BreadcrumbItem`** —
  Carbon clones them with the `--link` class, so SPA navigation works
  without nested anchors; the current crumb is a string child carrying
  `aria-current="page"`.

## Related Pages

- [Side-Nav Registry](Routing-Planned-Side-Nav-Registry) — the doctrine
  pair: same `staticData` seam, `routesById` projection for the menu
- [Head and Doc-Title Sync](Routing-Planned-Head-Doc-Title-Sync) — the
  third `staticData` consumer (doc titles via `head:` / `match.context`)
- [File-Based Routing](File-Based-Routing) — per-route API table
  (`staticData` row), dash-prefix rule for `routes/-nav.ts`
- [Scroll Restoration](Routing-Planned-Scroll-Restoration) — another
  shell-level concern wired once and router-managed thereafter

## References

- Trail component and builder: `frontend_old/src/components/layouts/Breadcrumbs.tsx`
- Metadata augmentation: `frontend_old/src/routes/-nav.ts`
- Mount point: `frontend_old/src/components/layouts/AppShellRouter.tsx`
- Tests: `frontend_old/src/components/layouts/Breadcrumbs.unit.test.tsx`
