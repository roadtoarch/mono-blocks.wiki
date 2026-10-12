---
type: Reference
title: Catch-All Branded 404
description: Implemented branded not-found handling in frontend_old — in-shell catch-all route, shell-supplying root fallback, and the empirically proven rendering positions of notFoundComponent
last_updated: '2026-10-11'
---

# Catch-All Branded 404

**Status: Implemented** in `frontend_old` — tsc clean, eslint clean, route
regen clean (0 warnings), 243/243 vitest tests passing (31 files; 10 new
for this feature). This page was originally a planned stub; the filename
keeps its `Routing-Planned-` prefix because the wiki updates stubs in
place (code → test → document). All paths below are under
`frontend_old/src/`.

## How It Works

One branded page, **two rendering paths** — this duality is the whole
feature:

```text
Unknown URL (/definitely-not-a-page, /users/unknown-section)
  → _authenticated/$.tsx catch-all MATCHES (a real route)
  → AuthenticatedLayout renders the AppShell normally
  → NotFoundPage inside the shell, full nav

Explicit `throw notFound()` (e.g. flag-gated /users with the flag off)
  → no match — root notFoundComponent renders
  → NotFoundFallback (auth-aware) → <AppShell><NotFoundPage /></AppShell>
  → same branded page, shell supplied BY THE FALLBACK
     (parent layouts do NOT stay mounted — see doctrine below)
```

