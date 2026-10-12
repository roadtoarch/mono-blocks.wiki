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
pointers too.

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

## Planned — Framework Features

| Entry | Description |
|---|---|
| [Offline and PWA Route Gating](Routing-Planned-Offline-PWA-Route-Gating) | Connectivity sub-layout; hand-rolled service worker — `vite-plugin-pwa` is obsolete, do not use |
| [Breadcrumbs](Routing-Planned-Breadcrumbs) | Breadcrumb trail derived from route matches |
| [Intent-Based Preloading](Routing-Planned-Intent-Preloading) | `defaultPreload: 'intent'` with per-route opt-out |
| [ViewTransition Page Transitions](Routing-Planned-View-Transition-Page-Transitions) | `<ViewTransition>` animations honoring `prefers-reduced-motion` |
| [Route-Change Telemetry](Routing-Planned-Route-Telemetry) | Router subscription emitting navigation events |
