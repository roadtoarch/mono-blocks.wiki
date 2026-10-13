---
type: Reference
title: NR Route Devtools — TanStackNrRouteDevtoolsPanel
description: Post-plan Feature #16 in frontend_old — DEV-only TanStack Devtools dock (v2 shell) with stock Router/Query panels plus a custom NR inspector, the dev-only /devtools route, registry filter verdicts, connectivity, offline queue, and a 25-event telemetry ring
last_updated: '2026-10-12'
---

# NR Route Devtools — TanStackNrRouteDevtoolsPanel

**Status: Implemented** in `frontend_old` — tsc clean, eslint clean, the
304/304 vitest suite grew to **318/318** passing (47 files; 14 new cases
across three colocated test files — not one existing test file touched),
and a real `npm run build` verified the dock and the stock panels never
enter the production bundle. **This is Feature #16: it arrived after the
fifteen planned routing features had all shipped.** No stub preceded it —
the code shipped first and this page was created directly as its
Reference. The filename keeps the `Routing-Planned-` prefix for path
stability: eight `// Wiki:` code headers already point at exactly this
wiki path. All paths below are under `frontend_old/src/`.

## How It Works

### The dock mount — two gates, one lazy import

`routes/__root.tsx` decides at module scope whether a dock exists at all:

```tsx
// routes/__root.tsx — evaluated at build time; never under vitest
const ShowDevtools =
  import.meta.env.DEV && import.meta.env.MODE !== 'test' ? lazy(() => import('../DevTools')) : null;
```

The mount comment beside it records the naming: `src/DevTools.tsx` —
same flat-module shape as the reference app.

Rendered inside **both** root render branches — `RootRoute` (next to
`<Outlet />`) and `NotFoundFallback` (inside the AppShell it supplies):
an explicit `throw notFound()` replaces the subtree (the Feature #8
doctrine), so without the second mount the dock would vanish on
flag-off URLs precisely when the verdicts view is most useful. Each site
wraps the lazy component in `<Suspense fallback={null}>`.

Two gates, both load-bearing:

- `import.meta.env.DEV` → in a production build the ternary is `null`
  and `../DevTools` is no longer a module-graph edge — the shell and the
  stock panels cannot be bundled even accidentally.
- `MODE !== 'test'` → under vitest `DEV` is **true**, so a DEV-only gate
  would have mounted the dock inside every existing full-router test
  render. The MODE clause is why all 318 tests pass without editing any
  existing test file.

### Three panels, one v2 shell

`src/DevTools.tsx` (default-exported `DevTools` FC) is the whole dock:
the `TanStackDevtools` shell from the v2 `@tanstack/react-devtools`
package — `config={{ position: 'bottom-right', hideUntilHover: true }}`
— and a `plugins` array. The module mirrors the reference app's
`src/DevTools.tsx` by name and flat shape (deviation 3); its JSDoc
records both deltas — the mount site (`__root`, not `App`) and the
router shape: the reference imports a router **singleton** from its
route tree, this app builds routers via the `createAppRouter` factory,
so the dock reads the instance from context (`useRouter()`) where it
stands. The custom panel is `defaultOpen`.

```tsx
// DevTools.tsx — the plugins-array pattern exactly as upstream documents it
const router = useRouter();
return (
  <TanStackDevtools
    config={{ position: 'bottom-right', hideUntilHover: true }}
    plugins={[
      { name: 'TanStack Router', render: <TanStackRouterDevtoolsPanel router={router} /> },
      { name: 'TanStack Query', render: <ReactQueryDevtoolsPanel /> },
      { name: 'NR Routing', render: <TanStackNrRouteDevtoolsPanel />, defaultOpen: true },
    ]}
  />
);
```

The stock Router panel gets the router as an **explicit prop** —
`TanStackRouterDevtoolsPanel` accepts `router?: AnyRouter` — so it never
depends on router context leaking into the dock's own DOM island.

### The inspector: one page, two hosts

`pages/TanStackNrRouteDevtoolsPanel/index.tsx` is the custom panel, and
after the mid-ship refactor also the page HTML behind a **dev-only
`/devtools` route**. Both hosts render inside `RouterProvider`, so the
component reads the router from context like any other page — no props:

