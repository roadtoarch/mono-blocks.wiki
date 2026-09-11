---
type: Reference
title: Keycloak Admin CLI
description: Python CLI for managing tenants, roles, and users in the Keycloak forest realm
last_updated: '2026-09-04'
---

# Keycloak Admin CLI (kc-admin)

Python CLI script that manages tenants, roles, and users in the Keycloak `forest`
realm. Uses PEP 723 inline script metadata with `uv run`, httpx for HTTP calls, and
typer for subcommand dispatch.

## Rationale

- Manages multi-tenant Keycloak configuration as code
- Automates tenant provisioning: client creation with login themes, `tenant_id`
  protocol mappers, and PKCE
- Creates realm roles and users with correct `tenant_id` attributes
- Dependencies (httpx, typer) are resolved by uv at runtime from the inline
  `# /// script` block

## Inputs and Interfaces

| Concern | Detail |
|---|---|
| Runtime | Python 3.12+ via `uv run --script` (PEP 723) |
| HTTP client | httpx (auto-installed by uv from inline metadata) |
| Authentication | `backend-admin` service account, `client_credentials` grant |
| Timeout | 30 seconds per httpx.Client |

### Environment Variables

| Variable | Default | Purpose |
|---|---|---|
| `KEYCLOAK_URL` | `http://localhost:8081` | Keycloak base URL |
| `KEYCLOAK_REALM` | `forest` | Target realm name |
| `KEYCLOAK_ADMIN_CLI_ID` | `backend-admin` | Admin client ID for token requests |
| `KEYCLOAK_ADMIN_CLI_SECRET` | `changeme` | Admin client secret |

All defaults match the `docker-compose.yml` configuration.

## Subcommands

### create-tenant

Creates a new Keycloak client representing a tenant. Mirrors the structure of
existing `acme-app` and `northpac-app` clients in the realm export.

**Arguments:**

| Flag | Required | Description |
|---|---|---|
| `--tenant-id` | Yes | Numeric tenant identifier (stored as user attribute) |
| `--slug` | Yes | Short slug for client ID suffix (`acme2` produces `acme2-app`) |
| `--name` | Yes | Human-readable display name shown in Keycloak UI |
| `--theme` | Yes | Login theme name (must match a directory under `keycloak/themes/`) |

**What it creates:**

- Client with `clientId` = `{slug}-app`
- Redirect URIs: `http://{slug}.localhost:5173/*`, `http://localhost:5173/*`, `http://localhost:5173`
- Web origins: `http://{slug}.localhost:5173`, `http://localhost:5173`
- PKCE code challenge method: `S256`
- `login_theme` attribute set to the provided theme
- `publicClient` = true (no client secret needed for the frontend)
- `tenant_id` protocol mapper: OIDC user-attribute mapper that copies the user's
  `tenant_id` attribute into the access token, ID token, and userinfo as a `String`
  claim named `tenant_id`
- Standard client scopes: `web-origins`, `acr`, `roles`, `profile`, `basic`, `email`

**API call:** `POST /admin/realms/{realm}/clients`

### create-role

Creates a new realm-level role (not a client role).

**Arguments:**

| Flag | Required | Description |
|---|---|---|
| `--name` | Yes | Role name (e.g., `EDITOR`, `MANAGER`) |
| `--description` | No | Human-readable description (defaults to empty string) |

**What it creates:**

- Non-composite, non-client realm role
- Empty attributes dict

**API call:** `POST /admin/realms/{realm}/roles`

### create-user

Creates a user with a password, `tenant_id` attribute, and realm role assignment.
This is a three-step operation within a single httpx.Client session.

**Arguments:**

| Flag | Required | Description |
|---|---|---|
| `--username` | Yes | Login username |
| `--email` | Yes | Email address (marked as verified) |
| `--first` | Yes | First name |
| `--last` | Yes | Last name |
| `--tenant-id` | Yes | Tenant identifier (must match an existing tenant) |
| `--role` | Yes | Realm role to assign (e.g., `ADMIN`, `VIEWER`, `EDITOR`) |

**What it creates:**

- User with `emailVerified` = true, `enabled` = true
- Password: `changeme` (non-temporary)
- `tenant_id` user attribute: array of strings, e.g., `["3"]`
- Role mapping: looks up the role by name, then assigns it via realm role-mappings

**API flow:**

1. `POST /admin/realms/{realm}/users` — creates the user
2. Extracts user ID from the `Location` response header (`.../users/<id>`)
3. `GET /admin/realms/{realm}/roles/{role}` — resolves role representation
4. `POST /admin/realms/{realm}/users/{id}/role-mappings/realm` — assigns the role

