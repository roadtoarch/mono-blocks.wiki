---
type: Reference
title: Head and Doc-Title Sync
description: Implemented declarative head API in frontend_old — per-route titles via match.context, HeadContent materialisation, tenant-aware root base title, and title precedence
last_updated: '2026-10-10'
---

# Head and Doc-Title Sync

**Status: Implemented** in `frontend_old` — tsc clean, eslint clean, 221/221
vitest tests passing (27 files; 10 new for this feature). This page was
originally a planned stub; the filename keeps its `Routing-Planned-` prefix
because the wiki updates stubs in place (code → test → document). All paths
below are under `frontend_old/src/`.

## How It Works

```text
route head: ({ match }) => pageHead('Users', match.context)   ← 5 page routes
root head:  ({ match }) => ({ meta: [{ title: baseTitle(match.context) }] })
  → <HeadContent /> (root route, above <Outlet />)
  → React 19 metadata hoisting writes the winning <title> into document.head
  → deepest match wins; root title only shows on routes declaring no head
```

Declarative `head` per route — no matches scan, no registry lookup:

```typescript
// frontend_old/src/routes/_authenticated/_admin/users/index.tsx
export const Route = createFileRoute('/_authenticated/_admin/users/')({
  head: ({ match }) => pageHead('Users', match.context),
  component: UsersPage,
});
```

All five page routes declare one: `'Sign in'`, `'Dashboard'`,
`'Access denied'`, `'Users'`, `'Invite user'`.

**The piece the stub omitted:** `head()` only *returns* tags — something
must materialise them. The root route renders `<HeadContent />` above
`<Outlet />` in `RootRoute`, and React 19 (19.2.8) metadata hoisting moves
the `<title>` into `document.head` in CSR (verified in jsdom by
`headSync.unit.test.tsx`).

**Tenant through router context** (stub step 2): `AppRouterContext`
(`routerContext.ts`) gained `readonly tenant?: TenantConfig` — **optional**,
so pre-existing `{ queryClient }` call sites (tests, factory callers) still
typecheck. `main.tsx` passes `createAppRouter({ queryClient, tenant })`.

**Boot-time title removed** (stub step 4): the
`document.title = tenant.displayName` line in `main.tsx` is gone — a comment
in its place records that the root `head` owns the title from first render.
`index.html`'s static `<title>frontend</title>` bridges the pre-mount gap.
Do **not** "restore" the boot line; the root head is the single owner.

## ⚠ Deviation #1: The Stub's `head` API Was Wrong

The stub showed `head: ({ context }) => …`. **There is no `context` prop.**
In the installed router, the `head` option receives `AssetFnContextOptions`
(`router-core/dist/esm/route.d.ts`): `{ ssr?, matches, match, params,
loaderData? }`. Router context is reached via **`match.context`** — typed
`ResolveAllContext<…, TRouterContext, …>`, the same resolved context that
loaders receive as `context`. Every shipped `head` uses
`({ match }) => …(match.context)`.

(Installed version verified: `@tanstack/react-router` **1.170.42**,
satisfying the declared `^1.170.32`.)

Anyone implementing the remaining stubs must follow `match.context`, not the
old `{ context }` shape — the Target Design and How-To snippets on this page
are already corrected.

## ⚠ Deviation #2: Title Precedence — Deepest Match Wins

Installed `buildTagsFromMatches`
(`react-router/dist/esm/headContentUtils.js`) scans matches **leaf → root**
and keeps the **first** title: the deepest match wins, and the root title
only shows on routes that declare no `head`. Non-title metas dedupe by
name/property with the same leaf-first override.

This is load-bearing: page titles are **self-contained** —
`"Users · Forest"`, not a stacked `"Users · Forest"` assembled from a page
suffix plus a root base. `pageHead` therefore composes the full string per
page; the root contributes only the bare tenant name as fallback.

## The Helper — `routes/-head.ts`

Dash prefix → ignored by route codegen (same rule as `-loaderRedirect.ts`):

| Symbol | Purpose |
|---|---|
| `baseTitle(context)` | `context?.tenant?.displayName ?? 'mono-blocks'` (fallback for tests and boot races) |
| `pageHead(title, context)` | `{ meta: [{ title: "<page> · <tenant>" }] }` |

The JSDoc records the precedence rule and instructs callers to pass
`match.context`.

## Tests (+10 → 221/221)

| Suite | Tests | What it proves |
|---|---|---|
| `routes/-head.unit.test.ts` | 9 | `baseTitle` (tenant / fallback); `pageHead` composition; **sweep over all five real routes** asserting `'Sign in · Forest'` etc. via each route's own `head()`; no-tenant fallback → `'Users · mono-blocks'` |
| `headSync.unit.test.tsx` | 1 | Synthetic router (code-based `createRoute`, memory history, no auth/tenant providers needed): initial deepest-match title applied, `router.navigate` updates `document.title`, **exactly one `<title>`** after each navigation, headless route falls back to the root title |

Real-route `head` content is asserted by the sweep; materialisation
(React 19 hoisting) by the synthetic tree — the split is deliberate, noted
in the test's module JSDoc.

## Source Files

| File | Key symbols |
|---|---|
| `routes/-head.ts` | `baseTitle`, `pageHead` — title helpers (dash prefix, codegen-ignored) |
| `routes/__root.tsx` | root `head` + `<HeadContent />` above `<Outlet />` |
| `routerContext.ts` | `AppRouterContext.tenant?` — optional tenant for titles |
| `main.tsx` | passes `{ queryClient, tenant }`; boot-time title line removed |
| `index.html` | static `<title>frontend</title>` pre-mount bridge |
| `routes/index.tsx`, `_authenticated/dashboard.tsx`, `_authenticated/unauthorized.tsx`, `_authenticated/_admin/users/index.tsx`, `_authenticated/_admin/users.invite.tsx` | per-route `head` declarations |

Every file above carries a `// Wiki:` header line pointing back to this
page. Keep this filename stable — if the page is renamed, those code
pointers need updating too.

## Conventions Established

- **Declarative `head` per route** — never a matches scan or registry
  lookup (the retired `RootLayout` pattern in the reference app).
- **Router context in `head` arrives via `match.context`** — there is no
  `context` prop on `AssetFnContextOptions`.
- **Self-contained page titles** — deepest match wins, so compose the full
  `"<page> · <tenant>"` per page; the root title is the no-head fallback.
- **New context fields are optional** (`tenant?`) — existing call sites
  must keep typechecking.
- **`<HeadContent />` in the root route is mandatory** — `head()` returns
  tags; `HeadContent` materialises them.

## Related Pages

- [Route Loaders and Pending States](Routing-Planned-Route-Loaders) — the
  same router context, extended by this feature
- [File-Based Routing](File-Based-Routing) — per-route API table, dash-prefix
  rule
- [Side-Nav Registry](Routing-Planned-Side-Nav-Registry) — one
  `staticData` consumer; shipped, projecting `router.routesById` (not
  `matches` — a menu needs the whole tree)
- [Breadcrumbs](Routing-Planned-Breadcrumbs) — the third `staticData`
  consumer; shipped, projecting `matches` (the current branch only)
