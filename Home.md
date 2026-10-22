---
type: Index
title: mono-blocks
description: Landing page for the mono-blocks (SPAT) project wiki — what the project is, the technology stack, and the main documentation collections
last_updated: '2026-10-21'
---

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
| Test data | `backend/src/main/resources/db/seed/demo_scenario.sql` — fictional business-scenario seed for the generic core | Available |
| Build | Docker Compose (PostgreSQL + Keycloak + backend) | Configured |

## Browse the Wiki

- [Architecture](Architecture) — System-level architecture documentation for the mono-blocks project.
- [Codes](Codes) — Component, module, and service documentation with public interfaces, dependencies, and constraints.
- [Patterns](Patterns) — Recurring design patterns and conventions used across the mono-blocks project.
- [Decisions](Decisions) — Architecture Decision Records documenting significant design choices, their rationale, and consequences. Read these first to understand why the stack is built the way it is.
- [Development](Development) — Guides, tooling references, and workflow documentation for developing against the project.
- [KB](KnowledgeBaseIndex) — Fix guides and implementation notes organized by domain, covering backend, frontend, and Cypress testing.
- [Wiki Conventions](Wiki-Conventions) — How to name a page, how to link to one, and how to register a new one, so pages cannot collide.

The sidebar links every main collection.

## Repository Layout

```text
mono-blocks/
├── backend/                 # Spring Boot API and security boundary
│   └── src/main/resources/db/  # Flyway migrations and the demo seed scenario
├── frontend/                # React SPA — generic entities API client
├── keycloak/
│   ├── import/              # Auto-imported realm configuration
│   └── themes/              # Per-tenant Keycloak login themes
├── docs/                    # Solution briefs and architecture diagrams
├── DESIGN.md                # Design system specification
├── docker-compose.yml       # PostgreSQL/PostGIS + Keycloak + backend
└── .env.example             # Local infrastructure defaults
```

## License

Released under the [MIT License](https://github.com/roadtoarch/mono-blocks/blob/main/LICENSE).