## Docs Flag

Each subcommand accepts an optional `--docs <path>` flag that writes
the new entity into the `Realm-Info.md` documentation file, keeping
the wiki and the running realm in sync. The flag behaves differently
per subcommand:

- **`create-tenant --docs`** — appends a row to the `## Tenants`
  table **and** creates a `### Users for <name> (Tenant <id>)`
  heading with an empty user table, so future `create-user --docs`
  calls append to the correct per-tenant section.
- **`create-user --docs`** — appends the user row into the
  `### Users for ... (Tenant <id>)` section matching the supplied
  `--tenant-id`. Users without a tenant go under `### Users with no
  assigned tenant`.
- **`create-role --docs`** — appends the role row to the `## Roles`
  table.

Table headers are unchanged: `| Role Name | Role Description |`,
`| Tenant | URL | Theme | Default |`, `| First name | Last name |
Email | Login | Roles |`.

See [Realm Information](Realm-Info) for the
canonical documentation file that `--docs` updates.

## Usage Examples

### Create a tenant

```bash
uv run keycloak/kc-admin.py create-tenant \
  --tenant-id 3 --slug acme2 --name "ACME II" --theme acme
```

With documentation update:

```bash
uv run keycloak/kc-admin.py create-tenant \
  --tenant-id 3 --slug acme2 --name "ACME II" --theme acme \
  --docs development/Realm-Info.md
```

### Create a role

```bash
uv run keycloak/kc-admin.py create-role \
  --name EDITOR --description "Can edit data within a tenant"
```

With documentation update:

```bash
uv run keycloak/kc-admin.py create-role \
  --name EDITOR --description "Can edit data within a tenant" \
  --docs development/Realm-Info.md
```

### Create a user

```bash
uv run keycloak/kc-admin.py create-user \
  --username zara --email zara@example.test \
  --first Zara --last Zane --tenant-id 3 --role EDITOR
```

With documentation update:

```bash
uv run keycloak/kc-admin.py create-user \
  --username zara --email zara@example.test \
  --first Zara --last Zane --tenant-id 3 --role EDITOR \
  --docs development/Realm-Info.md
```

### Override Keycloak URL

```bash
KEYCLOAK_URL=http://keycloak.prod:8080 \
  uv run keycloak/kc-admin.py create-role \
  --name MANAGER --description "Tenant manager"
```

### Authentication failure

If the admin client credentials are wrong or Keycloak is unreachable, the script
logs the HTTP status and response body, then exits with code 1.

## Behavior Notes

- Each subcommand creates a fresh `httpx.Client` with a 30-second timeout
- Token acquisition uses the `client_credentials` grant against the
  `/realms/{realm}/protocol/openid-connect/token` endpoint
- The `backend-admin` client must have service accounts enabled and the necessary
  `realm-management` roles assigned in Keycloak
- Tenant creation mirrors the existing `acme-app` and `northpac-app` client pattern
  from the realm export
- User creation extracts the user ID from the `Location` header returned by the
  Keycloak admin API (the API returns 201 with no response body)
- All error responses are logged with HTTP status and response body text, then
  `sys.exit(1)` is called

## Tenant Model

Tenants in this system are Keycloak clients, not a separate database entity. Each
tenant client carries:

- A `login_theme` attribute that selects the branding theme at login time
- A `tenant_id` protocol mapper that injects the user's `tenant_id` attribute into
  OIDC tokens
- Redirect URIs scoped to `http://{slug}.localhost:5173/*` for local development

Users carry `tenant_id` as a user attribute (array of strings like `["1"]`). Roles
are realm-level, not client-scoped.

## Change Impact

| Action | Affected areas |
|---|---|
| Add tenant | Frontend redirect URIs, login themes, user provisioning |
| Add role | Authorization checks in backend services |
| Add user | Login credentials, tenant assignments, role mappings |

## Known Constraints

- Keycloak must be running and accessible at the configured URL
- The `backend-admin` client must have service accounts enabled and
  `realm-management` roles assigned
- Themes must exist under `keycloak/themes/` directory
- Role names are case-sensitive and must match exactly
- The script has no dry-run mode — every command creates resources immediately
- No idempotency: running `create-tenant` twice with the same slug fails on the
  second call (Keycloak rejects duplicate `clientId`)

## Source Reference

`keycloak/kc-admin.py` (646 lines)
