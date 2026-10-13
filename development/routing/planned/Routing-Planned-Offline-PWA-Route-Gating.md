---
type: Reference
title: Offline and PWA Route Gating
description: Implemented Feature #15 in frontend_old — connectivity store gating the pathless _offline group, queue-captured offline mutations with ordered replay, and a hand-rolled service worker plus manifest; the final stub, so all fifteen planned routing features have shipped
last_updated: '2026-10-12'
---

# Offline and PWA Route Gating

**Status: Implemented** in `frontend_old` — tsc clean, eslint clean, the
275/275 vitest suite grew to **304/304** passing (44 files; 29 new cases:
25 across eight new colocated test files, plus 4 connectivity additions in
`useNavEntries.unit.test.tsx` — and the `api-client` composition test now
pins the offline middleware's position at the head of the stack). This is
**Feature #15, the last of the fifteen planned routing stubs: the series is
complete.** This page was originally a planned stub; the filename keeps its
`Routing-Planned-` prefix because the wiki updates stubs in place (code →
test → document). All paths below are under `frontend_old/src/`.

The build is the two layers the stub promised — route gating on a
connectivity store (the connectivity axis the [Side-Nav
Registry](Routing-Planned-Side-Nav-Registry) deferred lands here) and a
hand-rolled PWA shell — plus the transport-level mutation queue the second
layer feeds.

## PWA Decision (recorded before implementation — honored)

**`vite-plugin-pwa` is obsolete and incompatible with the current Vite
version in this repo. Do not recommend or add it.** The approach agreed
while this page was still a stub — a **hand-rolled service worker and web
app manifest, no plugin** — shipped exactly as decided: a static
`public/sw.js` whose cache strategy is maintained by hand, a static
`public/manifest.json`, and one small registration module. The decision is
enforced, not just recorded: `offline/pwaAssets.unit.test.ts` reads the
worker source and fails if it ever mentions `workbox` or `vite-plugin-pwa`.

## How It Works

### 1. The connectivity store lives outside React

`offline/onlineStore.ts` is a vanilla external store: `navigator.onLine`
seeds the initial value, window `online`/`offline` events update it with
change-only notification, and `useOnlineMode()` binds React consumers
through `useSyncExternalStore` — the same semantics as the reference's
`useOfflineMode`.

```typescript
// offline/onlineStore.ts (core)
let isOnline: boolean = navigator.onLine;

const setOnline = (value: boolean): void => {
  if (isOnline === value) return;
  isOnline = value;
  for (const listener of listeners) listener();
};

window.addEventListener('online', () => {
  setOnline(true);
});
window.addEventListener('offline', () => {
  setOnline(false);
});

export const useOnlineMode = (): boolean =>
  useSyncExternalStore(onlineStore.subscribe, onlineStore.getSnapshot);
```

Module-level placement is the point: a route `beforeLoad` has no component
instance and no hook — it reads `onlineStore.getState().isOnline`
synchronously. React code subscribes; routing code reads.

### 2. The pathless `_offline` group gates pre-render

`routes/_authenticated/_offline.tsx` sits under the auth layout, so an
offline page still renders inside the shell and auth still gates it. One
const feeds both the gate and the metadata — the single-declaration doctrine
from the `_admin` layout's `REQUIRED_ROLES`:

```typescript
// routes/_authenticated/_offline.tsx
const OFFLINE_ONLY = true;

export const Route = createFileRoute('/_authenticated/_offline')({
  staticData: { offlineOnly: OFFLINE_ONLY },
  beforeLoad: () => {
    if (onlineStore.getState().isOnline) {
      // eslint-disable-next-line @typescript-eslint/only-throw-error -- TanStack Router treats a thrown Redirect as navigation control flow, not an error.
      throw redirect({ to: '/dashboard', replace: true });
    }
  },
  component: OfflineLayout, // renders <Outlet />
});
```

The redirect is `beforeLoad`, so an online visitor never mounts the
subtree — the reference's `withOfflineSupport` HOC redirects in a
`useLayoutEffect` *after* first paint and renders `null` meanwhile; this
gate is pre-render and deterministic. `replace: true` keeps browser Back
from re-entering the gated URL. The only child shipped is
`routes/_authenticated/_offline/outbox.tsx` — `/outbox`, declaring a nav
entry (label Outbox, `CloudUpload`, order 30) and a `pageHead` title. It
declares **no** `offlineOnly` of its own: the flag inherits down the parent
chain, the same way roles and the feature flag do.

### 3. The side-nav registry gains the connectivity axis

`routes/-nav.ts` augments `StaticDataRouteOption` with two booleans, and
`buildNavEntries` gains a fourth parameter, `isOnline`. The filter rule is
ported verbatim from the reference's `getMenuEntries`: online hides
`offlineOnly` entries; offline keeps only `offlineReady || offlineOnly` —
anything needing live data would fail its loader. `inheritFlag` walks the
`parentRoute` chain exactly like `requiredRoles`, and registered routes do
carry `parentRoute` after `createRouter` builds the tree (asserted against
the real `router.routesById`, not just fixtures):

```typescript
// components/layouts/useNavEntries.ts
const offlineOnly = inheritFlag(route, 'offlineOnly');
if (isOnline ? offlineOnly : !(inheritFlag(route, 'offlineReady') || offlineOnly)) {
  continue;
}
```

Net effect on the live tree: online, a flag-on ADMIN sees Dashboard +
Users; offline, the menu is exactly `['Outbox']`.

### 4. Offline mutations queue at the transport layer

`http/middlewares/offline.ts` is **first in `standardStack`**
(`http/api-client.ts`) — before auth, trace, or retry spend a token fetch
on a request that cannot leave the tab:

- online → pure pass-through (`next()`);
- offline + safe method (GET/HEAD/OPTIONS) → pass-through: reads have no
  meaningful offline answer, so they fail loudly into the route error
  components;
- offline + mutating method (POST/PUT/PATCH/DELETE) → captured into the
  `QueueStore` and short-circuited with a synthetic `202 Accepted`
  (`data: { queued: true, id }`, `meta.offlineQueued: true`).

`offline/queueStore.ts` defines the `QueueItem` — url, baseURL, method,
params, data, `queuedAt` — and **never headers**: a queued request must
not carry a stale (or any) credential into the database. The store is a
memory core with a cached snapshot (stable identity between changes, as
`useSyncExternalStore` requires); `defaultQueueStore` is IndexedDB-backed
where `indexedDB` exists (live mirror plus hydrate-once, skipped if
`mutatedBeforeHydrate` — a write that beats hydration wins over the
restore), and memory-only otherwise. Capture never rejects: if persistence
fails, the mirror stays authoritative for the tab.

`offline/replay.ts` drains the queue:

```typescript
// main.tsx — after the router is created, before render
void registerServiceWorker();
const replaySender = createFetchSender(tokenProvider);
void replayPending(defaultQueueStore, replaySender);
startReplayOnReconnect(defaultQueueStore, replaySender);
```

- `createFetchSender(tokenProvider)` sends plain `fetch` — deliberately
  **not** the api-client pipeline, because replaying through the offline
  middleware on a still-dead network would re-enqueue forever. It rebuilds
  the URL the transport would have produced and re-mints the bearer from
  the same `tokenProvider` const the OIDC wiring uses.
- `replayPending` walks capture order and removes each item on success;
  the **first failure stops the drain**, so order survives to the next
  reconnect instead of degrading into last-write-wins.
- `startReplayOnReconnect` fires only on OFFLINE → ONLINE transitions —
  the initial online state is not a transition, which is why boot calls
  `replayPending` itself (a reload while online still drains).

`pages/OfflineOutboxPage/index.tsx` is the queue view: `useSyncExternalStore`
over the store, no loader, no network — the page that proves offline capture
must itself work with zero connectivity. Its store prop is injectable so
tests pass a memory queue.

### 5. The service worker and manifest

`offline/registerServiceWorker.ts` is one failure-tolerant call: it returns
whether registration succeeded, swallows unsupported-context and rejected
registrations, and awaits nothing — the app works without the worker; only
offline shell recovery depends on it. `public/sw.js` is the hand-rolled
worker:

- **install** precaches the shell — `/`, `/index.html`, `/manifest.json`,
  `/favicon.svg`, `/icons.svg` — a partial precache must not block install,
  and `skipWaiting` makes new versions self-activating (no update prompt);
- **activate** purges every older cache;
- **fetch** ignores non-GET (mutations belong to the queue, and a
  worker-level retry would double-queue) and cross-origin requests (API
  calls hit the network plainly); navigations go network-first with a
  fallback to the cached shell — the router then boots, the connectivity
  store reports offline, and the `_offline` routes render; same-origin
  assets go network-first, caching successes as they pass (cache-fill),
  and falling back to cache when the network is gone.

`public/manifest.json` is static installable metadata (name, `start_url:
/`, `scope: /`, `display: standalone`, two SVG icons), linked from
`index.html` with `<link rel="manifest" href="/manifest.json" />`.

The secondary consumer (`frontend/`) is untouched — its typed no-op
middleware placeholder from the stub era stays; this feature ships only in
the reference codebase.

## ⚠ Doctrine: `offlineReady` marks, `offlineOnly` gates

`offlineReady` inherits the reference's semantics exactly: a **marker with
no render restriction**. It never blocks a route — it only keeps a nav
entry visible while offline, asserting that the route's shell is precached
and its data path is queue- or cache-based. `offlineOnly` is the axis that
gates (via the `_offline` layout) and filters. Today **no live route
declares `offlineReady`** — the Outbox enters the offline menu as
`offlineOnly` — so the marker ships as a documented seam exercised by the
synthetic matrix in `useNavEntries.unit.test.tsx` (ship-nothing-dead: the
filter consumes the flag as soon as a cacheable route declares it).

## ⚠ Deviations from the Stub's Target Design

1. **"Precache the offline routes' chunks" became shell fallback plus
   cache-fill.** Hand-rolled, the worker cannot know the build-hashed chunk
   filenames of the offline routes (there is no manifest injection — that
   is the plugin's job). Instead the shell is precached, navigations fall
   back to the cached `index.html`, and same-origin assets fill the cache
   as they stream past, so route chunks are warm after their first online
   visit. Recorded in the `public/sw.js` header comment.
2. **No per-tenant offline flag.** The stub never proposed one; recorded
   here as the settled non-decision. Connectivity is a browser fact, not a
   tenant feature — a `features.offline` knob would turn infrastructure
   state into tenant config, which the config-layer doctrine says is not
   its job (don't make it hard).
3. **Reference HOC redirect replaced by the `beforeLoad` redirect.**
   `withOfflineSupport` paints, then redirects from a `useLayoutEffect`
   (rendering `null` meanwhile). The shipped gate throws the redirect from
   `beforeLoad`: pre-render, deterministic, nothing flashes — and `replace:
   true` (which the stub's sketch omitted) keeps Back from bouncing into
   the gate.
4. **`theme_color` omitted from the manifest.** Tenant colors are runtime
   state (`applyTenantTheme`); hardcoding a brand hex into a static asset
   would leak one tenant's identity into every install. The seam is
   documented, not built — revisit when installs need tinted chrome.

## Tests (+29 → 304/304, 44 files)

| File | Tests | What it proves |
|---|---|---|
| `offline/onlineStore.unit.test.ts` | 3 | Starts ONLINE (jsdom reports `navigator.onLine === true`); window offline/online events flip state and notify subscribers once per change; `useOnlineMode` re-renders consumers on transitions |
| `offline/queueStore.unit.test.ts` | 2 | Snapshot identity stays stable between mutations (the `useSyncExternalStore` requirement); subscribers notify on add/remove and unsubscribe detaches |
| `offline/replay.unit.test.ts` | 5 | Drain in capture order removing each item; the first failure STOPS so order survives to the next reconnect; replay fires only on the OFFLINE → ONLINE transition; the sender rebuilds URL, query string, JSON body, and a freshly minted bearer; non-OK rejects (stopping the drain) and no token means no `Authorization` header |
| `offline/registerServiceWorker.unit.test.ts` | 3 | Registers when the API is present; reports `false` and never throws when absent; swallows a rejected registration |
| `offline/pwaAssets.unit.test.ts` | 4 | `sw.js` implements install/activate/fetch; stays plugin-free — no `workbox` or `vite-plugin-pwa` in source (the recorded decision, enforced); navigations fall back to the shell and non-GET is refused; `manifest.json` is valid installable metadata |
| `http/middlewares/offline.unit.test.ts` | 3 | Online passes straight through; offline mutating captures to the store and short-circuits with 202 + `meta.offlineQueued`; safe methods hit the network even offline (reads fail loudly) |
| `routes/_authenticated/_offline.unit.test.tsx` | 3 | Full router: online `/outbox` redirects to `/dashboard` and the Outbox never renders; offline renders the Outbox **inside the auth shell** (banner present — auth layout stays outermost); offline side-nav shows only the Outbox link |
| `pages/OfflineOutboxPage/index.unit.test.tsx` | 2 | Calm empty state with nothing queued; lists queued mutations with method and url, oldest first (injected memory store) |
| `components/layouts/useNavEntries.unit.test.tsx` | +4 (8 → 12) | Synthetic connectivity matrix: online hides ancestor `offlineOnly` entries while the pathless gate itself stays invisible; offline keeps `offlineOnly` and `offlineReady` and hides plain entries; connectivity stacks on top of the role and flag axes. Real tree: offline ADMIN labels === `['Outbox']` |
| `http/api-client.unit.test.ts` | updated | Composition test mocks the offline factory and asserts `offline` sits **before** `auth` in the stack |

## Source Files

| File | Key symbols |
|---|---|
| `offline/onlineStore.ts` | `onlineStore` (`getState`/`getSnapshot`/`subscribe`), `useOnlineMode`, change-only `setOnline`, window listeners |
| `offline/queueStore.ts` | `QueueItem` (no headers), `QueueStore`, `createMemoryQueueStore`, `createIdbQueueStore` (live mirror, hydrate-once guard), `defaultQueueStore` |
| `offline/replay.ts` | `createFetchSender` (plain fetch, re-minted bearer), `replayPending` (first-failure-stop), `startReplayOnReconnect`, `buildUrl` |
| `offline/registerServiceWorker.ts` | `registerServiceWorker` — failure-tolerant, returns success |
| `routes/_authenticated/_offline.tsx` | `OFFLINE_ONLY` single declaration; `beforeLoad` redirect; `staticData.offlineOnly`; `OfflineLayout` |
| `routes/_authenticated/_offline/outbox.tsx` | `/outbox` — nav entry (order 30) + `pageHead` title; inherits `offlineOnly`, declares nothing |
| `routes/-nav.ts` | Augmentation gains `offlineOnly?` / `offlineReady?` beside `nav`/`breadcrumb`/`roles`/`featureFlag` |
| `components/layouts/useNavEntries.ts` | `buildNavEntries` fourth param `isOnline`; `inheritFlag` parent-chain walk; `useNavEntries` feeds `useOnlineMode()` |
| `pages/OfflineOutboxPage/index.tsx` | `OfflineOutboxPage` — `useSyncExternalStore` over an injectable store, no loader |
| `http/middlewares/offline.ts` | `createOfflineMiddleware`, `MUTATING` set, synthetic 202 with `meta.offlineQueued` |
| `http/api-client.ts` | `standardStack` — `offline` first, docstring order updated |
| `public/sw.js` (outside `src/`) | `SHELL` precache list, navigation fallback, asset cache-fill, activate purge, `skipWaiting` |
| `public/manifest.json` (outside `src/`) | Static installable metadata; deliberately no `theme_color` |
| `index.html` (outside `src/`) | `<link rel="manifest" href="/manifest.json" />` |
| `main.tsx` | Shared `tokenProvider` const; boot wiring — `registerServiceWorker()`, `replayPending()`, `startReplayOnReconnect()` before render |

Sixteen files carry a `// Wiki:` header pointing at this page: the four
`offline/` modules, `_offline.tsx`, `outbox.tsx`,
`OfflineOutboxPage/index.tsx`, and `http/middlewares/offline.ts` — plus
their eight colocated tests (including `pwaAssets.unit.test.ts`, which
guards the `public/` assets). `routes/-nav.ts` and `useNavEntries.ts` keep
their [Side-Nav Registry](Routing-Planned-Side-Nav-Registry) pointers — the
registry owns the projection, this page owns the axis it gained. Keep this
filename stable: a rename has to update all sixteen pointers.

## Conventions Established

- **Connectivity is a browser fact, not React state** — the store lives
  outside the render tree; `beforeLoad` reads it synchronously via
  `getState()`, React binds via `useSyncExternalStore`, and listeners
  notify change-only.
- **One declaration per axis, inherited down the tree** — `OFFLINE_ONLY`
  feeds the gate and the metadata the way `REQUIRED_ROLES` feeds the `_admin`
  layout; children declare nothing they inherit. `offlineReady` is a marker
  that never restricts rendering.
- **The queue stores requests, never credentials** — headers are not a
  `QueueItem` field; the bearer is re-minted at replay time.
- **Replay is a plain fetch, never the pipeline** — routing replay through
  the api-client would re-enqueue on a dead network; the first failure
  stops the drain so capture order survives.
- **Offline capture is transport-level** — the middleware decides, not the
  route; safe methods pass through and fail loudly; any UI that must work
  offline reads the queue store directly instead of a loader.
- **The worker never touches writes or other origins** — non-GET and
  cross-origin requests return untouched; shell recovery is navigation
  fallback plus asset cache-fill; no plugin, no generated worker.

## Implementation Notes

- **`import.meta.url` in vitest is the DEV-SERVER URL** — the vite pipeline
  rewrites it, so reading `public/sw.js` with `new URL(..., import.meta.url)`
  + `readFileSync` throws `The URL must be of scheme file`. `pwaAssets`
  reads `process.cwd()` through a structural cast instead (this package
  ships no `@types/node`; one annotated helper absorbs the
  `no-unsafe-argument` on the `node:fs` return).
- **`renderHook` + window event dispatch needs `act()`** — `online`/`offline`
  events fire outside React's batching; without `act`, `useOnlineMode`
  consumers never see the flip.
- **Synthetic route fixtures must nest metadata under
  `parentRoute.options.staticData`** — a fixture that puts `offlineOnly` or
  `roles` on the entry itself or under the wrong key silently disables both
  inheritance walks, and the filter "passes" by never seeing the flag. When
  a connectivity assertion failed, the fixture was wrong, not the code.
- **jsdom is deterministic here**: `navigator.onLine === true` at init and
  no `indexedDB`, so the store boots ONLINE and `defaultQueueStore` falls
  back to memory — no mocking needed for either.
- **Registered routes carry `parentRoute`** — the inheritance walks are
  proven against a real `createAppRouter`'s `routesById`, not only fixtures.

## Related Pages

- [Side-Nav Registry](Routing-Planned-Side-Nav-Registry) — the deferred
  connectivity axis completes here; `inheritFlag` copies the `requiredRoles`
  walk
- [Route Feature Flags](Routing-Planned-Route-Feature-Flags) — the sibling
  `beforeLoad` axis; both filters share the registry's axes
- [RBAC Role-Based Layouts](Routing-Planned-RBAC-Layouts) — the single
  declaration doctrine this page's `OFFLINE_ONLY` follows
- [Head and Doc-Title Sync](Routing-Planned-Head-Doc-Title-Sync) — the
  `pageHead` title `/outbox` declares
- [File-Based Routing](File-Based-Routing) — pathless grouping and the
  `staticData` row the two connectivity fields extend
- [Intent-Based Preloading](Routing-Planned-Intent-Preloading) — the
  "gates run before warm fetches" rule covers this `beforeLoad` too:
  hovering the Outbox link runs the connectivity gate, so a preload never
  moves past it
- [Routing Migration Guide](Routing-Migration-Guide) §6 — porting the
  reference `withOfflineSupport` to this pattern
- [NR Route Devtools](Routing-Planned-NR-Route-Devtools) — post-plan #16
  surfaces this feature live: the inspector reads `defaultQueueStore` for
  its queue view and evaluates the connectivity axis in every verdict

## References

- Reference guard: `nr-waste-plus/frontend/src/routes/guards/withOfflineSupport.tsx`
- Reference menu filter: `getMenuEntries` in `nr-waste-plus/frontend/src/routes/routePaths.tsx`
- Service workers: [MDN Service Worker API](https://developer.mozilla.org/en-US/docs/Web/API/Service_Worker_API)
- The queue database: [MDN IndexedDB API](https://developer.mozilla.org/en-US/docs/Web/API/IndexedDB_API)
- External-store binding: [React `useSyncExternalStore`](https://react.dev/reference/react/useSyncExternalStore)
