# Architecture Update Log

## 2026-10-10

* **Update**: [API Connection Layer](/architecture/API-Connection-Layer.md) — `next()` guard contract corrected after the `compose.ts` bugfix: concurrent duplicates throw (per-invocation `inFlight` set of levels), a settled call may be re-invoked and re-runs the downstream chain (the retry middleware's contract). The old "rejects any re-entry" claim was false and had left retry broken through compose

## 2026-09-11

* **Update**: Added [API Connection Layer](/architecture/API-Connection-Layer.md) — Koa-style middleware pipeline architecture overview with sequence diagram and context data flow

## 2026-09-04

* **Creation**: Added [Architecture Overview](/architecture/Architecture-Overview.md) — system layers, Docker Compose topology, request flow
* **Creation**: Added [Frontend Stack](/architecture/Frontend-Stack.md) — React 19.2, Vite 8, TypeScript 6, Carbon v11, TanStack trio
* **Creation**: Added [Backend Stack](/architecture/Backend-Stack.md) — Spring Boot 4.1, Java 21, multi-tenancy approach
* **Creation**: Added [Data Model](/architecture/Data-Model.md) — PostgreSQL 16, PostGIS 3.4, tenant-aware schema
* **Creation**: Added [Identity and Auth](/architecture/Identity-And-Auth.md) — Keycloak 26.7.2, forest realm, JWT claims
