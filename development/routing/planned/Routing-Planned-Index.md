---
type: Index
title: Routing — Planned Features
description: Index of routing feature stubs for frontend_old — implemented features are recorded here in place, the rest are planned
last_updated: '2026-10-12'
---

# Routing — Planned Features

Every page below tracks one routing feature in `frontend_old`, the single
reference codebase ([doctrine](Routing-Overview)). Planned stubs hold the
current state, target design, and implementation steps. The delivery cadence
is code the feature → test it → **update the stub in place** (flip the status
to *Implemented* and cite the shipped files) → next feature. Pages keep their
`Routing-Planned-` filename after graduation; the status line is the truth.
Implemented pages end with a **Source Files** table (file → key symbols),
and every shipped file carries a `// Wiki:` header pointing back at its page
— so page filenames must stay stable, and a rename has to update those code
pointers too. A feature that arrives **after** the planned series closes —
#16, the devtools dock — skips the stub step: the code ships first and its
page is created directly as a Reference, under the same `Routing-Planned-`
prefix for path stability with its code pointers.

## Implemented

| Entry | Description |
|---|---|
| [RBAC Role-Based Layouts](Routing-Planned-RBAC-Layouts) | Claim-extraction seam, `useRoles`, pathless `_admin` layout, `/unauthorized` page — shipped and tested |
| [Redirect Hardening](Routing-Planned-Redirect-Hardening) | Search-param persistence across login; path-only open-redirect guard — shipped and tested |
| [Route Loaders and Pending States](Routing-Planned-Route-Loaders) | QueryClient on router context, `query()` loaders with 401 redirect, global pending overlay — shipped and tested |
| [Per-Route errorComponent](Routing-Planned-Route-Error-Component) | `GlobalErrorPage` default + users inline override, shared message ladder — shipped and tested |
| [Head and Doc-Title Sync](Routing-Planned-Head-Doc-Title-Sync) | Per-route `head:` via `match.context`, `<HeadContent />` materialisation, tenant-aware root title — shipped and tested |
| [Route Feature Flags](Routing-Planned-Route-Feature-Flags) | Fail-closed `beforeLoad` gate on the users section layout; `FEATURES` constants; Outlet/layout-index bugfix — shipped and tested |
| [validateSearch with Zod](Routing-Planned-Validate-Search-Zod) | Standard Schema zod (no adapter), `loaderDeps`/`deps` loader seam, headless URL tests — shipped and tested |
| [Catch-All Branded 404](Routing-Planned-Catch-All-404) | In-shell `$.tsx` catch-all + AppShell-supplying root fallback; one branded `NotFoundPage` — shipped and tested |
| [Side-Nav Registry](Routing-Planned-Side-Nav-Registry) | `staticData` nav metadata projected from `router.routesById`; inherited roles + fail-closed flag filter — shipped and tested |
| [Scroll Restoration](Routing-Planned-Scroll-Restoration) | Router option (v1.170 — component deprecated); fresh navigations start at the top, Back restores the offset — shipped and tested |
| [Breadcrumbs](Routing-Planned-Breadcrumbs) | `matches`-derived trail from `staticData.breadcrumb`; Carbon nesting without nested anchors, single-crumb hiding — shipped and tested |
| [Intent-Based Preloading](Routing-Planned-Intent-Preloading) | `defaultPreload: 'intent'` + 30s reuse window; loader warmed on hover, clicked navigation resolves from the query cache — shipped and tested |
| [ViewTransition Page Transitions](Routing-Planned-View-Transition-Page-Transitions) | `defaultViewTransition` router option with a `types` decision function; two-layer reduced-motion, auth-handoff opt-out — shipped and tested |
| [Route-Change Telemetry](Routing-Planned-Route-Telemetry) | Typed lifecycle events with keyed `onBeforeNavigate`→`onRendered` timing; one event per settled href, pathnames-only payload — shipped and tested |
| [Offline and PWA Route Gating](Routing-Planned-Offline-PWA-Route-Gating) | Connectivity store + pathless `_offline` gate; transport-level mutation queue with ordered replay; hand-rolled `sw.js` + manifest — `vite-plugin-pwa` remains forbidden — shipped and tested |
| [NR Route Devtools](Routing-Planned-NR-Route-Devtools) | DEV-only TanStack Devtools dock — stock Router/Query panels + custom NR inspector (registry verdicts, matches, queue, telemetry ring) and the dev-only `/devtools` route — **post-plan #16**, created directly (no stub) — shipped and tested |

## Planned — Framework Features

All fifteen planned features have shipped — the series is complete — and
one post-plan feature (#16, [NR Route Devtools](Routing-Planned-NR-Route-Devtools))
shipped on top of it, documented directly instead of flipped from a stub.
Nothing is planned. New stubs land here in this row format:

| Entry | Description |
|---|---|
