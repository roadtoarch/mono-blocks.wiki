---
type: Architecture
title: Identity and Auth
description: Keycloak 26.7.2, forest realm, JWT claims, demo users, service-account client
last_updated: '2026-09-04'
---

# Identity and Auth

mono-blocks uses Keycloak 26.7.2 as its identity provider. Keycloak runs in a Docker container, auto-imports a `forest` realm from `keycloak/import/`, and issues JWTs with a `tenant_id` custom claim. The backend validates these JWTs as a Spring Security resource server.

## Keycloak Setup

| Property | Value |
|----------|-------|
| Version | 26.7.2 |
| Image | `quay.io/keycloak/keycloak:26.7.2` |
| Mode | `start-dev --import-realm` |
| Admin console | `http://localhost:8081` |
| Admin credentials | `admin` / `admin` |
| Realm | `forest` |
| Realm import | `keycloak/import/` (auto-imported on startup) |
| Themes | `keycloak/themes/` (mounted into container) |

### Docker Compose Configuration

| Property | Value |
|----------|-------|
| Container name | `mono-blocks-keycloak` |
| Port mapping | `8081:8080` |
| Volumes | `keycloak_data`, `./keycloak/import`, `./keycloak/themes` |
| JVM workaround | `-XX:TieredStopAtLevel=1` (Apple Silicon Docker SIGSEGV fix) |
| Admin bootstrap | `KC_BOOTSTRAP_ADMIN_USERNAME` / `KC_BOOTSTRAP_ADMIN_PASSWORD` |

## Realm: forest

The `forest` realm is imported automatically from `keycloak/import/` when Keycloak starts.

### Current Client

| Property | Value |
|----------|-------|
| Client ID | `frontend-app` |
| Name | Forest Resource Assessment |
| Redirect URIs | `http://localhost:5173/*` |
| Web Origins | `http://localhost:5173` |

### Planned Multi-Client Setup

The [Per-Tenant Branding](Per-Tenant-Branding) solution brief proposes one client per tenant:

| Client ID | Tenant | Redirect URIs | Login Theme |
|-----------|--------|---------------|-------------|
| `frontend-acme` | ACME Corp | `http://acme.localhost:5173/*` | `acme` |
| `frontend-northpac` | NorthPac Resources | `http://northpac.localhost:5173/*` | `northpac` |

### Service-Account Client (Planned)

For the [White-Label User Management](White-Label-User-Management) solution, a service-account client authenticates the backend to the Keycloak Admin REST API:

| Property | Value |
|----------|-------|
| Client ID | `backend-admin` |
| Realm-management roles | `view-users`, `manage-users`, `query-users` |
| Secret | `KEYCLOAK_ADMIN_CLIENT_SECRET` (env variable) |

## Demo Users

The imported realm includes three demo users. All use the temporary password `changeme` (replace before any real use).

| Username | Password | Role | `tenant_id` |
|----------|----------|------|------------:|
| `alice` | `changeme` | `ADMIN` | `1` |
| `bob` | `changeme` | `MEMBER` | `1` |
| `carol` | `changeme` | `MEMBER` | `2` |

### Tenant Assignment

- **alice** and **bob** belong to tenant 1 (same tenant — alice can manage bob)
- **carol** belongs to tenant 2 (isolated from tenant 1)
- The `tenant_id` is stored as a custom user attribute in Keycloak

## JWT Claims

The access token issued by Keycloak includes these claims:

| Claim | Source | Example |
|-------|--------|---------|
| `sub` | Keycloak user ID | UUID |
| `preferred_username` | Username | `alice` |
| `email` | User email | `alice@example.test` |
| `realm_access.roles` | Realm role mappings | `["ADMIN"]` or `["MEMBER"]` |
| `tenant_id` | Custom attribute / protocol mapper | `"1"` |

### tenant_id Claim Injection

Currently, `tenant_id` is carried as a custom user attribute. The [Per-Tenant Branding](Per-Tenant-Branding) solution proposes switching to a hardcoded claim per Keycloak client via an `oidc-hardcoded-claim-mapper` protocol mapper. This ensures the client (not the user attribute) determines the `tenant_id` in the token.

## OIDC Authentication Flow

The frontend uses authorization code flow with PKCE (S256):

```mermaid
sequenceDiagram
    participant B as Browser
    participant KC as Keycloak
    participant API as Spring Boot

    B->>KC: 1. Authorization request (code + PKCE challenge)
    KC-->>B: 2. Authorization code
    B->>KC: 3. Token request (code + PKCE verifier)
    KC-->>B: 4. ID token + Access token (JWT)
    B->>API: 5. GET /api/me (Bearer access token)
    API->>KC: 6. JWKS validation (implicit)
    API-->>B: 7. Response (user info + tenant_id)
```

### Frontend OIDC Configuration

| Property | Value |
|----------|-------|
| Authority | `${KEYCLOAK_URL}/realms/forest` |
| Client ID | `frontend-app` (currently static; planned: per-tenant) |
| Redirect URI | `http://localhost:5173` (currently static; planned: `window.location.origin`) |
| Token storage | Local storage |
| Token renewal | Silent renewal |
| Environment variables | `VITE_KEYCLOAK_URL` (from `frontend/.env`, validated by Zod) |

## Backend JWT Validation

Spring Security validates the JWT as a resource server:

1. **JWKS endpoint** — Spring Security fetches Keycloak's public keys to verify the JWT signature.
2. **Issuer validation** — The JWT issuer must match the configured Keycloak issuer URI.
3. **TenantFilter** — Extracts `tenant_id` from the JWT and stores it in a request-scoped `ThreadLocal`.
4. **Role-based authorization** — Controllers check `ADMIN` / `MEMBER` roles from the JWT.

## Keycloak Login Themes

Per-tenant login themes are stored under `keycloak/themes/<tenant>/` and mounted into the Keycloak container. Each theme includes:

- `theme.properties` — theme descriptor (parent, styles)
- `login/login.ftl` — FreeMarker template override (logo, header)
- `login/resources/css/login.css` — tenant-specific colors
- `login/resources/img/logo.svg` — tenant logo

See [Per-Tenant Branding](Per-Tenant-Branding) Phase 2 for the full theme structure.

## Security Notes

- **Replace demo credentials** before any non-local use. The default password `changeme` and admin credentials `admin/admin` are for development only.
- **JWT TTL** — Access tokens have a short TTL (5 minutes configured). Deactivated users retain their current JWT until expiry but cannot re-authenticate.
- **CORS** — The backend restricts CORS to `FRONTEND_URL` (default: `http://localhost:5173`).

## Source References

- `keycloak/import/` — realm configuration (auto-imported)
- `keycloak/themes/` — per-tenant login themes
- `docker-compose.yml` — Keycloak service definition
- `.env.example` — Keycloak connection defaults
- [Architecture Overview](Architecture-Overview) — OIDC flow in context
- [Per-Tenant Branding](Per-Tenant-Branding) — multi-client and theme setup
- [White-Label User Management](White-Label-User-Management) — service-account client
