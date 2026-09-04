# mono-blocks

Welcome to the **mono-blocks** project wiki — also known as the **SPAT** (Starter Project for Architectures Toolkit). This wiki documents the project's architecture, technology choices, design system, and solution briefs.

## What Is mono-blocks?

mono-blocks is an opinionated full-stack starter for building tenant-aware web applications. It ships with the integration boundary already in place: browser → Keycloak → Spring Boot API → PostgreSQL. The domain is intentionally empty so teams can add their own entities, routes, and business rules without dismantling a demo app first.

**Current state:** One request works end-to-end — `GET /api/me` — which returns the authenticated user's identity and `tenant_id` from a validated JWT.

## Technology Stack

| Layer | Technology | Status |
|-------|-----------|--------|
| Browser | React 19.2, Vite 8, TypeScript 6, Carbon v11, TanStack (Query, Form, Router), Sass | Scaffolded |
| Identity | Keycloak 26.7.2, OIDC code flow + PKCE, `forest` realm with demo users | Running |
| API | Spring Boot 4.1, Java 21, JWT resource server, `GET /api/me` | Working |
| Data | PostgreSQL 16 + PostGIS 3.4, JPA, Flyway plumbing | Running |
| Test data | `sampler/` — YAML-driven PostgreSQL SQL generator with Faker | Available |
| Build | Docker Compose (PostgreSQL + Keycloak + backend) | Configured |

## Browse the Wiki

### Architecture and System

| Page | Description |
|------|-------------|
| [Architecture Overview](Architecture-Overview) | System layers, Docker Compose topology, request flow for `GET /api/me` |
| [Frontend Stack](Frontend-Stack) | React 19.2, Vite 8, TypeScript 6, Carbon v11, TanStack trio, Sass, React Compiler |
| [Backend Stack](Backend-Stack) | Spring Boot 4.1, Java 21, multi-tenancy approach, JWT `tenant_id` claim |
| [Data Model](Data-Model) | PostgreSQL 16, PostGIS 3.4, tenant-aware schema, sampler test data generation |
| [Identity and Auth](Identity-And-Auth) | Keycloak 26.7.2, `forest` realm, JWT claims, demo users, service-account client |

### Design System and Patterns

| Page | Description |
|------|-------------|
| [Design System](Design-System) | SPAT Multi-Tenant Design System: OKLCH tokens, typography, spacing, Carbon v11 integration, per-tenant customization |
| [Per-Tenant Branding](Per-Tenant-Branding) | Subdomain-based tenant resolution, Keycloak multi-client, dynamic OIDC, runtime CSS theming |
| [White-Label User Management](White-Label-User-Management) | Deep white-labeling (fonts, layouts, feature flags, content) + tenant-admin self-service user management via Keycloak Admin REST API |

### Development

| Page | Description |
|------|-------------|
| [Development Setup](Development-Setup) | How to run the project locally: Docker Compose, yarn commands, prerequisites, demo users |
| [Tenant Onboarding](Tenant-Onboarding) | Workflow for onboarding new tenants: discovery, visual identity generation, configuration, integration |

### Existing Documentation

- [Development](Development) — Guides, tooling references, and workflow documentation for developing against the project.
- [Decisions](Decisions) — Architecture Decision Records documenting significant design choices, their rationale, and consequences.
- [Codes](Codes) — Component, module, and service documentation with public interfaces, dependencies, and constraints.

## Repository Layout

```text
mono-blocks/
├── backend/                 # Spring Boot API and security boundary
├── frontend/                # React SPA and OIDC client
├── keycloak/
│   ├── import/              # Auto-imported realm configuration
│   └── themes/              # Per-tenant Keycloak login themes
├── sampler/                 # YAML-driven PostgreSQL data generator
├── docs/                    # Solution briefs and architecture diagrams
├── prototypes/              # Interactive HTML design system prototypes
├── docker-compose.yml       # PostgreSQL/PostGIS + Keycloak + backend
└── .env.example             # Local infrastructure defaults
```

## License

Released under the [MIT License](https://github.com/roadtoarch/mono-blocks/blob/main/LICENSE).
