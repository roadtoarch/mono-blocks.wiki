---
type: Planned
title: Planned — Route-Change Telemetry
description: Planned routing feature for frontend_old — route-change instrumentation from router subscriptions for analytics and performance monitoring
last_updated: '2026-10-09'
---

# Planned: Route-Change Telemetry

**Status: Planned.** Implementation target: `frontend_old` — the single
reference codebase for all routing features
([doctrine](Routing-Overview)). Update this page in place when implemented.

## Current State

- No route-change instrumentation in either consuming app. `frontend_old`
  has trace middleware in its API pipeline (`src/http/middlewares/trace.ts`)
  but nothing observes navigation.
- The reference app does not emit route telemetry — net-new capability.

## Target Design

One subscription on the router, outside React, attached right after the
router is created in `main.tsx`:

```typescript
// frontend_old/src/telemetry/routeTelemetry.ts
export const attachRouteTelemetry = (router: AppRouter) => {
  let previous: string | undefined;
  router.subscribe(({ location, matches }) => {
    if (location.href === previous) return;
    previous = location.href;
    track('route_change', {
      from: previous,
      to: location.href,
      routeIds: matches.map((m) => m.routeId),
      loadMs: /* timing from the navigation payload */,
    });
  });
};

// main.tsx — after createAppRouter(...)
attachRouteTelemetry(router);
```

Emit one event per completed navigation with source/destination, matched
route ids, and loader duration. Route ids (`matches.map(m => m.routeId)`)
are stable identifiers — prefer them over raw hrefs when a route has dynamic
segments. Tenant and auth context make the events richer: include the
resolved tenant subdomain (available in `main.tsx`) and an anonymous
session id, never tokens or profile data.

## How To Add

1. Create the telemetry module; keep the transport pluggable (console stub
   until a collector exists — no invented endpoints).
2. Subscribe in `main.tsx` after `createAppRouter`; guard against duplicate
   events on the same href.
3. Include route ids, durations, and tenant — no query values, no user
   identity beyond an opaque session id.
4. Add optional `staticData.telemetryName` for human-readable route names if
   ids prove noisy.
5. Unit tests: same-href updates are not re-emitted; one event per
   navigation; subscription detached on teardown.

## References

- Attachment point: `frontend_old/src/main.tsx` (after `createAppRouter()`)
- Existing pipeline trace for consistency: `frontend_old/src/http/middlewares/trace.ts`
- Stable ids source: matched routes via `router.state.matches`
- Per-route API table: [File-Based Routing](File-Based-Routing)
