---
type: Reference
title: Route-Change Telemetry
description: Implemented route telemetry in frontend_old — typed lifecycle-event subscriptions with keyed onBeforeNavigate→onRendered timing, one route_change per settled href, and a pathnames-only privacy payload
last_updated: '2026-10-12'
---

# Route-Change Telemetry

**Status: Implemented** in `frontend_old` — tsc clean, eslint clean, the
271/271 vitest suite grew to **275/275** passing (36 files; new module
`src/telemetry/routeTelemetry.ts` with its colocated
`routeTelemetry.unit.test.tsx`, 4 tests). This page was originally a planned
stub; the filename keeps its `Routing-Planned-` prefix because the wiki
updates stubs in place (code → test → document). All paths are under
`frontend_old/src/`.

## How It Works

The stub sketched one state-callback subscription; the shipped module
subscribes to **typed lifecycle events** instead (deviation 1).
`attachRouteTelemetry(router, { tenant, transport? })` wires two
subscriptions and returns a teardown function:

```typescript
// telemetry/routeTelemetry.ts — inside attachRouteTelemetry
const started = new Map<string, number>();
let lastHref: string | undefined;

const unsubscribeStart = router.subscribe('onBeforeNavigate', (event) => {
  started.set(event.toLocation.href, performance.now());
});

const unsubscribeRender = router.subscribe('onRendered', (event) => {
  const href = event.toLocation.href;
  const startedAt = started.get(href);
  /* Any timing for navigations that never rendered (aborted, redirected,
     preloaded) is moot once a render commits — keep the map bounded. */
  started.clear();

  if (href === lastHref) return;
  lastHref = href;

  transport.send({
    name: 'route_change',
    from: event.fromLocation?.pathname,
    to: event.toLocation.pathname,
    routeIds: router.state.matches.map((match) => match.routeId),
    loadMs: startedAt === undefined ? undefined : Math.round(performance.now() - startedAt),
    tenant: options.tenant,
    sessionId,
  });
});

return () => {
  unsubscribeStart();
  unsubscribeRender();
};
```

### Timing seam

- `onBeforeNavigate` records a `performance.now()` start timestamp **keyed by
  the target `toLocation.href`** — concurrent navigations do not clobber each
  other's clock.
- `onRendered` computes `loadMs` (rounded ms) from that key and **clears the
  whole map on every render**: timing for navigations that never rendered —
  aborted, redirected-away, preloaded — is moot once a render commits, so the
  map stays bounded.
- `loadMs` is `undefined` only when the rendered href never passed through
  `onBeforeNavigate` while subscribed.

### Emit-on-render contract

One `route_change` per **settled destination href**, deduplicated by href:

- `router.invalidate()` re-runs loaders and re-renders at the same href → no
  third event.
- Intent preloads are **structurally silent** — a preload never renders, so
  `onRendered` never fires for it.
- Superseded navigations never settle and never emit. Observed bonus in the
  denied-deep-link test: the `_admin` gate's replace-redirect during the
  initial `/users` load renders only `/unauthorized` — exactly **one** event,
  with `loadMs` present because the redirect used `navigate()` and its
  `onBeforeNavigate` fired.

### Privacy ladder (the stub's own rules, honored)

- **Pathnames only** — `from`/`to` are pathnames; query values are never
  sent. The full href is used internally only as the timing/dedupe key.
- **`routeIds` over raw hrefs** — the matched chain (root → leaf) is read
  from `router.state.matches` at emit; stable ids survive dynamic segments.
- **Opaque per-tab `sessionId`** — `crypto.randomUUID()` stored in
  `sessionStorage` under `telemetry.sessionId`, so a reload keeps the id; a
  `try/catch` falls back to a fresh per-call id when storage is unavailable
  (private mode) — still opaque, just not session-stable. No user identity is
  ever encoded.
- **Tenant included** — `main.tsx` passes the resolved `tenant.subdomain` at
  attach time.
- **Never** tokens or profile data.

### Transport

`TelemetryTransport = { send(event): void }` with `consoleTransport`
(`console.debug('[telemetry]', event)`) as the default — the stub's "console
stub until a collector exists", **no invented endpoints**. A Beacon or
batched-fetch sink is a drop-in replacement; the tests inject a recording
transport.

### Attach point

In `main.tsx`, immediately after `createAppRouter` and **before**
`createRoot(...).render`:

```typescript
// main.tsx
attachRouteTelemetry(router, { tenant: tenant.subdomain });
```

The router's lifecycle events do not depend on any component mounting —
telemetry lives **outside React** on purpose, and attaching before the first
render observes the initial navigation too. The module imports the router
factory as a **type only** (`import type { createAppRouter }`), so there is
no runtime import cycle.

## ⚠ Deviations from the Stub's Target Design

1. **API correction — the stub's sketch used the old subscription
   signature.** It wrote `router.subscribe(({ location, matches }) => …)`, a
   state callback. In v1.170 `subscribe(eventType, fn)` takes **typed
   lifecycle events** — `onBeforeNavigate | onBeforeLoad | onLoad |
   onResolved | onBeforeRouteMount | onRendered` — each carrying
   `NavigationEventInfo { fromLocation?, toLocation, pathChanged, hrefChanged,
   hashChanged }` with **no `matches` on the event**; the matched chain comes
   from `router.state.matches` at emit. Second API correction in the
   stub series, after Feature #13's `<ViewTransition>` removal.
