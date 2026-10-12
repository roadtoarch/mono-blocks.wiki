---
type: Reference
title: Redirect Hardening
description: Implemented post-login redirect hardening in frontend_old — search-param persistence, a path-only open-redirect guard, and a sanitised landing restore
last_updated: '2026-10-10'
---

# Redirect Hardening

**Status: Implemented** in `frontend_old` — `tsc -b` clean, `eslint src/`
clean, 177/177 vitest tests passing (23 new for this feature; the suite was
154 before). This page was originally a planned stub; the filename keeps its
`Routing-Planned-` prefix because the wiki updates stubs in place
(code → test → document). All paths below are under `frontend_old/src/`.

This closes an **open redirect on the post-login restore path**: previously
`routes/index.tsx` navigated to the stored value with no validation, so a
planted `https://evil.example` or `//evil.example` in session storage would
have been followed after login.

## How It Works

```text
Unauthenticated request
  → _authenticated layout persists `${pathname}${searchStr}`   routes/_authenticated.tsx
  → OIDC login (onSigninCallback strips code/state)            auth/createOidcConfig.ts
  → landing restore reads the stored value                     pages/LandingPage
      → getSafeRedirectTarget(value)                           routes/-redirectStorage.ts
          safe   → navigate(to: target, replace: true)
          null   → navigate(to: '/dashboard', replace: true)
  → storage key cleared (before navigating)
```

## The Guard — `getSafeRedirectTarget`

The whole policy lives in `routes/-redirectStorage.ts`:

```typescript
export const getSafeRedirectTarget = (value: string | null): string | null => {
  if (!value || !value.startsWith('/') || value.startsWith('//')) return null;

  try {
    const parsed = new URL(value, globalThis.location.origin);
    if (parsed.origin !== globalThis.location.origin) return null;
    if (parsed.pathname === '/' || parsed.pathname === '/dashboard') return null;
    return `${parsed.pathname}${parsed.search}${parsed.hash}`;
  } catch {
    return null;
  }
};
```

It returns the sanitised `pathname + search + hash`, or `null` (suppress the
redirect). Rejection cases:

| Rejected value | Why |
|---|---|
| `null` / empty | nothing stored |
| `https://evil.example/...` | absolute URL — **any origin, including the current one**; strict path-only policy |
| `//evil.example/...` | protocol-relative URL, treated as absolute by browsers |
| `javascript:...`, `evil.com` | no leading `/` |
| `/` and `/dashboard` | restore-loop protection — those routes mount the restore logic |

The same-origin absolute URL rejection is deliberate and stricter than a
mere origin comparison: only relative in-app paths ever pass. The storage
helpers (`persistRedirectUrl`, `readPersistedRedirect`,
`clearPersistedRedirect`) remain try/catch-safe for private-browsing
failures.

## Persist Side — `routes/_authenticated.tsx`

The layout now persists **path AND query string**:

```typescript
if (pathname !== '/login') {
  persistRedirectUrl(`${pathname}${searchStr}`);
}
```

Previously only `pathname` was stored, so `/users?page=2` came back as
`/users`. The component is now **exported as `AuthenticatedLayout`** (see the
export rule in [File-Based Routing](File-Based-Routing)) so the code-splitter
keeps it inline and unit tests can render it directly.

## Restore Side — `pages/LandingPage/index.tsx`

The route file `routes/index.tsx` is 8 lines of thin wiring
(`component: LandingPage`); the restore logic lives in the page:

```typescript
const target = getSafeRedirectTarget(readPersistedRedirect());
clearPersistedRedirect();

if (target) {
  void navigate({ to: target as never, replace: true });
  return;
}

void navigate({ to: '/dashboard', replace: true });
```

- Invalid or attack targets fall back to `/dashboard` with `replace: true`.
- The old `to: storedUrl as '/'` cast is replaced by a single `as never`
  escape hatch — the value is already sanitised before it reaches navigate.
- A `useRef` once-per-mount guard keeps the effect from re-firing.
- The route component is exported from its page module as `LandingPage`
  (the old `IndexPage` name went with the split); its presentational
  subcomponent `SignInPanel` stays module-local.

## Deliberate Deviation: No `isOAuthCallback`

The reference guard
(`nr-waste-plus/frontend/src/routes/guards/withPersistentRedirect.tsx`)
detects OAuth callbacks with `?code&state` before restoring. We do **not**
port that check: `createOidcConfig.onSigninCallback` already strips the OIDC
query params at the OIDC layer (`history.replaceState` to the bare pathname),
so a bare callback lands on `/` with no `code`/`state` and falls through to
`/dashboard` cleanly.

## Tests

23 new tests across three suites (suite total 177/177):

| File | Count | Covers |
|---|---|---|
| `routes/-redirectStorage.unit.test.ts` | 14 | Storage ops (persist/read/clear, empty read, throw-on-read/write/clear paths) and the guard (plain path, query+hash preserved, cross-origin rejection, protocol-relative rejection, no-leading-slash rejection, null/empty, `/` and `/dashboard` loop protection, same-origin absolute rejection) |
| `routes/_authenticated.unit.test.tsx` | 3 | Shell + outlet when authenticated, loading overlay while auth resolves, persists path AND query string then signs in |
| `pages/LandingPage/index.unit.test.tsx` | 6 | Safe restore with query string, open-redirect fallback to dashboard, empty-store fallback, unauthenticated landing, loading overlay, auth error surface |

## Source Files

| File | Key symbols |
|---|---|
| `routes/-redirectStorage.ts` | `getSafeRedirectTarget`, `persistRedirectUrl`, `readPersistedRedirect`, `clearPersistedRedirect` |
| `routes/_authenticated.tsx` | `AuthenticatedLayout` — persist call site (path **and** query string) |
| `pages/LandingPage/index.tsx` | `LandingPage` — restore call site, `useRef` once-per-mount guard |
| `routes/index.tsx` | thin wiring — `component: LandingPage` |

Every file above carries a `// Wiki:` header line pointing back to this
page. Keep this filename stable — if the page is renamed, those code
pointers need updating too.

## Conventions Established

- Persist `pathname + search` only — the guard re-derives the final
  `pathname + search + hash` from the stored string.
- Every redirect target from storage goes through `getSafeRedirectTarget`;
  `null` means `/dashboard`, never a raw passthrough.
- Dynamic navigate paths use one documented `as never` cast after
  sanitisation — no broad `as '/'` casts.
- Route components are exported so tests can render them (code-splitter
  rule).

## Related Pages

- [Routing Inventory — frontend_old](Routing-Inventory-Frontend-Old) — where this sits in the app
- [Routing Reference Inventory](Routing-Reference-Inventory) — the reference guard this was modelled on
- [Routing Migration Guide](Routing-Migration-Guide) §8 — what the conversion ports
- [RBAC Role-Based Layouts](Routing-Planned-RBAC-Layouts) — the other shipped auth-owned feature
