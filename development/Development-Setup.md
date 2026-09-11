---
type: Guide
title: Development Setup
description: How to run the mono-blocks project locally with Docker Compose, prerequisites, and demo users
last_updated: '2026-09-04'
---

# Development Setup

This page covers how to run the mono-blocks project locally, including prerequisites, Docker Compose infrastructure, frontend and backend startup, and the demo users available for testing.

## Prerequisites

| Tool | Version | Notes |
|------|---------|-------|
| Docker | with Compose | For PostgreSQL, Keycloak, and optionally the backend |
| Node.js | `>=22.19.0` | For the frontend |
| JDK | 21 | For the backend (if running outside Docker) |
| Yarn | 4 (Berry) | Managed by Corepack via `packageManager` field in `package.json` |
| uv | latest | For the `sampler/` test data generator (optional) |

## Quick Start

### 1. Start Infrastructure

From the repository root:

```bash
cp .env.example .env
docker compose up -d
```

This starts:

| Service | Port | URL |
|---------|------|-----|
| PostgreSQL + PostGIS | 5432 | `localhost:5432` |
| Keycloak | 8081 | `http://localhost:8081` |
| Backend (optional) | 8080 | `http://localhost:8080` |

The `forest` realm is imported automatically from `keycloak/import/`.

**Keycloak admin console:** `http://localhost:8081` with `admin` / `admin`.

### 2. Start the Backend

In a second terminal:

```bash
cd backend
./mvnw spring-boot:run
```

The API listens on `http://localhost:8080`.

Alternatively, the backend can run inside Docker Compose (it starts automatically with `docker compose up -d` if the `backend` service is included in the compose file).

### 3. Start the Frontend

In a third terminal:

```bash
cp frontend/.env.example frontend/.env
cd frontend
yarn install
yarn dev
```

The frontend is available at `http://localhost:5173`.

### 4. Sign In

Open `http://localhost:5173`, choose **Sign in**, and use one of the demo accounts:

| Username | Password | Role | Tenant |
|----------|----------|------|--------|
| `alice` | `changeme` | ADMIN | 1 |
| `bob` | `changeme` | MEMBER | 1 |
| `carol` | `changeme` | MEMBER | 2 |

After signing in, the frontend calls `GET /api/me` and displays the authenticated user's identity and tenant context.

## Environment Variables

### Infrastructure (`.env` at repo root)

| Variable | Default | Description |
|----------|---------|-------------|
| `POSTGRES_DB` | `appdb` | Database name |
| `POSTGRES_USER` | `app` | Database user |
| `POSTGRES_PASSWORD` | `app` | Database password |
| `POSTGRES_PORT` | `5432` | PostgreSQL host port |
| `KC_BOOTSTRAP_ADMIN_USERNAME` | `admin` | Keycloak admin username |
| `KC_BOOTSTRAP_ADMIN_PASSWORD` | `admin` | Keycloak admin password |
| `KEYCLOAK_PORT` | `8081` | Keycloak host port |
| `KEYCLOAK_URL` | `http://localhost:8081` | Keycloak URL (for frontend) |

### Frontend (`frontend/.env`)

| Variable | Default | Description |
|----------|---------|-------------|
| `VITE_API_URL` | `http://localhost:8080` | Backend API base URL |
| `VITE_KEYCLOAK_URL` | `http://localhost:8081` | Keycloak server URL |

These are validated at runtime by Zod in `frontend/src/env.ts`.

### Backend

Configured through environment variables passed to the Spring Boot process (no hardcoded `application.yml` values). See [Backend Stack](Backend-Stack) for the full list.

## Development Commands

### Frontend (from `frontend/`)

| Command | Description |
|---------|-------------|
| `yarn dev` | Start Vite dev server (`http://localhost:5173`) |
| `yarn build` | Type-check (`tsc -b`) then production build |
| `yarn lint` | ESLint 10 (flat config) |
| `yarn lint && yarn build` | Full verification |

### Backend (from `backend/`)

| Command | Description |
|---------|-------------|
| `./mvnw spring-boot:run` | Start the API on port 8080 |
| `./mvnw spring-boot:run -Dspring-boot.run.profiles=dev` | Start with `dev` profile |
| `./mvnw test` | Run tests |

### Test Data (from repo root)

| Command | Description |
|---------|-------------|
| `uv run sampler/generate_data.py --config sampler/data-generation.yml --output /tmp/mono-blocks.sql` | Generate default test data |

See [Data Model](Data-Model) for sampler options and overrides.

## Verifying the Setup

After starting all services, verify:

1. **PostgreSQL:** `docker compose exec postgres pg_isready -U app -d appdb`
2. **Keycloak:** Open `http://localhost:8081` — the admin console should load
3. **Backend:** `curl http://localhost:8080/actuator/health` — should return `UP`
4. **Frontend:** Open `http://localhost:5173` — the app should load
5. **End-to-end:** Sign in as `alice` / `changeme` — `GET /api/me` should return user info with `tenant_id: "1"`

## Docker Compose Services

| Service | Image | Health Check | Depends On |
|---------|-------|-------------|-----------|
| `postgres` | `postgis/postgis:16-3.4` | `pg_isready` (5s interval) | — |
| `keycloak` | `quay.io/keycloak/keycloak:26.7.2` | — (dev mode) | — |
| `backend` | Custom (`./backend/Dockerfile`) | `curl /actuator/health` (10s interval) | postgres (healthy), keycloak (started) |

**Volumes:**
- `postgres_data` — persistent PostgreSQL data
- `keycloak_data` — persistent Keycloak data

**Network:** All services on `app-network` (bridge driver).

## Troubleshooting

### Keycloak fails to start on Apple Silicon

The Docker Compose file includes a JVM workaround (`-XX:TieredStopAtLevel=1`) for a JDK 21 SIGSEGV in `StringUTF16.compress` on Apple Silicon Docker. If Keycloak crashes on startup, verify this flag is present.

### Frontend cannot reach Keycloak

Ensure `VITE_KEYCLOAK_URL` in `frontend/.env` matches the Keycloak port mapping. The default is `http://localhost:8081`.

### Backend cannot reach PostgreSQL

Ensure PostgreSQL is healthy before starting the backend. The Docker Compose file handles this via `depends_on: condition: service_healthy`. If running the backend outside Docker, ensure `POSTGRES_HOST=localhost` and `POSTGRES_PORT=5432`.

### Port conflicts

If ports 5432, 8080, or 8081 are already in use, override them in `.env`:

```bash
POSTGRES_PORT=5433
KEYCLOAK_PORT=8082
BACKEND_PORT=8083
```

## Known Gaps

- **No test runner is configured** for the frontend (no Vitest/Jest/Playwright).
- **No Flyway migrations** have been written yet (plumbing is present).
- **No domain entities** exist in the backend.
- **Demo credentials** (`changeme`, `admin/admin`) must be replaced before any non-local use.

## Source References

- `docker-compose.yml` — service definitions
- `.env.example` — infrastructure defaults
- `frontend/.env.example` — frontend defaults
- `AGENTS.md` — repo layout and command reference
- [Architecture Overview](Architecture-Overview) — system layers and request flow
- [Identity and Auth](Identity-And-Auth) — Keycloak and demo users
