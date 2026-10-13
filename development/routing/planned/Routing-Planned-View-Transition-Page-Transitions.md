---
type: Reference
title: ViewTransition Page Transitions
description: Implemented view transitions in frontend_old — the defaultViewTransition router option with a types decision function, a two-layer prefers-reduced-motion guard, and the auth-handoff opt-out
last_updated: '2026-10-12'
---

# ViewTransition Page Transitions

**Status: Implemented** in `frontend_old` — tsc clean, eslint clean, the
264/264 vitest suite grew to **271/271** passing (35 files; the router suite
`src/router.unit.test.tsx` grew 4 → 11 tests). This page was originally a
planned stub; the filename keeps its `Routing-Planned-` prefix because the
wiki updates stubs in place (code → test → document). All paths are under
`frontend_old/src/`.

## How It Works

The stub's target design is **stale and was rewritten around an API
correction**. It sketched TanStack Router's `<ViewTransition>` component
wrapping `<Outlet />` with `enter`/`exit` props — that component **no longer
exists** in the installed `@tanstack/react-router` **v1.170** (verified: zero
hits across the dist). The modern seam is a single router option:

```typescript
// router.tsx — createAppRouter
defaultViewTransition: { types: viewTransitionTypes },
```

`defaultViewTransition` accepts `boolean | ViewTransitionOptions`, where
`ViewTransitionOptions = { types: string[] | ((locationChangeInfo) => string[] | false) }`.
Per-navigation control is the `viewTransition` flag on `NavigateOptions` —
the same object `navigate()` and `<Link>` accept.

### The types decision function

`viewTransitionTypes` is exported pure so the decision matrix is testable
without a browser:

```typescript
export const viewTransitionTypes = (change: ViewTransitionChangeInfo): string[] | false => {
  if (prefersReducedMotion()) return false;
  if (!change.pathChanged) return false;
  return [];
};
```

- **Reduced motion → `false`** — the router runs the navigation plainly, no
  transition started.
- **Search/hash-only change → `false`** — `pathChanged` is false, so the
  page itself did not change; a paginated table swap is not a page change
  and must not cross-fade.
- **Path change → `[]`** — the browser's default cross-fade, the animation
  the app actually ships.

### Runtime mechanics (v1.170 router-core)

The types function is invoked **only** when the browser supports the
`:active-view-transition-type` selector probe **and**
`document.startViewTransition` exists. There the router calls
`document.startViewTransition({ update, types })`; a `false` return means the
router skips the transition entirely. Browsers without types support never
run the types function.

### Two-layer reduced-motion

`prefers-reduced-motion` is honored twice:

1. **The JS guard** — `prefersReducedMotion()` inside `viewTransitionTypes`
   returns `false` → instant swap; testable in jsdom.
2. **The UA stylesheet** — browsers without types support (where the types
   function never runs) apply their own `prefers-reduced-motion` rule
   (`animation: none` on the transition pseudo-elements).

`matchMedia` is read **structurally** (`globalThis.matchMedia?.(...)`) —
lib.dom types it as always present, but non-DOM embeddings may genuinely
lack it, so a defensive read is required (eslint `no-unnecessary-condition`).

### Auth handoff

The post-OIDC landing→app redirect in `pages/LandingPage/index.tsx` opts out
via the official per-navigation `viewTransition: false`. Keycloak
round-trips are full document loads, so they are structurally never animated
— the stub's OIDC concern dissolves.

## ⚠ Deviations from the Stub's Target Design

1. **The stub's `<ViewTransition>` component (with `enter`/`exit` props) does
   not exist in v1.170.** The seam is the `defaultViewTransition` router
   option plus its `types` function, with per-navigation `viewTransition` as
   the opt-out — not a mounted component.
2. **No custom keyframes and no named types ship.** The app has no motion
   design, so path changes use the browser default cross-fade (`types: []`).
   Named types (`'slide-left'`, etc.) are the documented seam for when design
   supplies CSS keyframes — none exist today (ship-nothing-dead).
3. **The auth handoff opts out per-navigation.** Both post-OIDC `navigate()`
   calls in `pages/LandingPage/index.tsx` pass `viewTransition: false` — an
   auth handoff is not user wayfinding and must not cross-fade in over the
   landing page.
