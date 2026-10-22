# Decisions Update Log

## 2026-10-21

* **Correction**: [ADR-004: HTTP Layer Contract for Ports](/Decisions/ADR-004-HTTP-Layer-Contract-for-Ports.md) — the "Related" link to the API Connection Layer page was ambiguous while two pages carried that name. It now points at the pattern page, renamed to `API-Connection-Layer-Pattern`, because the link text — "the HTTP pipeline as it exists in the tracked codebase" — describes what that page documents: the single `/api/entities` collection, the `CrudResource` hierarchy, the mock transport, and the two tracked-codebase defects this record describes. The architecture page's own module table still illustrates the layer with generic `MeResource` and `UserResource` examples over `/api/users`, so it is the wrong target for that sentence. The decision itself is unchanged
* **Creation**: Added [ADR-004: HTTP Layer Contract for Ports](/Decisions/ADR-004-HTTP-Layer-Contract-for-Ports.md) — canonical status-to-error model (2xx success; 3xx surfaced distinctly and never retried; 4xx not retried except 408 and 429; 5xx retried with back-off; the transport must not set `validateStatus: () => true`), the `compose()` guard semantics (concurrent duplicate `next()` throws, sequential re-entry re-runs the downstream chain), and the provenance rules that decide which of the two frontend generations a port copies from
* **Correction**: [ADR-003: Carbon Token Overrides](/Decisions/ADR-003-Carbon-Token-Overrides.md) — the Status line's citations corrected: the token layer is `frontend/src/styles/tokens.scss` at 624 lines, not 332, and the runtime tenant override the decision names is `frontend_old/src/tenant/applyTheme.ts` (110 lines) — `frontend/src/tenant/applyTheme.ts` does not exist. The provenance comment above the code block was corrected to the same path, and a note now records which generation the quoted cascade selectors (`[data-theme='light']` / `[data-theme='dark']`) belong to — the `frontend_old` token layer — against the tracked layer's `[data-carbon-theme='g100']`. The decision itself is unchanged
* **Renumbering**: The collection held two records numbered ADR-001, so the numbers were reassigned to one sequential run — `ADR-001-VersioningStrategy.md` became `ADR-002-VersioningStrategy.md` (Versioning Strategy for CI/CD Image Tags), `ADR-002-Carbon-Token-Overrides.md` became `ADR-003-Carbon-Token-Overrides.md` (Carbon Token Overrides), and `ADR-003-HTTP-Layer-Contract-for-Ports.md` became `ADR-004-HTTP-Layer-Contract-for-Ports.md` (HTTP Layer Contract for Ports); `ADR-001-OKLCH-Color-Space.md` kept its number. Each file moved with `git mv`, so its history follows the rename, and the frontmatter title, the H1, and every inbound link were updated to the new number. The entries above list each record under its current number; the number it carried before the reassignment is recorded here

## 2026-10-04

* **Creation**: Added [ADR-002: Versioning Strategy](/Decisions/ADR-002-VersioningStrategy.md) — append PR numbers to version strings for unique CI/CD image tags across concurrent PRs

## 2026-09-04

* **Creation**: Added [ADR-001: OKLCH Color Space](/Decisions/ADR-001-OKLCH-Color-Space.md) — chose OKLCH over HSL/RGB for perceptual uniformity
* **Creation**: Added [ADR-003: Carbon Token Overrides](/Decisions/ADR-003-Carbon-Token-Overrides.md) — runtime CSS custom property overrides for per-tenant branding
