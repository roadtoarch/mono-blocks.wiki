---
type: Pattern
title: White-Label User Management
description: Deep white-labeling and tenant-admin self-service user management via Keycloak Admin REST API
last_updated: '2026-09-04'
---

# White-Label User Management

This page documents the solution for extending per-tenant identity with deep white-labeling (fonts, layouts, feature flags, content) and tenant-admin self-service user management via the Keycloak Admin REST API. The solution brief is at `docs/solution-white-label-user-management.md`.

**Status:** Approved
**Amends:** [Per-Tenant Branding](Per-Tenant-Branding) — promotes two items from "Out of Scope" into this phase.

## Problem and Outcome

### Problem

The per-tenant branding phase provides color theming, logos, and per-tenant Keycloak clients. This is insufficient because:

1. **White-labeling is shallow** — tenants cannot customize fonts, navigation layout, feature visibility, or content copy. Every tenant looks structurally identical beyond colors and logo.
2. **User management is platform-only** — all user CRUD happens in the Keycloak admin console. Tenant admins have no self-service way to invite, deactivate, or re-role users within their own tenant.

### Desired Outcome

Each tenant feels like a distinct product:

- **Visual identity** extends to typography, navigation structure, feature set, and copy.
- **Tenant admins** manage their own users through an in-app interface, with tenant isolation enforced at the API layer.
- **Keycloak remains the source of truth** for user data; the backend wraps its Admin REST API.

## Scope

### In Scope

| ID | Capability | Slice |
|----|-----------|-------|
| A1 | Custom fonts per tenant (from curated list) | 2 |
| A2 | Layout variations (top-nav vs side-nav) | 5 |
| A3 | Feature flags per tenant | 4 |
| A4 | Custom content/copy per tenant | 3 |
| B1 | Tenant admin: list users in their tenant | 7 |
| B2 | Tenant admin: invite users to their tenant | 8 |
| B3 | Tenant admin: deactivate/activate users | 9 |
| B4 | Tenant admin: change user roles (ADMIN/MEMBER) | 10 |
| B5 | Backend wraps Keycloak Admin REST API | 6 |
| B6 | Tenant isolation enforced on every user operation | 6 |
| — | Application routing foundation (TanStack Router) | 1 |

### Out of Scope

- Platform admin dashboard (separate epic)
- SMTP/invite email flow (deferred until SMTP is configured)
- Token introspection / revocation on deactivation
- Multi-valued tenant membership
- Per-tenant data isolation (already handled by JWT `tenant_id` + query filters)
- Tenant self-service theme editing UI

## Architecture

```mermaid
graph TB
    subgraph Frontend["Frontend (React 19.2 + Carbon v11)"]
        TJ["tenants.json (extended)<br/>theme, typography, layout,<br/>features, content"]
        TR["TanStack Router<br/>/ → LandingPage<br/>/users → UserListPage<br/>/users/invite → InviteUserForm"]
        UF["useFeature(name)"]
        LR["LayoutRouter<br/>TopNavLayout | SideNavLayout"]
    end

    subgraph Backend["Backend (Spring Boot 4.1)"]
        UC["UserController<br/>GET /api/users<br/>POST /api/users/invite<br/>PATCH /api/users/{id}/status<br/>PATCH /api/users/{id}/roles"]
        US["UserService"]
        KAC["KeycloakAdminClient"]
        TIC["TenantIsolationCheck"]
        SC["SecurityConfig<br/>ADMIN role required"]
    end

    subgraph Keycloak["Keycloak"]
        SAC["Service-account: backend-admin<br/>Roles: view-users, manage-users, query-users"]
        AAPI["Admin REST API"]
    end

    Frontend -- "Bearer JWT" --> Backend
    Backend -- "service-account token" --> Keycloak
```

## Key Decisions

| ID | Decision | Rationale |
|----|----------|-----------|
| DEC-001 | TanStack Router for application routing | Already a project dependency; type-safe route definitions; layout routes support side-nav pattern |
| DEC-002 | Keycloak Admin REST API via Spring 6+ RestClient | No extra dependency; synchronous and simpler than WebClient |
| DEC-003 | Service-account client for backend auth to Keycloak | Audit trail; scoped permissions; no shared credentials |
| DEC-004 | Client-side feature flags only (no backend enforcement) | Low complexity; flags control UI visibility, not security |
| DEC-005 | `tenant_id` remains single-valued user attribute | Current model works; multi-tenancy adds significant complexity |
| DEC-006 | Invite creates user with UPDATE_PASSWORD (no email) | SMTP not configured; out-of-band communication is acceptable |

## Backend Endpoints

