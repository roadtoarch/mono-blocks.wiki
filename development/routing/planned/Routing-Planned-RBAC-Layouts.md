---
type: Reference
title: RBAC Role-Based Layouts
description: Implemented role-based route gating in frontend_old — claim-extraction seam, useRoles hook, pathless _admin layout, and the unauthorized page
last_updated: '2026-10-12'
---

# RBAC Role-Based Layouts

**Status: Implemented** in `frontend_old` — tsc clean, eslint clean, 154/154
vitest tests passing. This page was originally a planned stub; the filename
keeps its `Routing-Planned-` prefix because the wiki updates stubs in place
(code → test → document). All paths below are under `frontend_old/src/`.

## How It Works

Roles are read from the OIDC token claim, normalized once, and consumed by a
pathless layout. One seam touches the identity provider; everything else
sees only known roles.

```text
OIDC profile (Keycloak realm_access.roles)
  → extractRoles()        auth/roles.ts — the single IdP seam
  → useRoles()            auth/useRoles.ts — React hook
  → _admin layout         routes/_authenticated/_admin.tsx — gates children
  → nav registry        components/layouts/useNavEntries.ts — filters menu by inherited roles
  → /unauthorized page    pages/UnauthorizedPage (denial UI)
```

## The Claim Seam — `auth/roles.ts`

The module is the only place that knows the token shape:

- `ROLES = ['ADMIN', 'VIEWER', 'AUDITOR', 'SUBMITTER']` + `AppRole` type —
  mirrors the realm roles in `keycloak/import/realm-forest.json`;
  Keycloak system roles (`offline_access`, `uma_authorization`,
  `default-roles-forest`) are intentionally excluded.
