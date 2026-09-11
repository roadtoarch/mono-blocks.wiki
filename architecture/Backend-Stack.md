---
type: Architecture
title: Backend Stack
description: Spring Boot 4.1, Java 21, multi-tenancy approach, JWT tenant_id claim
last_updated: '2026-09-04'
---

# Backend Stack

The mono-blocks backend is a Spring Boot 4.1 application running on Java 21. It serves as the API and security boundary, validating JWTs issued by Keycloak and enforcing multi-tenancy through a `tenant_id` claim carried in every request.

## Technology Summary

| Technology | Version | Purpose |
|-----------|---------|---------|
| Java | 21 | Runtime language |
| Spring Boot | 4.1 | Application framework |
| Spring Security | (Spring Boot 4.1) | JWT resource server, security filter chain |
| JPA / Hibernate | (Spring Boot 4.1) | Object-relational mapping |
| Flyway | (Spring Boot 4.1) | Database migration plumbing |
| Maven | (via `mvnw` wrapper) | Build tool |

## Multi-Tenancy Approach

mono-blocks uses a **shared-database, shared-schema** multi-tenancy model. Every row in every tenant-scoped table carries a `tenant_id` column. The tenant is identified from the JWT `tenant_id` claim, which Keycloak injects via a protocol mapper.

### Request-Scoped Tenant Context

```mermaid
graph LR
    JWT["JWT with tenant_id claim"]
    TF["TenantFilter<br/>(Servlet Filter)"]
    TL["ThreadLocal<br/>TenantContext"]
    CTRL["Controller / Service"]

    JWT --> TF
    TF --> TL
    TL --> CTRL
```

1. The JWT arrives with a `tenant_id` claim (e.g., `"1"`).
2. `TenantFilter` extracts the claim and stores it in a request-scoped `ThreadLocal` context.
3. Controllers and services read the tenant from `TenantContext` to scope queries and enforce isolation.

### JWT Validation

Spring Security validates the JWT against the Keycloak issuer's JWKS endpoint. The `SecurityConfig` defines:

- JWT decoder with Keycloak issuer URI
- Resource server configuration
- Role-based authorization rules (e.g., `ADMIN` vs `MEMBER`)

## Working Endpoint

The only implemented endpoint is `GET /api/me`:

```http
GET /api/me
Authorization: Bearer <access_token>
```

**Response:**

```json
{
  "username": "alice",
  "email": "alice@example.test",
  "roles": ["ADMIN"],
  "tenant_id": "1"
}
```

### Implementation

- `MeController` — reads the authenticated principal from the security context
- Returns the username, email, authorities, and `tenant_id` from the validated JWT

## Observability

| Endpoint | Auth Required | Purpose |
|----------|--------------|---------|
| `GET /actuator/health` | No | Health check (used by Docker) |
| `GET /actuator/metrics` | No | Prometheus-compatible metrics |

## Build and Run

From `backend/`:

| Command | Description |
|---------|-------------|
| `./mvnw spring-boot:run` | Start the API on `http://localhost:8080` |
| `./mvnw spring-boot:run -Dspring-boot.run.profiles=dev` | Start with the `dev` profile (containerized deployment) |
| `./mvnw test` | Run tests |

## Configuration

The backend is configured through environment variables (no `application.yml` values are hardcoded):

| Variable | Default | Description |
|----------|---------|-------------|
| `SERVER_PORT` | 8080 | API listen port |
| `POSTGRES_HOST` | localhost | PostgreSQL host |
| `POSTGRES_PORT` | 5432 | PostgreSQL port |
| `POSTGRES_DATABASE` | appdb | Database name |
| `POSTGRES_USER` | app | Database user |
| `POSTGRES_PASSWORD` | app | Database password |
| `KEYCLOAK_PORT` | 8081 | Keycloak port (for JWKS resolution) |
| `KEYCLOAK_ADMIN_CLIENT_SECRET` | changeme | Service-account client secret |
| `FRONTEND_URL` | http://localhost:5173 | Allowed CORS origin |

## What Is Not Here (Yet)

- Domain entities and business tables
- Flyway migration scripts (plumbing is present, no migrations written)
- Endpoints beyond `GET /api/me`
- Tenant-scoped query filters on domain data
- User management endpoints (planned — see [White-Label User Management](White-Label-User-Management))

## Source References

- `backend/` — Spring Boot source code
- `docker-compose.yml` — backend service definition
- `docs/solution-white-label-user-management.md` — planned user management endpoints
- [Identity and Auth](Identity-And-Auth) — Keycloak integration details
