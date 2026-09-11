---
type: Reference
title: Keycloak Realm Export Script
description: Bash script that exports the Keycloak forest realm to a JSON file
last_updated: '2026-09-04'
---

# Keycloak Realm Export Script

Bash script that exports the Keycloak `forest` realm to a JSON file. Stops Keycloak, runs the Keycloak export subcommand inside a one-shot container, restarts the service, then copies the export out of the Docker named volume onto the host filesystem.

## Rationale

Keycloak realm configuration lives in the database, not on disk. To version-control realm state — clients, roles, users, authentication flows — you need a reliable export mechanism. This script provides a single command that produces a consistent, complete realm snapshot and places it where Keycloak already reads import files on startup.

Without stopping Keycloak first, the export reads a database with active write locks, producing inconsistent or incomplete JSON. The stop/export/start cycle is the only way to guarantee a clean export in the dev environment, where Keycloak uses the built-in H2 database.

## How It Works

The script runs four phases in sequence. Each phase depends on the previous one completing successfully — `set -euo pipefail` at the top ensures any failure aborts immediately.

### Phase 1: Stop Keycloak

```bash
docker compose stop keycloak
```

**What it does:** Sends `SIGTERM` to the running Keycloak container, waits for graceful shutdown. The container, its volumes, and the Docker network all remain intact.

**Why stopping is necessary:** In dev mode Keycloak uses the built-in H2 database. The `kc.sh export` command opens a direct connection to the same database files. If the Keycloak server process is still running, it holds write locks on those files. Exporting against a live database produces either corrupted output, missing data, or an outright failure. Stopping the container releases all locks.

**`stop` vs `down`:** `docker compose stop` only halts the container. It preserves the container state, the named volumes, and the network attachment. `docker compose down` would remove the container entirely and detach the network. Since we want to restart the same container moments later with all its data intact, `stop` is the correct command.

### Phase 2: Run Export

```bash
docker compose run --rm --no-deps \
  --entrypoint /opt/keycloak/bin/kc.sh \
  keycloak export \
  --dir /opt/keycloak/data/export \
  --realm forest \
  --users realm_file
```

**What it does:** Creates a new one-shot container from the `keycloak` service definition in `docker-compose.yml`, but overrides the entrypoint to run the export subcommand instead of starting the Keycloak server.

**Flag-by-flag breakdown:**

| Flag | Purpose |
|---|---|
| `--rm` | Removes the container automatically when the export process exits. Without this, every run leaves a stopped container behind. |
| `--no-deps` | Skips starting dependent services (Postgres, etc.). The export reads H2, not Postgres, and the other services are irrelevant for this operation. |
| `--entrypoint /opt/keycloak/bin/kc.sh` | Replaces the default entrypoint (which runs `kc.sh start-dev --import-realm`) with a raw invocation of the Keycloak CLI binary. This lets us pass the `export` subcommand instead. |
| `export` | The Keycloak CLI subcommand that serializes realm data from the database to JSON files. |
| `--dir /opt/keycloak/data/export` | Writes the JSON output to `/opt/keycloak/data/export/` inside the container. This path sits on the `keycloak_data` named volume, which is why a separate copy step is needed later. |
| `--realm forest` | Exports only the `forest` realm. Without this flag, Keycloak exports every realm (including the `master` admin realm), which is unnecessary noise. |
| `--users realm_file` | Includes all users and their credentials in a single file alongside the realm definition. Other valid values: `skip` (no users), `same_file` (users in the main realm file), `different_files` (one JSON per realm). `realm_file` is equivalent to `same_file` — users end up in the same `forest-realm.json`. |

**Why `docker compose run` and not `docker compose exec`:** `exec` attaches to a *running* container. We just stopped the Keycloak container in Phase 1, so there is nothing to attach to. `run` creates a fresh ephemeral container from the same image and service configuration, which is exactly what we need for a one-shot export.

### Phase 3: Restart Keycloak

```bash
docker compose start keycloak
```

**What it does:** Starts the previously stopped Keycloak container. The container retains its original configuration, volume mounts, and network attachment — no recreation occurs.

**`start` vs `up`:** `docker compose start` restarts an existing stopped container. `docker compose up` may recreate the container if the image or configuration has changed, which could discard ephemeral state. Since we want to resume the exact same container, `start` is the right choice.

### Phase 4: Copy Export to Host

```bash
docker run --rm \
  -v keycloak_data:/data \
  -v "$(pwd)/keycloak/import":/out \
  --user "$(id -u):$(id -g)" \
  alpine cp /data/export/forest-realm.json /out/realm-forest.json
```

