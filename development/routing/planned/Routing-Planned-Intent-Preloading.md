---
type: Reference
title: Intent-Based Preloading
description: Implemented intent preloading in frontend_old — defaultPreload intent with a 30s reuse window, query-cache composition, beforeLoad gates running on preload, and a documented-but-unused opt-out seam
last_updated: '2026-10-12'
---

# Intent-Based Preloading

**Status: Implemented** in `frontend_old` — tsc clean, eslint clean, the
262/262 vitest suite grew to **264/264** passing (35 files; both new tests
colocated in `src/router.unit.test.tsx`, which grew 2 → 4). This page was
originally a planned stub; the filename keeps its `Routing-Planned-` prefix
because the wiki updates stubs in place (code → test → document). All paths
below are under `frontend_old/src/`.

## How It Works

Two options in the factory enable the whole feature:

```typescript
// router.tsx — createAppRouter, beside the pending-state options
defaultPreload: 'intent',
/* Reuse a preloaded response for 30s of hover→click travel time. */
defaultPreloadStaleTime: 30_000,
```

Hovering (or focusing) any `<Link>` warms its route's loader and code-split
chunk after the router's default 50ms delay — untouched — so the click
resolves from data that is already fetched. Three properties matter:

- **Preloading composes with the query cache.** Preloaded loader data lands
  in the *same* `QueryClient` the loaders run against; the users loader uses
  `queryClient.query({ ...options, staleTime: 'static' })` (see
  [Route Loaders](Routing-Planned-Route-Loaders)), so the clicked navigation
  resolves from cache with zero refetch. The behavior test proves exactly
  one fetch across hover + click.
- **`defaultPreloadStaleTime` is router bookkeeping, not cache policy.** The
  30s window governs only how long the router reuses its hover→click preload
  record; data freshness stays with the `staleTime` each loader sets on the
  QueryClient.
- **`beforeLoad` gates still run on preload.** Hovering a role-restricted
  link executes the route's `beforeLoad` — the gate redirects before any
  loader runs, so a visitor never pre-fetches data they cannot see.

The feature is router-option-only: every existing `Link` inherits intent
preloading automatically. Both link surfaces — the side-nav registry's Carbon
`SideNavLink as={Link}` entries ([Side-Nav Registry](Routing-Planned-Side-Nav-Registry))
and the breadcrumb trail's TanStack `Link` children
([Breadcrumbs](Routing-Planned-Breadcrumbs)) — needed no changes.

## ⚠ Deviations from the Stub's Target Design

1. **The opt-out seam ships documented-but-unused.** The stub's example put
   `preload: false` on `users.invite` — but the invite route has **no
   loader**, so its preload is merely the code-split chunk, and disabling
   that would be counterproductive. The router comment names the seam
   (`preload: false` on genuinely heavy or one-shot routes) for when such a
   route appears; the ship-nothing-dead rule keeps it a comment, not dead
   wiring.
2. **Stub step 2 (audit `Link` targets in the nav and `TopNavLayout`) was
   not needed.** The option is global; both link surfaces consume the same
   router with no per-link configuration to audit.
3. **Stub step 4 (router-devtools verification) became two jsdom tests
   instead.** The wiring test asserts the router options directly, and the
   full-router behavior test observes the hover preload through a spied
   `user-resource` loader call — devtools remain a manual option, not the
   verification mechanism.

## Tests (+2 → 264/264)

| File | Tests | What it proves |
|---|---|---|
| `router.unit.test.tsx` | 4 (2 new) | **Wiring:** `router.options.defaultPreload === 'intent'` and `defaultPreloadStaleTime === 30_000` on a real `createAppRouter` instance. **Behavior (full router):** side-nav tenant at `/dashboard` (user-management flag on, `ADMIN` role) — `mouseEnter` on the registry-rendered Users link runs the `/users` loader (`listMock` called exactly once) while `router.state.location.pathname` is **still** `/dashboard`; the click then renders `No users found.` with `listMock` still at exactly one call — hover warmed the loader, and the click reused the cache |

## Source Files

| File | Key symbols |
|---|---|
| `router.tsx` | `createAppRouter` — `defaultPreload: 'intent'` and `defaultPreloadStaleTime: 30_000` with the doctrine comment block (50ms default delay, gates-on-preload, the `preload: false` seam) |
| `router.unit.test.tsx` | The four tests above; hoisted `listMock` (the `user-resource` spy that makes preloads observable), `matchMedia` `beforeAll` stub for Carbon's `<SideNav>` |
| `routes/_authenticated/_admin/users/index.tsx` | The loader half of the cache composition — `staleTime: 'static'` means the clicked navigation never refetches |
| `components/layouts/SideNavLayout.tsx` | `SideNavLink as={Link}` rendering — inherits intent preloading with no change |
| `routes/_authenticated/_admin/users.invite.tsx` | No loader — why the `preload: false` seam stays unused |

Neither `router.tsx` nor `router.unit.test.tsx` carries a `// Wiki:` header
pointing at this page (`router.tsx`'s three header lines name Route Loaders,
Route Error Component, and Scroll Restoration), so this page's filename is
not load-bearing for code pointers.

## Conventions Established

- **Preloading is a router option, never a per-link prop** — `Link`
  components stay declarative; the factory is the single wiring point, and
  every current and future link inherits the behavior.
- **The router's 50ms hover delay and the 30s reuse window are defaults,
  not tuning knobs** — change them only with a measured reason, and never
  confuse `defaultPreloadStaleTime` with query-cache policy; loaders own
  freshness via `staleTime`.
- **Gates run before warm fetches** — a preload is never a bypass for
  `beforeLoad` role/flag gates; the redirect wins, no data moves.
- **Opt out per route (`preload: false`) only when a genuinely heavy or
  one-shot route exists** — none does today; the seam lives in the router
  comment until one does.
- **Test-stack rule:** a full-router render of a page that uses react-query
  hooks must wrap `QueryClientProvider` with the *same* client instance
  passed to `createAppRouter` (production parity). A missing provider throws
  the page into the route error boundary, which hides the assertion anchor.

## Related Pages

- [Route Loaders and Pending States](Routing-Planned-Route-Loaders) — the
  loaders preloading warms; their `staleTime: 'static'` completes the
  cache-composition story
- [Side-Nav Registry](Routing-Planned-Side-Nav-Registry) — the registry
  links the behavior test hovers; `as={Link}` inherits the router option
- [Breadcrumbs](Routing-Planned-Breadcrumbs) — the other `<Link>` surface
  inheriting intent preloading unchanged
- [File-Based Routing](File-Based-Routing) — router setup section carrying
  the factory's current options; per-route API table's `preload` row
- [Scroll Restoration](Routing-Planned-Scroll-Restoration) — the sibling
  router-option feature, same factory, same in-place page history
- [Per-Route errorComponent](Routing-Planned-Route-Error-Component) — what
  a misconfigured test render surfaces instead of the asserted page (the
  missing-provider symptom above)

## References

- Router factory: `frontend_old/src/router.tsx`
- Tests: `frontend_old/src/router.unit.test.tsx`
- Cache-composition loader: `frontend_old/src/routes/_authenticated/_admin/users/index.tsx`
- Reference router options ported from:
  `nr-waste-plus/frontend/src/routes/routeTree.tsx`
