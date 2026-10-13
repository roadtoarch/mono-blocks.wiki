---
type: Reference
title: Scroll Restoration
description: Implemented router-managed scroll restoration in frontend_old — scrollRestoration option, v1.170 save/restore mechanics, sessionStorage persistence, and the fresh-navigation guarantee
last_updated: '2026-10-12'
---

# Scroll Restoration

**Status: Implemented** in `frontend_old` — tsc clean, eslint clean, the
254/254 vitest suite grew to **256/256** passing (34 files; both new tests
colocated in `src/router.unit.test.tsx`). This page was originally a planned
stub; the filename keeps its `Routing-Planned-` prefix because the wiki
updates stubs in place (code → test → document). All paths below are under
`frontend_old/src/`.

## How It Works

One router option in the factory does the whole job:

```typescript
// router.tsx — createAppRouter
scrollRestoration: true,
```

The installed TanStack Router is **v1.170**, and its mechanics are worth
knowing because they explain the behavior the tests assert:

- **The router option is the modern API.** The `<ScrollRestoration />`
  component is **deprecated** in v1.170 — nothing is mounted in the tree.
- `setupScrollRestoration` wires two hooks into every navigation:
  - **`onBeforeLoad`** snapshots `scrollX`/`scrollY` of the tracked scroll
    targets (the window by default), keyed by `getKey(location)` — which
    defaults to `state.__TSR_key`, falling back to the location `href`.
  - **`onRendered`** restores the saved offset for the *destination* key,
    or scrolls to top when no position was stored. The very first render is
    skipped (the `_scroll.n` / `resetScroll` flag), and hash navigations
    `scrollIntoView` the target element instead of restoring an offset.
- **Positions survive reloads.** The saved map is written to
  `sessionStorage` under `tsr-scroll-restoration-v1_3` on `pagehide`.
- **The browser is told to stand down:** the router sets
  `history.scrollRestoration` to `'manual'`, so the native history scroll
  does not race the router's restore.

Two consequences matter for the auth app:

- **A fresh navigation starts at the top.** An unvisited URL has no stored
  position, so `onRendered` scrolls to top — the OIDC round trip (login
  redirect restoring a deep page) is a fresh navigation and lands at the top
  by construction, not by a special case.
- **Back/Forward returns to the previous offset.** The `onBeforeLoad`
  snapshot is what `history.back()` replays.

## ⚠ Deviations from the Stub's Target Design

1. **The stub's route-level `restoreScroll: false` API does not exist in
   v1.170.** The per-location opt-out seam is the *function* form of the
   router option — `scrollRestoration: ({ location }) => boolean`. Not
   shipped: the app has no modal-style flows that would need it, and the
   ship-nothing-dead doctrine keeps the seam documented rather than wired.
2. **Stub step 2 (annotate the invite subpage) was not needed.** Default
   keying is per-URL `href`, so users → invite → Back already restores the
   users table offset without any route annotation.
3. **Stub step 4 (real-browser verification) stays manual.** The jsdom test
   proves the wiring and the save/restore mechanism through a `window.scrollTo`
   spy (jsdom reports "not implemented" for real scrolling); actual browser
   QA of the users → invite → Back flow remains a listed manual verification
   step, not an automated one.
4. **Stub step 5 (ViewTransition coordination) is now moot.** The
   [ViewTransition](Routing-Planned-View-Transition-Page-Transitions)
   feature shipped as the browser's default cross-fade — no custom keyframes
   delay the transition commit, so restoration runs on the same timeline as
   before; there is no transition/restore ordering to reconcile.

## Tests (+2 → 256/256)

| File | Tests | What it proves |
|---|---|---|
| `router.unit.test.tsx` | 2 | **Wiring:** `router.options.scrollRestoration === true` on a real `createAppRouter` instance. **Behavior (full router):** with `window.scrollTo` spied and `window.scrollY` forced to 120 plus a document-dispatched `scroll` event (so the router tracks the window), dashboard → `/unauthorized` asserts `scrollTo({ top: 0, left: 0 })` — fresh navigations start at the top — and then `router.history.back()` restores `top: 120` |

## Source Files

| File | Key symbols |
|---|---|
| `router.tsx` | `createAppRouter` — `scrollRestoration: true` plus the explanatory comment block covering the opt-out seam |
| `router.unit.test.tsx` | The two tests above; `window.scrollTo` spy installed in `beforeEach` |

`router.tsx` carries three `// Wiki:` header lines — Route Loaders, Route
Error Component, and this page. Keep this filename stable; a rename would
break those code pointers.

## Conventions Established

- **Scroll restoration is a router option, never a component** — v1.170
  deprecates `<ScrollRestoration />`; the option in `createAppRouter` is the
  only wiring point.
- **Fresh navigations start at the top, always** — no per-route exceptions;
  the OIDC round trip depends on this guarantee.
- **Per-location opt-outs use the function form when they arrive**
  (`({ location }) => boolean`), not a per-route flag that this version does
  not have.
- **jsdom scroll tests spy `window.scrollTo` and drive a real `scroll`
  event** — the router only tracks the window after it sees one.

## Related Pages

- [File-Based Routing](File-Based-Routing) — router setup section carrying
  the factory's current options
- [Route Loaders and Pending States](Routing-Planned-Route-Loaders) and
  [Per-Route errorComponent](Routing-Planned-Route-Error-Component) — the
  other two features documented on `router.tsx`'s header pointers
- [Intent-Based Preloading](Routing-Planned-Intent-Preloading) — the other
  router-level option family (`defaultPreload`)
- [ViewTransition Page Transitions](Routing-Planned-View-Transition-Page-Transitions) —
  the shipped cross-fade transition; its default (non-commit-delaying)
  animation leaves restoration ordering unchanged

## References

- Router factory: `frontend_old/src/router.tsx`
- Mechanics read from the installed `@tanstack/react-router` v1.170
  (`setupScrollRestoration`, `onBeforeLoad` / `onRendered`,
  `tsr-scroll-restoration-v1_3`)