**The page** — `pages/NotFoundPage/index.tsx` — is the single not-found
UI for both paths (markup in `pages/` per the routes/pages doctrine):
Carbon `Tile`, tenant-branded copy ("…does not exist in
{tenant.displayName}") via `useTenant`, and a primary `Button as={Link}`
to `/dashboard`.

**The catch-all** — `routes/_authenticated/$.tsx`:

```typescript
export const Route = createFileRoute('/_authenticated/$')({
  head: ({ match }) => pageHead('Page not found', match.context),
  component: NotFoundPage,
});
```

Route id `/_authenticated/$` (per `routeTree.gen.ts`, child of the
`_authenticated` layout). Static routes always outrank a catch-all, so
real pages (`/dashboard`, `/users/invite`, …) are unaffected, and the
`_authenticated` guard still runs first: unauthenticated hits redirect to
sign-in instead of seeing a 404.

**The root fallback** — `routes/__root.tsx` — keeps its auth-aware
branches (unauthenticated → `signinRedirect()`; loading → overlay;
not-authenticated-yet → null) and the authenticated branch now wraps the
page in the shell:

```typescript
return (
  <AppShell>
    <NotFoundPage />
  </AppShell>
);
```

`__root.tsx` imports `components/layouts/AppShellRouter` — the
tenant-layout-aware shell and the **non-deprecated** path
(`_authenticated.tsx` still imports the deprecated `components/AppShell`
re-export shim; same component, new code should use `AppShellRouter`).

### ⚠ Deviation from the stub

The stub said **`_authenticated.$.tsx`** (flat file beside the folder).
Shipped as **`_authenticated/$.tsx`** — *inside* the `_authenticated/`
folder. With folder-based nesting, children of a layout live in the
layout's same-named folder, so the catch-all does too. Same route id
(`/_authenticated/$`), but migrators copying the stub's path literally
would put the file in the wrong place.

## 🧪 Key Doctrine — Where `notFoundComponent` Actually Renders

Empirically proven (tests below), because the stub's assumptions were
half right:

1. **An explicit `throw notFound()` from a `beforeLoad` renders the
   owning `notFoundComponent` IN PLACE OF THE MATCHED SUBTREE — parent
   layout components do NOT stay mounted.** Evidence: before the fix, the
   flag-off `/users` full-router render showed the branded page with
   **zero** shell banners. The stub's instruction to wrap the
   authenticated branch in `AppShell` is therefore **required, not
   redundant** — the fallback must supply its own shell.
2. **Unknown URLs hit the splat catch-all — a REAL match**, so
   `AuthenticatedLayout` renders the AppShell normally. Tests assert
   **exactly one** `role="banner"` named `"<tenant> application shell"`
   (TopNavLayout/SideNavLayout `Header` aria-label).
3. **Static routes outrank the catch-all** — `/users/invite`,
   `/dashboard` unaffected (their suites stayed green).
4. The stub's "the root fallback JSDoc claims AppShell but doesn't" drift
   is resolved the other way: **JSDoc corrected AND code wrapped** — no
   drift remains.

## Test-Wiring Gotchas

- **Codegen lazy-wraps route components** — `Route.options.component`
  identity assertions fail (`[Function Lazy]`); assert presence
  (`toBeDefined()`) plus rendering, not identity. This is why the
  catch-all wiring test checks `component`/`head` presence and lets the
  render tests prove it is the branded page.
- **`TopNavLayout` shell has no router hooks** → renders outside a
  `RouterProvider` fine. But `NotFoundPage`'s `Button as={Link}` needs
  router context → direct fallback tests **partial-mock
  `@tanstack/react-router`** (`importOriginal` spread, stub only `Link`
  as a plain `<a>`) — same family as the users-layout `Outlet` stub
  pattern from Route Feature Flags.
- **Full-router tests mirror production wrap order** —
  `<TenantProvider value={tenant}><RouterProvider
  router={createAppRouter(ctx, { history: createMemoryHistory(...) })} /></TenantProvider>`
  with `react-oidc-context` mocked (`useAuth: () => mockAuth()`); the
  top-nav shell reads theme fields, so the tenant fixture is full.

## Tests (+10 → 243/243)

| Suite | Tests | What it proves |
|---|---|---|
| `pages/NotFoundPage/index.unit.test.tsx` (new) | 2 | Heading + tenant branding ("does not exist in Forest"); dashboard link href `/dashboard` |
| `routes/_authenticated/$.unit.test.tsx` (new) | 3 | Wiring (`component`/`head` defined); unknown URL `/definitely-not-a-page` → branded page inside **exactly one** shell; nested unknown URL `/users/unknown-section` → same |
| `routes/__root.unit.test.tsx` (new) | 4 | Authenticated fallback → branded page + exactly one shell; unauthenticated → `signinRedirect()` called, no page; loading → overlay; **flag-off `/users` through the real router → branded page + exactly one shell** (the empirical proof of doctrine #1) |
| `routes/-head.unit.test.ts` (extended) | +1 | `[NotFoundRoute, 'Page not found · Forest']` head sweep entry |

## Source Files

| File | Key symbols |
|---|---|
| `pages/NotFoundPage/index.tsx` | `NotFoundPage` — branded tile, `useTenant`, dashboard `Link` |
| `routes/_authenticated/$.tsx` | catch-all `Route` (id `/_authenticated/$`) — `head` + `component` |
| `routes/__root.tsx` | `NotFoundFallback` — AppShell-wrapping authenticated branch, `notFoundComponent` wiring |
| `routes/__root.unit.test.tsx` | 4 tests incl. the flag-off real-router doctrine proof |
| `routes/_authenticated/$.unit.test.tsx` | 3 tests — wiring + in-shell render (flat & nested unknown URLs) |
| `pages/NotFoundPage/index.unit.test.tsx` | 2 tests — branding + dashboard link |
| `routes/-head.unit.test.ts` | `NotFoundRoute` head sweep entry |

Every route/page file above carries a `// Wiki:` header line pointing
back to this page. Keep this filename stable — if the page is renamed,
those code pointers need updating too.

## Conventions Established

- **Branded 404 is one page with two hosts** — the catch-all for unknown
  URLs (shell from the layout), the root fallback for `throw notFound()`
  (shell supplied by the fallback itself).
- **A `notFoundComponent` must supply its own shell** — thrown
  `notFound()` unmounts the matched subtree, parent layouts included.
- **Catch-alls live inside the layout's folder** (`_authenticated/$.tsx`),
  not beside it.
- **Assert presence, not identity, for codegen-wrapped components** —
  render tests prove what rendered.
- **Partial-mock the router package when a page needs `Link` outside a
  `RouterProvider`** — stub only `Link`, keep everything else real.

## Related Pages

- [Route Feature Flags](Routing-Planned-Route-Feature-Flags) — the
  flag-off `notFound()` that motivated doctrine #1; its gate now surfaces
  as this branded page
- [Head and Doc-Title Sync](Routing-Planned-Head-Doc-Title-Sync) — the
  catch-all's `head:` ("Page not found") rides the same `pageHead` API
- [File-Based Routing](File-Based-Routing) — naming conventions (splat
  `$.tsx`), per-route API table
- [Route Error Component](Routing-Planned-Route-Error-Component) — the
  sibling boundary: thrown *errors* land in `errorComponent`, thrown
  *not-found markers* land here

## References

- Behavioral reference: `NotFoundRedirect` in
  `nr-waste-plus/frontend/src/routes/routeTree.tsx`
- Former bare-div state (removed): "Content Not Found" `<div>` in
  `__root.tsx` — superseded by `NotFoundPage`