4. **One navigation can nest two transition wraps in v1.170.** The load
   pipeline and the commit each start a wrap; harmless in browsers, so the
   behavior test asserts the **types contract** (every wrap carries the
   default `[]`), never a call count.

## Tests (+7 → 271/271)

| File | Tests | What it proves |
|---|---|---|
| `router.unit.test.tsx` | 7 (4 → 11) | **Wiring:** `router.options.defaultViewTransition` equals `{ types: viewTransitionTypes }`. **Pure decision matrix (4):** reduced-motion → `false`; search/hash-only → `false`; path change → `[]`; missing `matchMedia` treated as motion-OK. **Behavior, types-capable browser (2):** a path navigation's transition wraps all carry the default `[]` types (types contract, not call count); under reduced motion the swap is instant with **zero** `document.startViewTransition` calls |
| `pages/LandingPage/index.unit.test.tsx` | (3 updated) | The post-OIDC `navigate()` exact-arg assertions now include `viewTransition: false` (safe restore, open-redirect fallback, no-stored-URL fallback) |

The behavior suite emulates a types-capable browser — a
`document.startViewTransition` spy plus `window.CSS.supports` stubbed to
`true` — and restores stock jsdom in `afterEach`, because jsdom ships neither
the API nor the `:active-view-transition-type` probe.

## Source Files

| File | Key symbols |
|---|---|
| `router.tsx` | `viewTransitionTypes` (exported pure decision function), `prefersReducedMotion` (structural `matchMedia` read), `defaultViewTransition: { types: viewTransitionTypes }` in `createAppRouter` |
| `pages/LandingPage/index.tsx` | Both post-OIDC `navigate()` calls pass `viewTransition: false` (auth handoff) |
| `router.unit.test.tsx` | The seven tests above; types-capable-browser emulation in `beforeEach`/`afterEach` |
| `pages/LandingPage/index.unit.test.tsx` | The three updated exact-arg assertions |

`router.tsx` carries a `// Wiki:` header line pointing back at this page
(plus Scroll Restoration and the other router-option features). Keep this
filename stable; a rename would break that code pointer.

## Conventions Established

- **View transitions are a router option, never a component** — v1.170 has no
  `<ViewTransition>`; `defaultViewTransition` in `createAppRouter` is the only
  global wiring point.
- **The types function is the single decision seam** — reduced-motion,
  search/hash-only, and path-change all resolve through
  `viewTransitionTypes`, exported pure so the matrix is testable without a
  browser.
- **Reduced motion is two-layer** — the JS guard for types-capable browsers
  (testable), the UA stylesheet for the rest.
- **Auth handoffs never animate** — post-OIDC redirects pass
  `viewTransition: false`; Keycloak round trips are full document loads and
  are structurally inert.
- **Assert the types contract, not transition call counts** — v1.170 nests
  two wraps per navigation; the wrap's `types` array is the stable thing to
  test.
- **`matchMedia` reads are structural, not type-optional** — lib.dom types it
  as always present; the defensive read satisfies `no-unnecessary-condition`
  and covers non-DOM embeddings.

## Related Pages

- [Scroll Restoration](Routing-Planned-Scroll-Restoration) — the other
  router-level option family; restoration runs alongside the transition
- [Intent-Based Preloading](Routing-Planned-Intent-Preloading) — the other
  `default*` router option shipped on `createAppRouter`
- [Route Loaders and Pending States](Routing-Planned-Route-Loaders) — the
  pending overlay that shares the navigation lifecycle
- [File-Based Routing](File-Based-Routing) — router setup section carrying
  the factory's current options
- [Head and Doc-Title Sync](Routing-Planned-Head-Doc-Title-Sync) — the other
  navigation-lifecycle concern (`<HeadContent />` materialisation)

## References

- Router factory: `frontend_old/src/router.tsx`
- Auth handoff opt-out: `frontend_old/src/pages/LandingPage/index.tsx`
- Mechanics read from the installed `@tanstack/react-router` v1.170 and
  `@tanstack/router-core` (`defaultViewTransition`, `ViewTransitionOptions`,
  the `:active-view-transition-type` probe)
- [MDN — View Transitions API](https://developer.mozilla.org/en-US/docs/Web/API/View_Transitions_API)