| Endpoint | Method | Purpose | Auth |
|----------|--------|---------|------|
| `/api/users` | GET | List users (tenant-scoped, paginated) | ADMIN |
| `/api/users/invite` | POST | Create Keycloak user with tenant_id attribute | ADMIN |
| `/api/users/{userId}/status` | PATCH | Enable/disable a Keycloak user | ADMIN |
| `/api/users/{userId}/roles` | PATCH | Replace realm role mappings | ADMIN |

**Pagination:** `first` and `max` query parameters (default: `first=0`, `max=20`).

**Tenant isolation:** Every endpoint verifies that the target user's `tenant_id` attribute matches the caller's JWT `tenant_id` claim. Cross-tenant access returns 403 Forbidden.

## Keycloak Integration

### Service-Account Client

| Property | Value |
|----------|-------|
| Client ID | `backend-admin` |
| Realm-management roles | `view-users`, `manage-users`, `query-users` |
| Authentication | Client credentials (service-account) |

### Admin REST API Endpoints Used

| Keycloak Endpoint | Purpose |
|-------------------|---------|
| `GET /admin/realms/forest/users?attribute:tenant_id={id}` | List tenant users |
| `POST /admin/realms/forest/users` | Create user |
| `PATCH /admin/realms/forest/users/{id}` | Update user (enable/disable) |
| `PUT /admin/realms/forest/users/{id}/role-mappings/realm` | Update role mappings |

## Personas

### Tenant Admin (Alice)

- ADMIN role in tenant 1
- Can list, invite, deactivate, and re-role users within tenant 1
- Cannot access users in other tenants (403 on cross-tenant operations)

### Regular Member (Bob)

- MEMBER role in tenant 1
- No access to user management UI (feature flag gated by ADMIN role)
- Direct API access to `/api/users` returns 403

### Platform Operator

- Manages Keycloak realm and deployment
- Does NOT manage individual tenant users
- Onboards new tenants via `tenants.json` + Keycloak client creation

## Work Slices and Effort

| Slice | Type | Expected (hrs) | Points | Confidence |
|-------|------|---------------:|-------:|-----------:|
| 1. Routing Foundation | greenfield | 8 | 3 | medium |
| 2. Custom Fonts | greenfield | 4 | 2 | high |
| 3. Custom Content | greenfield | 4 | 2 | high |
| 4. Feature Flags | greenfield | 4 | 2 | high |
| 5. Layout Variations | greenfield | 16 | 5 | medium |
| 6. KC Admin Foundation | greenfield | 20 | 8 | medium |
| 7. List Users | greenfield | 12 | 5 | medium |
| 8. Invite Users | greenfield | 8 | 3 | medium |
| 9. Deactivate Users | greenfield | 4 | 2 | high |
| 10. Change Roles | greenfield | 6 | 3 | medium |

**Total:** ~50 expected hours, ~88 high-end hours across 10 slices.

### Critical Path

```
Slice 6 (Keycloak Admin) ──→ Slice 7 (List Users) ──→ Slice 8 (Invite)
                                                   ──→ Slice 9 (Deactivate)
                                                   ──→ Slice 10 (Roles)

Slice 1 (Router) ──→ Slice 5 (Layout) ──→ Slice 7 (List Users page)

Slices 2, 3, 4 are independent and can proceed in parallel
```

### Parallel Tracks

- **Track A (White-labeling):** Slices 2, 3, 4 → Slice 5 → Slice 1
- **Track B (User management):** Slice 6 → Slice 7 → Slices 8, 9, 10

## Risks

| ID | Risk | Impact | Mitigation |
|----|------|--------|-----------|
| RISK-001 | Keycloak Admin API changes between versions | Medium | Pin Keycloak version; wrap calls in a single client class |
| RISK-002 | Service-account secret exposure | High | Use Docker secrets or environment variable injection |
| RISK-003 | Cross-tenant data leak | High | Tenant isolation in a single service-layer method; integration test per endpoint |
| RISK-004 | Deactivated user retains valid JWT until expiry | Medium | JWT TTL is 5 minutes; deactivation prevents re-auth |
| RISK-005 | Layout regression in existing top-nav tenants | Medium | Side-nav is opt-in via manifest; top-nav remains default |
| RISK-006 | Font loading delay on first visit | Low | System font fallbacks; preload critical fonts |

## Source References

- `docs/solution-white-label-user-management.md` — full solution brief with requirements, acceptance criteria, and traceability
- [Per-Tenant Branding](Per-Tenant-Branding) — base branding solution this amends
- [Design System](Design-System) — typography and layout specifications
- [Identity and Auth](Identity-And-Auth) — Keycloak integration details
