# Routing / Planned

Routing feature stubs for `frontend_old`, the single reference codebase. Implemented features are updated in place — the status line on each page is the truth; filenames keep their `Routing-Planned-` prefix.

## Implemented

* [RBAC Role-Based Layouts](/development/routing/planned/Routing-Planned-RBAC-Layouts.md) - Claim-extraction seam, useRoles, pathless _admin layout, /unauthorized page — shipped and tested
* [Redirect Hardening](/development/routing/planned/Routing-Planned-Redirect-Hardening.md) - Search-param persistence across login; path-only open-redirect guard — shipped and tested
* [Route Loaders and Pending States](/development/routing/planned/Routing-Planned-Route-Loaders.md) - QueryClient on router context, query() loaders with 401 redirect, global pending overlay — shipped and tested
* [Per-Route errorComponent](/development/routing/planned/Routing-Planned-Route-Error-Component.md) - GlobalErrorPage default + users inline override, shared message ladder — shipped and tested
* [Head and Doc-Title Sync](/development/routing/planned/Routing-Planned-Head-Doc-Title-Sync.md) - Per-route head: via match.context, HeadContent materialisation, tenant-aware root title — shipped and tested
* [Route Feature Flags](/development/routing/planned/Routing-Planned-Route-Feature-Flags.md) - Fail-closed beforeLoad gate on the users section layout; FEATURES constants; Outlet/layout-index bugfix — shipped and tested
* [validateSearch with Zod](/development/routing/planned/Routing-Planned-Validate-Search-Zod.md) - Standard Schema zod (no adapter), loaderDeps/deps loader seam, headless URL tests — shipped and tested
* [Catch-All Branded 404](/development/routing/planned/Routing-Planned-Catch-All-404.md) - In-shell $.tsx catch-all + AppShell-supplying root fallback; one branded NotFoundPage — shipped and tested
* [Side-Nav Registry](/development/routing/planned/Routing-Planned-Side-Nav-Registry.md) - staticData nav metadata projected from router.routesById; inherited roles + fail-closed flag filter — shipped and tested
* [Scroll Restoration](/development/routing/planned/Routing-Planned-Scroll-Restoration.md) - Router option (v1.170 — component deprecated); fresh navigations start at the top, Back restores the offset — shipped and tested
* [Breadcrumbs](/development/routing/planned/Routing-Planned-Breadcrumbs.md) - matches-derived trail from staticData.breadcrumb; Carbon nesting without nested anchors, single-crumb hiding — shipped and tested
* [Intent-Based Preloading](/development/routing/planned/Routing-Planned-Intent-Preloading.md) - defaultPreload intent + 30s reuse window; loader warmed on hover, clicked navigation resolves from the query cache — shipped and tested
* [ViewTransition Page Transitions](/development/routing/planned/Routing-Planned-View-Transition-Page-Transitions.md) - defaultViewTransition router option with a types decision function; two-layer reduced-motion, auth-handoff opt-out — shipped and tested
* [Route-Change Telemetry](/development/routing/planned/Routing-Planned-Route-Telemetry.md) - Typed lifecycle events with keyed onBeforeNavigate→onRendered timing; one event per settled href, pathnames-only payload — shipped and tested
* [Offline and PWA Route Gating](/development/routing/planned/Routing-Planned-Offline-PWA-Route-Gating.md) - Connectivity store + pathless _offline gate; transport-level mutation queue with ordered replay; hand-rolled sw.js + manifest (vite-plugin-pwa stays forbidden) — shipped and tested
* [NR Route Devtools](/development/routing/planned/Routing-Planned-NR-Route-Devtools.md) - DEV-only TanStack Devtools dock — stock Router/Query panels + custom NR inspector (registry verdicts, matches, queue, telemetry ring) + dev-only /devtools route; post-plan feature #16, created directly (no stub) — shipped and tested

## Planned — Framework Features

All fifteen planned features have shipped, plus one post-plan feature (#16, NR Route Devtools) that skipped the stub step — nothing is planned. New stubs land here in this bullet format.
