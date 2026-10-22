# Architecture / Frontend Update Log

## 2026-10-21

* **Correction**: [Design System Overview](/architecture/frontend/Design-System-Overview.md) — file inventory and system-boundary counts corrected against disk: `frontend/src/styles/tokens.scss` is 624 lines, not 332; the runtime theming half of the system ships in the `frontend_old` app, so `applyTheme.ts` is `frontend_old/src/tenant/applyTheme.ts` (110 lines) and sets 10 Carbon `--cds-*` tokens, not 9 — the tenth, `--cds-link-primary-hover`, was missing from the list; the `ThemeToggle` component is `frontend_old/src/components/ThemeToggle/index.tsx` (92 lines), not `frontend/src/components/ThemeToggle.tsx`; the tenant manifest is `frontend_old/public/tenants.json` (114 lines), not `frontend/public/tenants.json` (57 lines). The Component Integration paragraphs now name `frontend_old/src/components/layouts/TopNavLayout.tsx`, `frontend_old/src/components/layouts/SideNavLayout.tsx`, `frontend_old/src/main.tsx`, and `frontend_old/index.html`. A "Where the code lives" note was added at the top of the page, recording that the tracked `frontend/` app has no `tenant/` directory and no `ThemeToggle` component and instead carries a Carbon theme/skin store at `frontend/src/stores/theme.ts` exposed through `frontend/src/hooks/useTheme/`, with `tokens.scss` the one file the two apps share. The "Interactive Prototype" section was retitled "(Removed)" and now states that the whole `prototypes/` tree was deleted in commit `56adb7a` ("chore: remove prototype explorations"), that the open command no longer resolves, and how to recover the file from history with `git show 56adb7a^:prototypes/design-system-prototype.html`; the bullet that named the prototype's path was reworded to "Was located at" so it reads as a recovery target rather than a live file
* **Update**: [Routing Architecture](/architecture/frontend/Routing.md) — a "See Also" section added pointing at the two new routing pattern pages, [Router Pattern Guide](/patterns/Router-Pattern-Guide.md) and [Typed Query-String URLs](/patterns/Typed-Query-String-URLs.md), alongside the [Routing Documentation](/development/routing/Routing-Index.md) baseline that supersedes this snapshot; `last_updated` bumped

## 2026-10-11

* **Correction**: [Routing Architecture](/architecture/frontend/Routing.md) — the auth-aware 404 no longer renders a bare "Content Not Found" div: Feature #8 (Catch-All Branded 404) wrapped the authenticated branch in the AppShell and branded it via `pages/NotFoundPage`; unknown URLs are claimed by the new `_authenticated/$.tsx` catch-all inside the shell. Both the `notFoundComponent` section and the Error Handling table updated. Note: the rest of this page remains a stale pre-Feature-#4/#5 snapshot (still claims no page-title sync, no `defaultErrorComponent`, no pending overlay) — flagged for a full refresh separately

## 2026-09-04

* **Creation**: Added [Design System Overview](/architecture/frontend/Design-System-Overview.md) — system boundary, data flow, key decisions, file inventory
* **Creation**: Added [Routing Architecture](/architecture/frontend/Routing.md) — file-based route tree, auth guard layout, post-login redirect flow

## 2026-10-09

* **Correction**: [Routing Architecture](/architecture/frontend/Routing.md) — fixed three source-drift claims: `router.tsx` is a factory with no defaults (not a singleton with pending/error defaults), the auth-aware 404 renders a bare div (not inside AppShell), the redirect helper file is `-redirectStorage.ts` (dash prefix), and `__root.tsx` performs no page-title sync. Added a pointer to the new [Routing Documentation](/development/routing/index.md) baseline
