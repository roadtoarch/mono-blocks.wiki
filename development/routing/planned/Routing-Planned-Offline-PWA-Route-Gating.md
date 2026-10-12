---
type: Planned
title: Planned — Offline and PWA Route Gating
description: Planned routing feature for frontend_old — connectivity-aware route gating, hand-rolled service worker and manifest (vite-plugin-pwa is obsolete — do not use)
last_updated: '2026-10-10'
---

# Planned: Offline and PWA Route Gating

**Status: Planned.** Implementation target: `frontend_old` — the single
reference codebase for all routing features
([doctrine](Routing-Overview)). Update this page in place when implemented.

## PWA Decision (recorded)

**`vite-plugin-pwa` is obsolete and incompatible with the current Vite
version in this repo. Do not recommend or add it.** The agreed approach is a
**hand-rolled service worker and web app manifest — no plugin.** The service
worker is a static file (e.g. `frontend_old/public/sw.js`) registered once in
`main.tsx`; cache strategy and precache lists are maintained by hand or by a
small build script.

## Current State

- No service worker, no manifest, no connectivity store in `frontend_old/`;
  no offline middleware in its `src/http/` pipeline (verified by grep).
- The secondary consumer ships a typed no-op placeholder
  (`frontend/src/http/middlewares/offline.ts`) — a useful shape reference for
  the request-queueing half, not the target.
- Reference: `withOfflineSupport`
  (`nr-waste-plus/frontend/src/routes/guards/withOfflineSupport.tsx`) —
  `offlineOnly` routes redirect online users via `useLayoutEffect`;
  `offlineReady` is a marker with no render restriction. Its side nav filters
  entries by connectivity (`getMenuEntries(isOnline, roles)`).

## Target Design

Two layers, both in `frontend_old`:

1. **Route gating** — a pathless sub-layout under the auth layout:

   ```typescript
   // frontend_old/src/routes/_authenticated/_offline.tsx
   export const Route = createFileRoute('/_authenticated/_offline')({
     beforeLoad: () => {
       if (onlineStore.getState().isOnline) throw redirect({ to: '/dashboard' });
     },
     component: () => <Outlet />,
   });
   ```

   Connectivity comes from a small store backed by `navigator.onLine` plus
   `online`/`offline` window events (same shape as the reference's
   `useOfflineMode`). Note the auth layout stays outermost — an offline page
   still renders inside the shell, and auth still gates it.

2. **PWA shell** — hand-rolled `public/sw.js` (precache app shell + the
   offline routes' chunks) and `public/manifest.json`; registration in
   `main.tsx` after mount. The API layer gets a matching offline middleware
   (queue mutating calls in IndexedDB, replay on reconnect) in the existing
   `src/http/middlewares/` pipeline.

## How To Add

1. Build the connectivity store + `useOnlineMode` hook (tenant-agnostic).
2. Add `_authenticated/_offline.tsx`; nest offline-only pages under it.
3. Expose `staticData.offlineReady` / `offlineOnly` for the
   [side-nav registry](Routing-Planned-Side-Nav-Registry) so the menu filters
   by connectivity like the reference.
4. Author `public/sw.js` + `manifest.json`; register in `main.tsx`; precache
   the offline routes' chunks. Do **not** add `vite-plugin-pwa`.
5. Implement the offline middleware in `frontend_old/src/http/middlewares/`;
   keep it transport-level, not route-level.
6. Unit tests: online user hitting an `_offline` route is redirected;
   offline user renders it; middleware passes through when online.

## References

- Reference guard: `nr-waste-plus/frontend/src/routes/guards/withOfflineSupport.tsx`
- Reference menu filtering: `getMenuEntries` in `nr-waste-plus/frontend/src/routes/routePaths.tsx`
- Layout to nest under: `frontend_old/src/routes/_authenticated.tsx`
- Middleware pipeline: `frontend_old/src/http/`
- Migration step: [Routing Migration Guide](Routing-Migration-Guide) §6
