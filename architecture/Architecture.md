# Architecture

System-level architecture documentation for the mono-blocks project. Covers design boundaries, data flow, and key architectural decisions.

| Entry | Description |
|---|---|
| [Architecture Overview](Architecture-Overview) | System layers, Docker Compose topology, request flow for `GET /api/me` |
| [API Connection Layer](API-Connection-Layer) | Koa-style middleware pipeline: compose, transport, auth/trace/retry/headers middlewares, ApiClient factory, Resource base class, error hierarchy |
| [Frontend Stack](Frontend-Stack) | React 19.2, Vite 8, TypeScript 6, Carbon v11, TanStack trio, Sass, React Compiler |
| [Backend Stack](Backend-Stack) | Spring Boot 4.1, Java 21, multi-tenancy approach, JWT `tenant_id` claim |
| [Data Model](Data-Model) | PostgreSQL 16, PostGIS 3.4, tenant-aware schema, sampler test data generation |
| [Identity and Auth](Identity-And-Auth) | Keycloak 26.7.2, `forest` realm, JWT claims, demo users, service-account client |
| [Frontend Architecture](Frontend-Architecture) | Frontend architecture: design system, multi-tenant theming, component structure |