**What it does:** Launches a lightweight Alpine Linux container that mounts two volumes, then copies the export file from the named volume to the host filesystem.

**Why a separate container is needed:** The export landed at `/opt/keycloak/data/export/forest-realm.json` inside the `keycloak_data` named volume. Named volumes are managed by Docker and are not directly accessible from the host filesystem. A bridge container with both volumes mounted provides the transfer path.

**Flag-by-flag breakdown:**

| Flag | Purpose |
|---|---|
| `-v keycloak_data:/data` | Mounts the Docker named volume at `/data` inside the Alpine container (read-write, though the copy only reads). |
| `-v "$(pwd)/keycloak/import":/out` | Bind-mounts the host's `keycloak/import/` directory at `/out`. `$(pwd)` resolves to the current working directory — the script assumes you run it from the repo root where `docker-compose.yml` lives. |
| `--user "$(id -u):$(id -g)"` | Runs the Alpine container as the current host user and group. Without this, Docker runs containers as root by default, and the copied file would be owned by `root:root` on the host. This flag ensures the file is owned by your user, so you can read, edit, and commit it without permission issues. |
| `alpine` | Uses the Alpine Linux image (~7 MB) as a minimal copy bridge. Any image with `cp` would work; Alpine is the lightest option. |
| `cp /data/export/forest-realm.json /out/realm-forest.json` | Copies the export file. Keycloak names the output `{realm-name}-realm.json`, so the source is `forest-realm.json`. The destination renames it to `realm-forest.json` to match the project's import-file naming convention. |

## Prerequisites

| Requirement | Detail |
|---|---|
| Docker Compose v2 | The script uses `docker compose` (v2 plugin syntax), not `docker-compose` (v1 standalone). |
| Keycloak service must exist | The `keycloak` service must be defined in `docker-compose.yml` and have been started at least once (so the container and named volume exist). |
| Working directory | Run from the repository root — the directory containing `docker-compose.yml`. The `$(pwd)` reference in Phase 4 resolves relative to this. |
| `keycloak/import/` directory | Must exist on the host. Phase 4 bind-mounts it; Docker will create it as a root-owned directory if it does not exist, causing permission problems later. |

## Usage

```bash
# From the repository root
bash keycloak/export-realm.sh
```

The script prints progress messages as it moves through each phase. On completion:

```
Done. keycloak/import/realm-forest.json now reflects Keycloak's live state.
Review the diff before committing — see notes below.
```

Inspect the diff before committing:

```bash
git diff keycloak/import/realm-forest.json
```

## Export File Structure

The exported JSON file is a complete Keycloak realm representation. It contains every configurable aspect of the `forest` realm:

| Section | Contents |
|---|---|
| Token settings | Access token lifespan, SSO session timeouts, refresh token policy |
| `roles` | Realm-level roles (ADMIN, VIEWER, offline_access, uma_authorization, default-roles-forest) with composite role mappings |
| `clients` | OIDC clients including tenant apps (acme-app, northpac-app), the backend-admin service account, and the built-in account/console clients |
| `clientScopes` | Standard OIDC scopes (web-origins, acr, roles, profile, basic, email) and custom scopes |
| `users` | All users with usernames, emails, names, `tenant_id` attributes, role mappings, and hashed credentials (argon2) |
| `authenticationFlows` | Login, registration, reset credential, and direct grant flows |
| `identityProviders` | External identity provider configurations (if any) |
| `smtpSettings` | Email server configuration (if configured) |
| `browserSecurityHeaders` | Content Security Policy, X-Frame-Options, and other security headers |

The file currently exceeds 3,000 lines. Most of that volume comes from user definitions and authentication flow configurations.

## Import/Export Symmetry

The export destination is `keycloak/import/realm-forest.json` — the same file that Keycloak reads on startup for realm import.

Looking at `docker-compose.yml`:

```yaml
keycloak:
  command: start-dev --import-realm
  volumes:
    - keycloak_data:/opt/keycloak/data
    - ./keycloak/import:/opt/keycloak/data/import
```

Keycloak starts with `--import-realm` and reads JSON files from `/opt/keycloak/data/import/`, which is bind-mounted from `./keycloak/import/` on the host. This creates a round-trip workflow:

1. **Export:** `bash keycloak/export-realm.sh` — captures live state to `keycloak/import/realm-forest.json`
2. **Commit:** `git add keycloak/import/realm-forest.json && git commit` — versions the realm state
3. **Import:** On a fresh `docker compose up`, Keycloak reads `realm-forest.json` and recreates the realm exactly as it was exported

