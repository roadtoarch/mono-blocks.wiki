# Architecture / Frontend Update Log

## 2026-10-11

* **Correction**: [Routing Architecture](/architecture/frontend/Routing.md) — the auth-aware 404 no longer renders a bare "Content Not Found" div: Feature #8 (Catch-All Branded 404) wrapped the authenticated branch in the AppShell and branded it via `pages/NotFoundPage`; unknown URLs are claimed by the new `_authenticated/$.tsx` catch-all inside the shell. Both the `notFoundComponent` section and the Error Handling table updated. Note: the rest of this page remains a stale pre-Feature-#4/#5 snapshot (still claims no page-title sync, no `defaultErrorComponent`, no pending overlay) — flagged for a full refresh separately

## 2026-09-04

* **Creation**: Added [Design System Overview](/architecture/frontend/Design-System-Overview.md) — system boundary, data flow, key decisions, file inventory
* **Creation**: Added [Routing Architecture](/architecture/frontend/Routing.md) — file-based route tree, auth guard layout, post-login redirect flow

## 2026-10-09

* **Correction**: [Routing Architecture](/architecture/frontend/Routing.md) — fixed three source-drift claims: `router.tsx` is a factory with no defaults (not a singleton with pending/error defaults), the auth-aware 404 renders a bare div (not inside AppShell), the redirect helper file is `-redirectStorage.ts` (dash prefix), and `__root.tsx` performs no page-title sync. Added a pointer to the new [Routing Documentation](/development/routing/index.md) baseline
