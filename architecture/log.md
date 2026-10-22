# Architecture Update Log

## 2026-10-21

* **Update**: [API Connection Layer](/architecture/API-Connection-Layer.md) — the "See Also" list now points at the sibling [API Connection Layer Pattern](/patterns/API-Connection-Layer-Pattern.md), with link text that names it as the pattern deep-dive. The two pages documented the same layer and previously carried the same filename; because a GitHub Wiki page name is global, one silently shadowed the other. The architecture page keeps the short name `API-Connection-Layer` and the pattern page takes the qualified `API-Connection-Layer-Pattern`
* **Update**: [API Connection Layer](/architecture/API-Connection-Layer.md) — Known Constraints now state the canonical status-to-error model (2xx success; 3xx surfaced as a distinct non-retryable `RedirectError`; 4xx not retried except 408 and 429; 5xx retried with back-off; no response is a retryable `NetworkError`) and the `compose()` guard contract (concurrent duplicate `next()` throws; a settled call may be re-invoked and re-runs the downstream chain), including the note that the tracked `frontend/src/http/compose.ts` still holds the pre-fix monotonic guard. See Also and Change Impact now point at the new porting guide and ADR-004
* **Correction**: [Frontend Stack](/architecture/Frontend-Stack.md) — the project tree replaced with the real tracked `frontend/` layout. `src/App.tsx`, `src/auth/`, `src/tenant/`, and `frontend/public/tenants.json` do not exist; the tree now lists the directories that do (`api/`, `hooks/`, `http/`, `pages/`, `routes/`, `schema/`, `stores/`, `styles/`, `utils/`, `routeTree.gen.ts`, `styles.scss`) together with `tsconfig.vitest.json`, `index.html`, and `yarn.lock`. A "The second app: `frontend_old/`" subsection was added, recording that `frontend_old/` is untracked (`.gitignore` line 628 holds `*_old/`) and is where the auth, tenant, and runtime-theming modules live, with a side-by-side table of the two apps. The "No test runner is configured" gap was removed — Vitest 5 and Testing Library are wired up (`yarn test`, `yarn test:coverage`, 85% coverage thresholds) and the remaining gap is the absence of a browser-driving end-to-end suite. The `AGENTS.md` source reference was dropped because no such file exists in the repository, the Carbon row now names `@carbon/react` (the tracked app has no `@bcgov-nr/nr-theme`), a TanStack Table v9 row was added, and the React Compiler section now scopes automatic memoization to `frontend_old/`, which compiles with `babel-plugin-react-compiler`

## 2026-10-10

* **Update**: [API Connection Layer](/architecture/API-Connection-Layer.md) — `next()` guard contract corrected after the `compose.ts` bugfix: concurrent duplicates throw (per-invocation `inFlight` set of levels), a settled call may be re-invoked and re-runs the downstream chain (the retry middleware's contract). The old "rejects any re-entry" claim was false and had left retry broken through compose

## 2026-09-11

* **Update**: Added [API Connection Layer](/architecture/API-Connection-Layer.md) — Koa-style middleware pipeline architecture overview with sequence diagram and context data flow

## 2026-09-04

* **Creation**: Added [Architecture Overview](/architecture/Architecture-Overview.md) — system layers, Docker Compose topology, request flow
* **Creation**: Added [Frontend Stack](/architecture/Frontend-Stack.md) — React 19.2, Vite 8, TypeScript 6, Carbon v11, TanStack trio
* **Creation**: Added [Backend Stack](/architecture/Backend-Stack.md) — Spring Boot 4.1, Java 21, multi-tenancy approach
* **Creation**: Added [Data Model](/architecture/Data-Model.md) — PostgreSQL 16, PostGIS 3.4, tenant-aware schema
* **Creation**: Added [Identity and Auth](/architecture/Identity-And-Auth.md) — Keycloak 26.7.2, forest realm, JWT claims
