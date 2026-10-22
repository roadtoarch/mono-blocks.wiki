# Development Update Log

## 2026-10-21

* **Removal**: Removed [CycloneDX Maven Plugin Schema Version Fix](/kb/backend/cyclonedx-maven-plugin-schema-version-fix.md) from this collection. The page existed twice under the same filename — once here and once in `kb/backend/` — and a GitHub Wiki page name is global, so the two copies shadowed each other and every link landed on whichever copy the wiki kept. The `kb/backend/` copy is canonical: it carries the same frontmatter and the same body, and its `## Context` line additionally records that the fix was applied after the unrelated hand-written-EntityMapper → MapStruct migration, which the copy removed here did not. No content was lost. The entry in `index.md` now points at the canonical page
* **Correction**: [Tenant Onboarding](/development/Tenant-Onboarding.md) — the prototype phase is gone. The `prototypes/` tree was deleted from the repository in commit `56adb7a` ("chore: remove prototype explorations"), so Phase 6 no longer tells you to add the tenant to the design-system prototype and switch to it. It is now "Token Layer Update (Optional)" and points at the tracked equivalents — `frontend/src/styles/tokens.scss` (the OKLCH token layer) and `frontend/src/styles.scss` (the Sass load order) — with a note recording the deletion and where the recovery command lives. The manifest paths were corrected from `frontend/public/tenants.json` to `frontend_old/public/tenants.json`, because the tenant module ships in the untracked `frontend_old` app. The Phase 3 JSON example was replaced with the shape the manifest and the `TenantConfig` type actually use — a `tenants` array plus a `default` subdomain, with `tenantId`, `displayName`, `keycloakClientId`, and `theme.primary` — and the notes now name the source prompt's older key names so the difference is visible. The Keycloak client pattern was corrected from `frontend-<slug>` to `<slug>-app`, matching the `acme-app` and `northpac-app` clients in the `forest` realm, the Vite step now points at `frontend_old/vite.config.ts` and records that `allowedHosts: ['.localhost']` already covers every `*.localhost` subdomain, and the "Existing Tenants" table was refreshed to the four tenants the manifest carries

## 2026-10-12

* **Creation**: Added the [Table](/development/table/index.md) documentation baseline — TableResource architecture overview, shipped-feature reference, ListPage integration guide, and four known issues with status lines; mirrors the routing baseline's conventions (stable filenames, `// Wiki:` pointer doctrine documented as pending, machine index/log, no OKF)

## 2026-10-09

* **Creation**: Added the [Routing](/development/routing/index.md) documentation baseline — overview, file-based routing guide, current inventories for `frontend` and `frontend_old`, nr-waste-plus reference inventory, code-based → file-based migration guide, and 15 planned-feature stubs

## 2026-09-04

* **Creation**: Added [Development Setup](/development/Development-Setup.md) — how to run the project locally
* **Creation**: Added [Tenant Onboarding](/development/Tenant-Onboarding.md) — workflow for onboarding new tenants
* **Creation**: Added [Realm Information](/development/Realm-Info.md) — realms, roles, and users in the forest Keycloak realm

## 2026-10-03

* Added CycloneDX Maven Plugin Schema Version Fix — spurious Draft-2020-12 validator warnings resolved via `schemaVersion=1.4`.
