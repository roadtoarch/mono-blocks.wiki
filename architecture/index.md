# Architecture

System-level architecture documentation for the mono-blocks project.

* [Architecture Overview](/architecture/Architecture-Overview.md) - System layers, Docker Compose topology, request flow for `GET /api/me`
* [API Connection Layer](/architecture/API-Connection-Layer.md) - Koa-style middleware pipeline: compose, transport, auth/trace/retry/headers middlewares, ApiClient factory, Resource base class, error hierarchy, request lifecycle sequence diagram
* [Frontend Stack](/architecture/Frontend-Stack.md) - React, Vite 8, TypeScript 6, Carbon v11, TanStack Query/Form/Router/Table, Sass - and the real tracked `frontend/` project layout
* [Backend Stack](/architecture/Backend-Stack.md) - Spring Boot 4.1, Java 21, multi-tenancy approach, JWT `tenant_id` claim
* [Data Model](/architecture/Data-Model.md) - PostgreSQL 16, PostGIS 3.4, tenant-aware schema, sampler test data generation
* [Identity and Auth](/architecture/Identity-And-Auth.md) - Keycloak 26.7.2, `forest` realm, JWT claims, demo users, service-account client
* [Frontend Architecture](/architecture/frontend/index.md) - Frontend architecture: design system, multi-tenant theming, component structure