```tsx
// routes/_authenticated/devtools.tsx — thin wiring, house format
export const Route = createFileRoute('/_authenticated/devtools')({
  beforeLoad: () => {
    if (!import.meta.env.DEV) {
      // eslint-disable-next-line @typescript-eslint/only-throw-error -- TanStack Router treats a thrown notFound as navigation control flow, not an error.
      throw notFound();
    }
  },
  head: ({ match }) => pageHead('Route Devtools', match.context),
  component: TanStackNrRouteDevtoolsPanel,
});
```

The route deliberately declares **no `staticData.nav`** — the inspector
stays invisible to the registry menu (a test pins this), reachable by URL
only. Production visitors to `/devtools` get the branded not-found: the
route module ships (a small chunk with no devtools-package imports) but
its `beforeLoad` rejects before render.

### What each section shows, and which feature it inspects

| Panel section | Shows | Feature under inspection |
|---|---|---|
| Tenant & context | subdomain · tenantId · ONLINE/OFFLINE · roles · flags JSON | router-context tenant + [Feature Flags](Routing-Planned-Route-Feature-Flags) source; [Offline](Routing-Planned-Offline-PWA-Route-Gating) connectivity store (#15) |
| Detected matches | per match: routeId + status, params, validated search, loaderData, and the match's OWN `staticData` summary | the `matches` branch behind [Breadcrumbs](Routing-Planned-Breadcrumbs)/[Telemetry](Routing-Planned-Route-Telemetry) (#11/#14); validated search from [validateSearch](Routing-Planned-Validate-Search-Zod) (#7); loader data from [Route Loaders](Routing-Planned-Route-Loaders) |
| Nav registry verdicts | every nav-declaring route: ✓/✗ plus per-axis state strings | [Side-Nav Registry](Routing-Planned-Side-Nav-Registry) filter (#9) + the connectivity axis shipped with [Offline/PWA](Routing-Planned-Offline-PWA-Route-Gating) (#15) |
| Offline queue | item count; per item: method + url + queued time | [Offline/PWA](Routing-Planned-Offline-PWA-Route-Gating) `defaultQueueStore` (#15) |
| Telemetry | recent `route_change` rows: from → to, match count, `loadMs` | [Route Telemetry](Routing-Planned-Route-Telemetry) recorder transport (#14) |

Roles render on the `_admin` row, never duplicated on descendants — each
match's summary reflects the **single-declaration doctrine**, the same
shape the live menu resolves through ancestor walks.

### The verdicts builder — the anti-drift guarantee

`routes/-registryVerdicts.ts` mirrors `buildNavEntries`' filters
**exactly** by importing the registry's own helpers rather than
reimplementing them. It lives in `routes/` as a dash-prefixed
route-adjacent helper — the same non-route convention as `-nav.ts` —
and its colocated `-registryVerdicts.unit.test.ts` is codegen-invisible
twice over: the hyphen prefix and the `routeFileIgnorePattern` for
`*.unit.test.*` files.

```ts
// routes/-registryVerdicts.ts
import { hasRole } from '../auth/roles';
import { inheritFlag, requiredRoles } from '../components/layouts/useNavEntries';
import { isFeatureEnabled } from '../tenant/useFeature';
```

`requiredRoles`, `inheritFlag`, and the structural `NavSourceRoute`
interface were **exported from `useNavEntries`** for this purpose — the
anti-drift guarantee. Per axis the builder keeps the reasoning the live
projection throws away: `AxisVerdict { axis, state, pass }` with states
like `'off'`, `'denied (needs ADMIN)'`, `'offline-only'`, and `visible =
axes.every((axis) => axis.pass)`. The inspector can therefore never
disagree with the menu: same walks, same flag source, same connectivity
rule, plus the "why" on each axis.

### The recorder — the #14 transport seam, used

`telemetry/telemetryRecorder.ts` implements `TelemetryTransport` and is
simultaneously an external store: a 25-event ring (oldest evicted),
snapshot identity replaced wholesale per send (stable between sends, as
`useSyncExternalStore` requires), `subscribe`/`getSnapshot`/`clear()` for
tests. Every send also **delegates to `consoleTransport`** — the console
log never changes:

```ts
// main.tsx — the pluggable-transport seam Feature #14 shipped for exactly this
attachRouteTelemetry(router, {
  tenant: tenant.subdomain,
  transport: import.meta.env.DEV ? telemetryRecorder : consoleTransport,
});
```

DEV gets the ring; production keeps the plain console stub. One line at
attach, zero changes to `routeTelemetry.ts` itself.

### Re-render seam and guards

`RouterState` has no public subscribe — the panel re-renders by bumping a
`useReducer` tick from lifecycle events, then reads plain `router.state`
between ticks:

```tsx
// pages/TanStackNrRouteDevtoolsPanel/index.tsx
const unsubscribes = [
  router.subscribe('onLoad', bump),
  router.subscribe('onResolved', bump),
  router.subscribe('onRendered', bump),
];
```

All three, because `onResolved` fires even on headless navigations while
`onRendered` requires a mounted `RouterProvider`. Arbitrary router values
go through `safeJson` — `JSON.stringify` wrapped in try/catch with an
em-dash fallback, so the inspector can never crash the app it watches.
The dark chrome styling is inline (`CSSProperties` constants), never
leaking into app CSS.

## ⚠ Exploration Verdicts (what was already here)

1. **Every devtools package was already a devDependency — none was ever
   mounted.** `@tanstack/react-devtools` `^0.10.12` (installed 0.10.13,
   the v2 shell), `@tanstack/react-router-devtools` `^1.167.1` (installed
   1.167.2), `@tanstack/react-query-devtools` `^5.102.6` (installed
   5.104.2, modern build export) — sitting unused in `package.json`.
   Feature #16 adds **zero new packages**.
2. **The vite router-plugin no longer auto-mounts anything.** Verified:
   zero `devtools` references in `@tanstack/router-plugin` 1.168.43's
   `dist/` — the v1-era auto-inject is gone from the version this repo
   runs. Integration is explicit, and upstream's Quick Start shows
   exactly the pattern shipped here: stock panels plus custom panels in
   the `plugins` array.
3. **There is no `@tanstack/devtools-router` package.** The npm registry
   answers 404. Any plan sketching that import was describing a package
   that does not exist; the stock router integration is
   `@tanstack/react-router-devtools`' exported panel.
4. **`@tanstack/devtools-vite` deliberately not added** (deviation 2
   below).

## ⚠ Deviations from the Original Plan

1. **Post-plan addition — created, not flipped.** The original plan was
   fifteen stubs; all fifteen shipped and the series closed. The devtools
   dock was user-requested **after** that, became Feature #16, and skipped
   the stub step: this page documents shipped code directly. Everything
   about its naming is deliberate path stability — the `Routing-Planned-`
   prefix and exact filename match the eight code headers written before
   the page existed.
2. **No `@tanstack/devtools-vite`.** The Quick Start lists it as an
   optional devDependency (source injection for go-to-source and
   enhanced console piping). It rewrites the module graph in dev —
   nothing the three panels need. Recorded here as the optional future
   devDependency if source inspection is ever wanted; not installed.
3. **Reference-parity, four micro-deviations.** `src/DevTools.tsx` mirrors
   the reference app's `src/DevTools.tsx` by name and flat-module shape on
   purpose; everything else differs deliberately:

   - **Mount site** — the reference lazily mounts the dock in `App`; this
     app mounts it in `routes/__root.tsx`, because the route-tree root IS
     the app root here and BOTH root render branches (`RootRoute` and
     `NotFoundFallback`) must mount the dock to survive subtree
     replacement.
   - **Test gate** — the reference guards with `import.meta.env.DEV`
     alone; vitest sets `DEV` true, so this app adds `MODE !== 'test'`,
     which is what kept the pre-existing 304 tests rendering unchanged
     (zero edits to any existing test file).
   - **Panel variants** — the dock uses the inline `Panel` exports of
     both stock integrations instead of the reference's floating
     `TanStackRouterDevtools`/`ReactQueryDevtools` wrappers: inside the
     v2 shell the dock itself owns the floating chrome, so the panel
     exports are the right shape.
   - **`defaultOpen: true`** on the NR plugin — the reference keeps every
     plugin closed by default; ours opens the custom one so the routing
     verdicts are discoverable without tab-hunting.

## Tests (+14 → 318/318, 47 files)

| File | Tests | What it proves |
|---|---|---|
| `routes/-registryVerdicts.unit.test.ts` | 6 | Pure axis matrix through the live filter's own helpers: public unflagged route online passes all three axes (exact `AxisVerdict[]`); flag off fails ONLY the flag axis; inherited roles report `denied (needs ADMIN)`; `offlineOnly` flips verdict with connectivity (online fail, offline pass); plain routes fail offline while `offlineReady` passes; verdicts sort by declared order regardless of tree order |
| `pages/TanStackNrRouteDevtoolsPanel/index.unit.test.tsx` | 5 | The real route tree rendered at `/devtools` (RouterProvider, memory history): *renders tenant context and live connectivity* awaits the PANEL's own `Tenant & context` as the mount signal — the code-split page commits after the shell — then asserts banner, ONLINE, ADMIN, and the double `test` (subdomain === tenantId); real-tree verdicts — Users granted, Outbox `connectivity: offline-only ✗`, exactly one failing route in the tree; the matches section shows the `/devtools` branch itself (root → auth → devtools, all `success`); recorder + queue sections update live from both stores; and **no `Devtools` label appears among the verdicts** — the route stays invisible to the menu |
| `telemetry/telemetryRecorder.unit.test.ts` | 3 | Ring keeps the last 25 of 30, evicting oldest-first; snapshot identity is stable between sends, changes on send, and unsubscribe detaches; sends delegate to `console.debug('[telemetry]', …)` and `clear()` empties the ring |

## Source Files

| File | Key symbols |
|---|---|
| `DevTools.tsx` (src root, outside `routes/`) | default `DevTools` FC (the lazy mount target) — `TanStackDevtools` shell, `config` bottom-right + `hideUntilHover`, three plugins; stock Router panel fed `router` explicitly; flat name/shape parity with the reference app's module |
| `routes/-registryVerdicts.ts` | `buildRegistryVerdicts(routes, roles, tenant, isOnline)`, `NavVerdict`, `AxisVerdict` — imports `requiredRoles`/`inheritFlag`/`isFeatureEnabled`; dash prefix = non-route helper sibling of `-nav.ts` |
| `pages/TanStackNrRouteDevtoolsPanel/index.tsx` | `TanStackNrRouteDevtoolsPanel` — context router (`useRouter`), lifecycle `bump` effect, five sections, `safeJson`, `staticDataSummary`; imports the verdicts builder from `routes/-registryVerdicts` |
| `routes/_authenticated/devtools.tsx` | `/devtools` route — `pageHead('Route Devtools')`, `beforeLoad` production `notFound()` guard, no `staticData.nav` |
| `telemetry/telemetryRecorder.ts` | `telemetryRecorder` — `TelemetryTransport & { subscribe, getSnapshot, clear }`, `LIMIT = 25`, `consoleTransport` delegation |
| `routes/__root.tsx` | `ShowDevtools` gate constant; dock rendered in `RootRoute` AND `NotFoundFallback` under `Suspense` |
| `main.tsx` | transport ternary — `import.meta.env.DEV ? telemetryRecorder : consoleTransport` |
| `components/layouts/useNavEntries.ts` | gained the `requiredRoles` / `inheritFlag` / `NavSourceRoute` exports consumed by the verdicts builder (`buildNavEntries` logic unchanged) |
| `package.json` | pre-existing devDependencies only — no packages added or removed |

Eight files carry a `// Wiki:` header pointing at this page: the dock,
the verdicts builder, the inspector page, the `/devtools` route wiring,
and `telemetryRecorder.ts` — plus the three colocated tests. `__root.tsx`
and `main.tsx` document the mount and the transport ternary through
inline comments instead (the Feature #14 precedent — attach sites stay
comment-only). Keep this filename stable: a rename has to update all
eight pointers.

## Production Hygiene (verified, not asserted)

- Real `npm run build`: `tsc -b` clean, vite build clean, **zero chunks
  contain the devtools shell or stock panels** — `hideUntilHover`,
  `TanStackRouterDevtoolsPanel`, `ReactQueryDevtoolsPanel` appear nowhere
  in `dist/assets/`. The build-time `null` gate removes the module edge
  before the bundler ever sees it.
- The one devtools-named chunk (`devtools-<hash>.js`) is the **guarded
  `/devtools` route page** — the thin inspector, which imports only app
  modules (stores, verdicts, recorder) and no devtools package. In
  production its `beforeLoad` throws `notFound()` before the panel chunk
  is ever awaited — dead on arrival behind the branded fallback.
- 318/318 green across 47 files including every pre-existing test, with
  no existing test file edited; the shell-symbol audit was re-run after
  the reference-parity move (`src/devtools/` → `src/DevTools.tsx` +
  `routes/-registryVerdicts.ts`) with the same zero-hit result.
- Dev-server runtime smoke: the dock module, the inspector page, the
  `/devtools` route wiring, and `__root.tsx` all transform HTTP 200
  through Vite's import analysis — runtime resolution is proven, not
  just type-checked.

## Conventions Established

- **The dock module mirrors the reference app's `src/DevTools.tsx` by
  name and shape** — deliberate conversion parity: when nr-waste-plus
  adopts file-based routing, only the router-singleton → factory/context
  mount differs (its JSDoc records both deltas, and deviation 3 lists the
  four micro-deviations).
- **The verdicts builder shares the live filter's helpers — never
  re-implements them.** If a future filter axis lands in
  `useNavEntries` (a locale axis, a schedule window, anything), extend
  `-registryVerdicts.ts` in the SAME change; the inspector and the menu
  must remain one filter with visible reasoning.
- **Dev-only UI gates twice and lazy-imports once** — `DEV &&
  MODE !== 'test'` at the mount constant plus `lazy(() => import(...))`,
  verified by grepping the actual build output rather than trusting
  intent.
- **One page, two hosts beats two components.** The inspector is a route
  component AND a dock plugin; both hosts live inside `RouterProvider`,
  so it reads the router from context and neither host maintains a
  variant.
- **State you cannot subscribe to, you bump on lifecycle events** —
  `RouterState` exposes no `subscribe`; the seam is
  `router.subscribe('onLoad' | 'onResolved' | 'onRendered')` → tick
  reducer → plain reads. `onResolved` fires headless; `onRendered` needs
  a mounted provider.
- **Instrumentation wraps, never replaces** — the recorder delegates to
  `consoleTransport` on every send; attaching the DEV sink must not
  change what production logs or what humans already read in the
  console.
- **Inspector output is guarded chrome** — arbitrary router values pass
  through `safeJson` (the inspector must never crash the app it
  observes), styling stays inline so devtools never leaks into the
  design system.
- **Test matcher rules for this panel** — text matchers concatenate only
  DIRECT text children of one element; bold values repeat across rows, so
  assertions use `{ selector: 'b' }` with exact strings (subdomain and
  tenantId both render `test`; layout vs index route ids differ only by
  trailing slash); every match on the branch carries the resolved search,
  so use `getAllByText` for per-row values.
- **Verdict fixtures must put `nav` only on leaf routes** — declaring a
  nav entry on a parent-layout fixture produces a phantom verdict row the
  real tree can never generate.
- **Mount signal = the panel's own content, never the shell** — a
  code-split route page commits AFTER the auth shell banner; asserting
  the banner first raced the panel into a one-off suite-level flake. The
  hardened order is `await findByText('Tenant & context')`, then the
  shell/panel `getBy…` assertions.

## Related Pages

- [Side-Nav Registry](Routing-Planned-Side-Nav-Registry) — the filter this
  page's verdicts builder reuses verbatim (`requiredRoles`, `inheritFlag`,
  `isFeatureEnabled`)
- [Route-Change Telemetry](Routing-Planned-Route-Telemetry) — Feature
  #14's pluggable transport is the seam this page's recorder plugs into
- [Offline and PWA Route Gating](Routing-Planned-Offline-PWA-Route-Gating)
  — the connectivity store and queue the panel reads live
- [Head and Doc-Title Sync](Routing-Planned-Head-Doc-Title-Sync) —
  `/devtools` declares its title through the same `pageHead` helper
- [File-Based Routing](File-Based-Routing) — the route-file conventions
  the `/devtools` wiring follows (thin route, page module, exported
  component)
- [Routing Migration Guide](Routing-Migration-Guide) — the dock ports to
  converted apps as a unit: mount gate + shell + verdicts builder +
  recorder

## References

- Upstream integration pattern (plugins array with stock + custom
  panels): [TanStack Devtools — Quick Start](https://tanstack.com/devtools/latest/docs/quick-start)
- Shell API verified from the installed package — `@tanstack/react-devtools`
  0.10.13: `TanStackDevtools` accepts `config` (position, `hideUntilHover`)
  and `plugins` (`{ name, render, defaultOpen }`, render takes a React
  element)
- `@tanstack/react-router-devtools` 1.167.2: `TanStackRouterDevtoolsPanel`
  props include `router?: AnyRouter` (explicit-prop support)
- `@tanstack/react-query-devtools` (package range ^5.102.6, resolved
  5.104.2): modern build exports `ReactQueryDevtoolsPanel`
- Router-plugin 1.168.43 `dist/`: zero `devtools` references — no
  auto-mount in this version
- npm registry: `@tanstack/devtools-router` → 404 (package does not exist)
- [TanStack Router — API reference](https://tanstack.com/router/latest/docs/framework/react/api/router)
  (lifecycle event names used by the re-render seam)