This means the import seed file and the export output are the same artifact. Changes made via the Admin Console or the [kc-admin CLI](kc-admin) should always be followed by an export to keep the import seed in sync.

## Volume Architecture

```
Host filesystem                     Docker named volume
─────────────────                   ───────────────────
./keycloak/import/  ──bind-mount──► /opt/keycloak/data/import/  (read by Keycloak on startup)
./keycloak/themes/  ──bind-mount──► /opt/keycloak/themes/       (custom login themes)
                                    keycloak_data ──────────►  /opt/keycloak/data/
                                                                  ├── import/
                                                                  ├── export/  ◄── Phase 2 writes here
                                                                  └── ...
```

The export writes to `/opt/keycloak/data/export/`, which lands on the `keycloak_data` named volume. Named volumes are opaque to the host — you cannot simply read `/var/lib/docker/volumes/...` because Docker manages the internal path. Phase 4 solves this by mounting the named volume into a bridge container alongside a host bind-mount.

The import directory is a straightforward bind-mount: `./keycloak/import/` on the host maps directly to `/opt/keycloak/data/import/` inside the container. Keycloak reads from this path on startup when `--import-realm` is set.

## When to Use

- **After Admin Console changes:** Any configuration change made through the Keycloak web UI (new client, role mapping, authentication flow edit) lives only in the database until you export.
- **After kc-admin CLI changes:** The [kc-admin script](kc-admin) creates tenants, roles, and users via the Admin API. These changes need an export to persist in the import seed.
- **Before committing realm configuration:** Always export before `git add` to ensure the committed JSON reflects the current live state.
- **Environment seeding:** When setting up a new developer machine or CI environment, the export file serves as the realm seed for `docker compose up`.

## Security Considerations

| Concern | Detail |
|---|---|
| Password hashes | User passwords are exported as argon2 hashes. They remain valid on import — users keep their passwords through an export/import cycle. The hashes themselves are not usable outside Keycloak's verification context. |
| Client secrets | Confidential clients (like `backend-admin`) have their secrets exported in plaintext. Review the `clients` section before committing if any confidential clients carry production secrets. |
| User PII | The export includes usernames, email addresses, first names, and last names for every user. This file is not suitable for sharing outside the development team without redaction. |
| No partial export | The `--realm forest` flag scopes to one realm, but within that realm, everything is exported. There is no flag to exclude users, skip credentials, or filter specific clients. |

## Caveats and Gotchas

- **Working directory assumption:** The script uses `$(pwd)` in Phase 4. Running it from any directory other than the repo root will mount the wrong host path and either fail or write the file to an unexpected location.
- **Keycloak downtime:** The `stop` → `start` window means Keycloak is unavailable during export. For dev this is trivial; for any shared environment, coordinate with other users.
- **H2 database only:** This stop-and-export pattern is specific to dev environments using Keycloak's built-in H2 database. In production with an external database (PostgreSQL, MySQL), you would not need to stop Keycloak — the export command can read from the external database while the server runs.
- **Container must exist:** `docker compose run` requires the `keycloak` service to have been started at least once via `docker compose up`. If the container has never been created, use `docker compose up keycloak` first, then stop it, then run the export.
- **File ownership:** The `--user "$(id -u):$(id -g)"` flag in Phase 4 requires `id` to be available (standard on Linux and macOS). On systems where this resolves unexpectedly, the output file may have incorrect ownership.
- **Overwrites without backup:** The script overwrites `keycloak/import/realm-forest.json` unconditionally. There is no `--backup` flag. If you need to compare before overwriting, copy the existing file first.
- **No validation:** The script does not validate the export output. If the export produces a zero-byte or malformed file (unlikely but possible if H2 is corrupted), the script still reports success. Check the file size after running.

## Change Impact

| Change | Affected areas |
|---|---|
| Add a client via Admin Console | Next export adds the client JSON to `realm-forest.json`; fresh deployments import the new client |
| Add a role via kc-admin | Next export includes the role; authorization checks in backend services may need updating |
| Add a user via kc-admin | Next export includes the user with hashed credentials; login works on fresh deployments |
| Modify token lifespans | Next export captures the new values; all environments importing this file inherit the change |
| Delete a user | Next export omits the user; fresh deployments will not have that user |

## Related Tools

- [Keycloak Admin CLI (kc-admin)](kc-admin) — Python CLI that manages tenants, roles, and users in the `forest` realm. Changes made with kc-admin should be followed by an export to update the import seed.

## Source Reference

`keycloak/export-realm.sh` (26 lines)
