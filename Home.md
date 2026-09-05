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

- [Decisions](Decisions) — Architecture Decision Records documenting significant design choices, their rationale, and consequences. Read these first to understand why the stack is built the way it is.
- [Codes](Codes) — Component, module, and service documentation with public interfaces, dependencies, and constraints.
- [Development](Development) — Guides, tooling references, and workflow documentation for developing against the project.
- [Patterns](Patterns) — Recurring design patterns and conventions used across the mono-blocks project.

The sidebar links every main collection.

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