- `extractRoles(profile)` — reads `realm_access.roles` (produced by
  Keycloak's default `roles` client scope mapper), filters to known roles,
  and is defensive against malformed claims (non-object profile, missing or
  non-array `realm_access.roles`, non-string entries → `[]`).
- `hasRole(roles, required)` — any-of matching; `required` is typed as a
  non-empty tuple (`readonly [AppRole, ...AppRole[]]`).

The JSDoc records this as **the single IdP seam**: route guards,
navigation, and UI consume the normalized `AppRole` list and never touch
claims directly. A Cognito deployment swaps the claim path here
(`cognito:groups`) without changing any caller.

## React Access — `auth/useRoles.ts`

```typescript
const { roles, isLoading } = useRoles();
```

`useRoles()` reads the profile off `useAuth()` (react-oidc-context), runs it
through `extractRoles`, and memoizes the result. Roles are empty while signed
out; `isLoading` mirrors the OIDC auth state.

## The `_admin` Pathless Layout — `routes/_authenticated/_admin.tsx`

A pathless layout nested under `_authenticated` gates every child behind the
ADMIN role. Because `_admin` contributes no URL segment, guarded routes keep
clean URLs — `/users` stays `/users`.

```typescript
export const AdminRoleLayout = () => {
  const { roles, isLoading } = useRoles();
  const navigate = useNavigate();
  const canAccess = hasRole(roles, ['ADMIN']);

  useEffect(() => {
    if (!isLoading && !canAccess) {
      void navigate({ to: '/unauthorized', replace: true });
    }
  }, [isLoading, canAccess, navigate]);

  if (isLoading || !canAccess) {
    return <Loading withOverlay description="Checking access…" />;
  }

  return <Outlet />;
};

export const Route = createFileRoute('/_authenticated/_admin')({
  component: AdminRoleLayout,
});
```

Roles come from the token claim synchronously, so there is no async role
fetch — only the parent `_authenticated` loading state matters. The redirect
runs in a `useEffect` because it depends on the hook-based auth state;
`beforeLoad` cannot read `useAuth()`.

### Naming: the `_roles.admin` trap

The original stub designed `_authenticated._roles.admin.tsx` — **that naming
is wrong for flat-file routes.** A leading underscore makes the *segment*
pathless, but dots after it are still real path segments: `_roles.admin.users.tsx`
would produce the URL `/admin/users`. The shipped pattern is a single
pathless layout, `_authenticated/_admin.tsx`, with children like
`_authenticated/_admin/users.tsx` (URL `/users`). See the warning in
[File-Based Routing](File-Based-Routing).

## Guarded Routes

The users pages moved under the layout; **URLs are unchanged**:

| File | Route id | URL |
|---|---|---|
| `routes/_authenticated/_admin/users/index.tsx` | `/_authenticated/_admin/users/` | `/users` |
| `routes/_authenticated/_admin/users.invite.tsx` | `/_authenticated/_admin/users/invite` | `/users/invite` |

(The users *layout* `routes/_authenticated/_admin/users.tsx` keeps the parent
id `/_authenticated/_admin/users` — since Route Feature Flags it also carries
the flag gate; see that page for the split.)

## The Denial Page — `pages/UnauthorizedPage/index.tsx`

`/unauthorized` lives under `_authenticated` but **outside** `_admin`, so
denied users can always reach it (the route file
`routes/_authenticated/unauthorized.tsx` is 8 lines of thin wiring). The page
renders a Carbon `Tile` — "Access denied", the user's roles when present
(making the denial self-explanatory), and a "Go to dashboard"
`Button as={Link}`.

## Nav Agreement — `components/layouts/SideNavLayout.tsx`

The side-nav link set is registry-driven
([Side-Nav Registry](Routing-Planned-Side-Nav-Registry)); its role axis
agrees with the route gate **structurally**, not by copied predicate:

```typescript
// routes/_authenticated/_admin.tsx — declared once
const REQUIRED_ROLES: readonly [AppRole, ...AppRole[]] = ['ADMIN'];
// consumed by the layout gate (hasRole) AND staticData.roles,
// which buildNavEntries resolves by walking route.parentRoute
```

One declaration feeds both the gate and the menu filter — the nav cannot
re-implement (and drift from) the route predicate. Removing the
declaration fails closed at the gate, and the entry disappears from the
menu with it.

## Tests

All new and passing (24 across four files):

| File | Count | Covers |
|---|---|---|
| `auth/roles.unit.test.ts` | 13 | Claim extraction (valid claim, unknown/system-role filtering, non-string entries, four malformed-shape cases), any-of `hasRole`, `ROLES` ↔ `realm-forest.json` parity |
| `auth/useRoles.unit.test.tsx` | 3 | Extraction from profile, empty roles signed out, loading flag passthrough |
| `routes/_authenticated/_admin.unit.test.tsx` | 5 | ADMIN renders `Outlet`, non-admin redirects, no-roles redirects, no redirect while loading, any-of acceptance |
| `pages/UnauthorizedPage/index.unit.test.tsx` | 3 | Denial copy + roles listing, roles line omitted when empty, dashboard link |

The route tree was regenerated by the Vite plugin (`routeTree.gen.ts` is
gitignored in this app — regenerate, never commit).

## Source Files

| File | Key symbols |
|---|---|
| `auth/roles.ts` | `ROLES`, `extractRoles`, `hasRole` — the single IdP claim seam |
| `auth/useRoles.ts` | `useRoles` — roles + loading flag for components |
| `routes/_authenticated/_admin.tsx` | `AdminRoleLayout` — ADMIN gate; redirects denials to `/unauthorized` |
| `pages/UnauthorizedPage/index.tsx` | `UnauthorizedPage` — the denial tile |
| `components/layouts/useNavEntries.ts` | nav filter — resolves `staticData.roles` inherited from the `_admin` declaration |

Every file above carries a `// Wiki:` header line pointing back to this
page. Keep this filename stable — if the page is renamed, those code
pointers need updating too.

## Conventions Established

- Role checks are claim-based and synchronous; no server round trip per
  navigation.
- One pathless layout per role tier (`_admin`); nest deeper layouts for
  finer tiers, never dot-extend a pathless prefix.
- The denial route must stay outside the layout that denies.
- Nav visibility and route gating share one predicate (`hasRole` +
  `useFeature`).

## Related Pages

- [Routing Inventory — frontend_old](Routing-Inventory-Frontend-Old) — where this sits in the app
- [Routing Migration Guide](Routing-Migration-Guide) §4 — how nr-waste-plus FAM roles map here
- [Redirect Hardening](Routing-Planned-Redirect-Hardening) — the other shipped auth-owned feature (open-redirect guard on the restore path)
