# Routing

Routing documentation baseline for mono-blocks — TanStack Router file-based routing: one convention set, two consuming apps, with `frontend_old` as the single implementation target and reference codebase. Includes the nr-waste-plus reference inventory and the migration guide.

* [Routing Overview](/development/routing/Routing-Overview.md) - One routing system, two consumers, single-target doctrine
* [File-Based Routing](/development/routing/File-Based-Routing.md) - Conventions: file naming, codegen, typed navigation, per-route APIs
* [Routing Inventory — frontend_old](/development/routing/Routing-Inventory-Frontend-Old.md) - Implementation target: guard layout, redirect storage, auth-aware 404, tenant flags
* [Routing Inventory — frontend](/development/routing/Routing-Inventory-Frontend.md) - Secondary consumer: current state only, no feature work planned
* [Routing Reference Inventory](/development/routing/Routing-Reference-Inventory.md) - nr-waste-plus feature catalog and non-compliance list
* [Routing Migration Guide](/development/routing/Routing-Migration-Guide.md) - Code-based to file-based conversion targeting frontend_old
* [Planned Features Index](/development/routing/planned/Routing-Planned-Index.md) - Feature stubs for frontend_old — RBAC, redirect hardening, route loaders, error components, head/doc-title sync, feature flags, validateSearch, catch-all 404, side-nav registry, scroll restoration, breadcrumbs, intent preloading, view transitions, route telemetry, offline/PWA route gating, and the post-plan NR route devtools dock (#16) — all fifteen planned features implemented plus one post-plan addition, none planned; one page each
