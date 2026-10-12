---
type: Planned
title: Planned — ViewTransition Page Transitions
description: Planned routing feature for frontend_old — ViewTransition-based route animations that respect prefers-reduced-motion
last_updated: '2026-10-09'
---

# Planned: ViewTransition Page Transitions

**Status: Planned.** Implementation target: `frontend_old` — the single
reference codebase for all routing features
([doctrine](Routing-Overview)). Update this page in place when implemented.

## Current State

- No view transitions in either consuming app; navigations swap content
  instantly.
- The reference app does not use them either — net-new capability.

## Target Design

TanStack Router ships a `<ViewTransition>` component that wraps route
transitions. The natural mount point is the auth layout, so every
authenticated navigation animates from one place:

```tsx
// frontend_old/src/routes/_authenticated.tsx
const AuthenticatedLayout = () => {
  /* …existing auth checks… */
  return (
    <AppShell>
      <ViewTransition>
        <Outlet />
      </ViewTransition>
    </AppShell>
  );
};
```

Narrow the scope to specific transitions with `defaultOptions` on the router
(`enter`/`exit` named transitions) rather than wrapping every route.

`prefers-reduced-motion` is mandatory. The View Transitions API honors the
OS setting in supporting browsers, but add an explicit guard so the behavior
is testable and consistent:

```tsx
const prefersReducedMotion = () =>
  globalThis.matchMedia?.('(prefers-reduced-motion: reduce)').matches ?? false;

<ViewTransition
  enter={prefersReducedMotion() ? undefined : 'fade-in'}
  exit={prefersReducedMotion() ? undefined : 'fade-out'}
>
```

## How To Add

1. Wrap the `<Outlet />` in `frontend_old/src/routes/_authenticated.tsx`
   with `<ViewTransition>`; wrap the root `<Outlet />` in `__root.tsx` too
   if the landing page should animate.
2. Define named enter/exit options on `createRouter` in `router.tsx` — keep
   durations short (≤ 200 ms) so navigation never feels blocked.
3. Add the reduced-motion guard; test with the OS setting on and off.
4. Watch interaction with the OIDC redirect flow and
   [scroll restoration](Routing-Planned-Scroll-Restoration): restoration
   runs after the transition commits; auth redirects should not animate.
5. Unit tests: with reduced motion, no transition classes are applied.

## References

- Mount point: `frontend_old/src/routes/_authenticated.tsx`
- Related: [Scroll Restoration](Routing-Planned-Scroll-Restoration)
