# Patterns Update Log

## 2026-10-10

* **Correction**: [Middleware Authoring Guide](/patterns/Middleware-Authoring-Guide.md) — `next()` guard doctrine rewritten after the shipped `compose.ts` bugfix: the old monotonic `i <= index` guard rejected **any** second call, which broke retry through compose entirely (retry never worked end-to-end — its unit tests mocked `next` in isolation; a runtime `next() called multiple times` was hit after login). New contract: a concurrent duplicate `next()` still throws, while sequential re-entry (await the first call to settle — success or failure — then call again) is allowed and re-runs the downstream chain; that is the retry middleware's contract. Anti-pattern section reframed (double-`next()` after a successful pass silently duplicates the request and returns the stale response; the legal retry shape and the still-illegal concurrent case added), the guard section now quotes the shipped `inFlight` Set implementation with both halves of the contract and the racing-responses rationale, error-handling and detection notes updated; `last_updated` bumped
* **Correction**: [API Connection Layer](/patterns/API-Connection-Layer.md) — guard description updated to the concurrent-duplicates-throw / sequential-re-entry-reruns contract

## 2026-09-15

* **Creation**: Added [Container-Aware Responsive Layout](/patterns/Container-Aware-Responsive-Layout.md) — ResizeObserver-driven container breakpoints for React render switching

## 2026-09-11

* **Update**: Added [Middleware Authoring Guide](/patterns/Middleware-Authoring-Guide.md) — pattern for writing custom middlewares in the API Connection Layer pipeline
* **Update**: Added [Resource Pattern Guide](/patterns/Resource-Pattern-Guide.md) — pattern for creating typed Resource classes and wiring TanStack Query hooks
* **Creation**: Added [New API Entry Guide](/patterns/New-API-Entry-Guide.md) — step-by-step guide for wiring new backend entities into the frontend

## 2026-09-04

* **Creation**: Added [Design System](/patterns/Design-System.md) — SPAT Multi-Tenant Design System with OKLCH tokens and Carbon v11
* **Creation**: Added [Per-Tenant Branding](/patterns/Per-Tenant-Branding.md) — subdomain-based tenant resolution, Keycloak multi-client
* **Creation**: Added [White-Label User Management](/patterns/White-Label-User-Management.md) — deep white-labeling and tenant-admin self-service
* **Creation**: Added [OKLCH Token System](/patterns/OKLCH-Token-System.md) — perceptually uniform color space with Carbon v11 mapping
* **Creation**: Added [Per-Tenant Theming](/patterns/Per-Tenant-Theming.md) — subdomain-based tenant resolution and runtime CSS theming