2. **`staticData.telemetryName` did not ship.** The stub listed it as an
   optional seam "if ids prove noisy". They prove stable — the tests assert
   exact root→leaf id chains — so no metadata key ships today
   (ship-nothing-dead). Add it to the `routes/-nav.ts` augmentation if a real
   collector ever finds ids noisy.
3. **The transport ships as a console stub only.** The stub demanded
   "pluggable transport (console stub until a collector exists — no invented
   endpoints)"; that is exactly what ships: the `TelemetryTransport` interface
   plus `consoleTransport`, with injection used by the tests. No network call,
   no endpoint constant anywhere.

## Tests (+4 → 275/275)

| File | Tests | What it proves |
|---|---|---|
| `telemetry/routeTelemetry.unit.test.tsx` | 4 | **Payload contract:** initial `/dashboard` event (`from` undefined, exact chain `__root__ → /_authenticated → /_authenticated/dashboard`) plus the `/users` follow-up (`from: /dashboard`, exact five-id chain ending `/_authenticated/_admin/users/`, numeric `loadMs`, one shared `sessionId` across events). **Same-href dedupe:** `router.invalidate()` re-runs loaders and re-renders at `/users` — no third event. **Teardown:** after `detach()`, a navigation emits nothing (both subscriptions gone). **Denied deep link:** ADMIN-less user at `/users` → exactly ONE settled event for `/unauthorized`, `loadMs` a number |

The harness renders the full router at a `createMemoryHistory` URL, attaches
telemetry with a recording transport **before** render, and mocks the
resource classes so no HTTP runs; `sessionStorage` is cleared per test.

## Source Files

| File | Key symbols |
|---|---|
| `telemetry/routeTelemetry.ts` | `attachRouteTelemetry(router, { tenant, transport? })` → teardown; `RouteTelemetryEvent`; `TelemetryTransport`; `consoleTransport`; `getSessionId()` |
| `main.tsx` | `attachRouteTelemetry(router, { tenant: tenant.subdomain })` between `createAppRouter` and `createRoot(...).render` |
| `telemetry/routeTelemetry.unit.test.tsx` | The four tests above; `renderWithTelemetry` recording-transport harness |

`routeTelemetry.ts` and its test carry `// Wiki:` header lines pointing at
this page (the planned path — kept valid by the in-place flip). `main.tsx`
has no header pointer; its attach block is documented by an inline comment.
Keep this filename stable; a rename would break the two code pointers.

## Conventions Established

- **Telemetry attaches outside React** — in `main.tsx` after
  `createAppRouter`, before the first render; lifecycle events fire whether or
  not a component tree mounts.
- **Type-only router import** — `import type { createAppRouter }` plus
  `ReturnType<typeof …>`; instrumentation never pulls the router module at
  runtime.
- **Emit on render, dedupe by href** — settled destinations produce events;
  same-href re-renders and preloads never do.
- **Timing maps are keyed and cleared** — one `performance.now()` seam keyed
  by `toLocation.href`, cleared on every render to stay bounded.
- **Privacy ladder is a payload contract** — pathnames, stable route ids,
  opaque session id, tenant subdomain; never query values, tokens, or profile
  data. `fromLocation`/`toLocation` are read for `pathname` only.
- **`crypto` is used bare** — lib.dom types it non-optional, so
  `crypto.randomUUID()` needs no existence guard (eslint
  `no-unnecessary-condition`); same precedent as `http/middlewares/trace.ts`.
- **`noUncheckedIndexedAccess` is off** — test reads like `sends[0]` stay
  non-nullable after `toHaveLength` asserts; no `!` assertions needed.

## Related Pages

- [Route Loaders and Pending States](Routing-Planned-Route-Loaders) — loader
  time lives inside the `onBeforeNavigate → onRendered` window `loadMs`
  measures
- [Intent-Based Preloading](Routing-Planned-Intent-Preloading) — preloads
  never render, so telemetry is structurally silent about them
- [Catch-All Branded 404](Routing-Planned-Catch-All-404) — unknown URLs
  settle on the catch-all and emit like any other destination
- [RBAC Role-Based Layouts](Routing-Planned-RBAC-Layouts) — the `_admin`
  gate's redirect is the settled-destination case the fourth test pins
- [File-Based Routing](File-Based-Routing) — route ids are the privacy
  ladder's stable identifier
- [Head and Doc-Title Sync](Routing-Planned-Head-Doc-Title-Sync) — the other
  navigation-lifecycle concern (`<HeadContent />` materialisation)
- [NR Route Devtools](Routing-Planned-NR-Route-Devtools) — post-plan #16
  uses this page's transport seam: in DEV, `telemetryRecorder` (a 25-event
  ring feeding the inspector's Telemetry section) replaces
  `consoleTransport` at attach; production keeps the plain stub

## References

- Module: `frontend_old/src/telemetry/routeTelemetry.ts` (header `// Wiki:`
  pointer); unit test colocated
- Attach: `frontend_old/src/main.tsx` (after `createAppRouter`, before render)
- Event shapes read from the installed `@tanstack/react-router` v1.170 /
  `@tanstack/router-core` dist: `RouterEvents` (six lifecycle events),
  `NavigationEventInfo { fromLocation?, toLocation, pathChanged, hrefChanged,
  hashChanged }`; `subscribe(eventType, fn)` returns an unsubscribe function
- Pipeline-trace precedent (bare `crypto`, module seam):
  `frontend_old/src/http/middlewares/trace.ts`
- [TanStack Router — API reference](https://tanstack.com/router/latest/docs/framework/react/api/router)
