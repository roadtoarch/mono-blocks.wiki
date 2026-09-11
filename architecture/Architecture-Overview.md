---
type: Architecture
title: Architecture Overview
description: System layers, Docker Compose topology, and end-to-end request flow
last_updated: '2026-09-04'
---

# Architecture Overview

mono-blocks follows a four-layer architecture: Browser, Identity, API, and Data. Each layer runs as a separate process, connected through well-defined protocols (OIDC/OAuth2, HTTP/REST, JDBC). This page describes how the layers connect, the Docker Compose topology, and the end-to-end request flow.

## System Layers

| Layer | Component | Port | Protocol |
|-------|-----------|------|----------|
| Browser | React SPA (`frontend/`) | 5173 | HTTP (Vite dev server) |
| Identity | Keycloak 26.7.2 (`keycloak/`) | 8081 | OIDC / OAuth2 |
| API | Spring Boot 4.1 (`backend/`) | 8080 | REST over HTTP |
| Data | PostgreSQL 16 + PostGIS 3.4 | 5432 | JDBC |

```mermaid
graph LR
    Browser["Browser<br/>React SPA<br/>:5173"]
    KC["Keycloak<br/>:8081"]
    API["Spring Boot<br/>:8080"]
    DB["PostgreSQL<br/>+ PostGIS<br/>:5432"]

    Browser -- "OIDC code flow + PKCE" --> KC
    Browser -- "Bearer JWT<br/>GET /api/me" --> API
    API -- "JDBC" --> DB
    API -- "JWKS validation" --> KC
```

## Docker Compose Topology

The `docker-compose.yml` defines three services on a shared bridge network (`app-network`):

| Service | Image | Health Check | Depends On |
|---------|-------|-------------|-----------|
| `postgres` | `postgis/postgis:16-3.4` | `pg_isready` (5s interval, 10 retries) | — |
| `keycloak` | `quay.io/keycloak/keycloak:26.7.2` | — (start-dev mode) | — |
| `backend` | Custom Dockerfile (`./backend/Dockerfile`) | `curl /actuator/health` (10s interval, 5 retries) | `postgres` (healthy), `keycloak` (started) |

**Volumes:**
- `postgres_data` — persistent PostgreSQL data
- `keycloak_data` — persistent Keycloak data

**Mounts:**
- `./keycloak/import` → `/opt/keycloak/data/import` (realm auto-import)
- `./keycloak/themes` → `/opt/keycloak/themes` (per-tenant login themes)

## Request Flow: GET /api/me

The single working request demonstrates the full integration boundary:

```mermaid
sequenceDiagram
    participant B as Browser
    participant KC as Keycloak
    participant API as Spring Boot
    participant DB as PostgreSQL

    B->>KC: 1. Redirect (auth code flow + PKCE S256)
    KC-->>B: 2. ID token + Access token (JWT)
    B->>API: 3. GET /api/me<br/>Authorization: Bearer <access_token>
    API->>KC: 4. JWKS validation of JWT
    Note over API: 5. TenantFilter copies tenant_id<br/>into ThreadLocal context
    API->>DB: 6. Query (tenant-scoped)
    DB-->>API: 7. Result
    API-->>B: 8. { username, email, roles, tenant_id }
```

### Step-by-step

1. **Browser → Keycloak:** The browser redirects to Keycloak using authorization code flow with PKCE (S256 challenge method).
2. **Keycloak → Browser:** Keycloak returns an ID token and an access token. The frontend stores them in local storage and handles silent renewal.
3. **Browser → API:** The frontend sends the access token to `GET /api/me` as a Bearer token.
4. **API → Keycloak (implicit):** Spring Security validates the JWT against the Keycloak issuer's JWKS endpoint.
5. **TenantFilter:** A custom servlet filter extracts the `tenant_id` claim from the JWT and stores it in a request-scoped `ThreadLocal` context, making it available to downstream controllers and services.
6. **MeController:** Returns the authenticated user's identity and tenant context.

### Response

```json
{
  "username": "alice",
  "email": "alice@example.test",
  "roles": ["ADMIN"],
  "tenant_id": "1"
}
```

## Observability

The backend exposes unauthenticated Actuator endpoints:

| Endpoint | Purpose |
|----------|---------|
| `GET /actuator/health` | Health check (also used by Docker health check) |
| `GET /actuator/metrics` | Prometheus-compatible metrics |

## Configuration

The backend is configured through environment variables:

| Variable | Default | Description |
|----------|---------|-------------|
| `SERVER_PORT` | 8080 | API listen port |
| `KEYCLOAK_PORT` | 8081 | Keycloak port |
| `POSTGRES_HOST` | localhost | PostgreSQL host |
| `POSTGRES_PORT` | 5432 | PostgreSQL port |
| `POSTGRES_DATABASE` | appdb | Database name |
| `POSTGRES_USER` | app | Database user |
| `POSTGRES_PASSWORD` | app | Database password |
| `FRONTEND_URL` | http://localhost:5173 | Allowed CORS origin |

## What Is Not Here (Yet)

The scaffold stops at the integration boundary on purpose. The following are extension points, not hidden features:

- Domain entities and Flyway migrations
- Business routes beyond `/api/me`
- Frontend component and end-to-end tests
- Production deployment configuration
- Per-tenant data isolation enforcement beyond the JWT `tenant_id` claim

## Source References

- `docker-compose.yml` — service definitions
- `backend/` — Spring Boot API source
- `frontend/` — React SPA source
- `docs/architecture-flow.svg` — architecture flow diagram
- `docs/architecture.html` — interactive architecture diagram
