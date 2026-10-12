---
type: Reference
title: Per-Route errorComponent
description: Implemented error boundaries in frontend_old — global defaultErrorComponent (GlobalErrorPage), per-route override on users, and the message-extraction ladder
last_updated: '2026-10-10'
---

# Per-Route errorComponent

**Status: Implemented** in `frontend_old` — tsc clean, eslint clean, 207/207
vitest tests passing (25 files). This page was originally a planned stub; the
filename keeps its `Routing-Planned-` prefix because the wiki updates stubs in
place (code → test → document). All paths below are under `frontend_old/src/`.

## How It Works

```text
error thrown anywhere (loader, render)
  → nearest route errorComponent (per-route override)
      none → defaultErrorComponent = GlobalErrorPage   router.tsx
  → renders inside parent layout's <Outlet /> (chrome preserved)
  → "Try again" / "Retry" → router reset() → clear error, re-run failed loader
```

Two tiers — a global default, plus per-route overrides where recovery differs:

1. **Global default** — `pages/GlobalErrorPage/index.tsx`, wired as
   `defaultErrorComponent` in `router.tsx` `createAppRouter`.
2. **Per-route override** — the users index route only
   (`routes/_authenticated/_admin/users/index.tsx` sets
   `errorComponent: UsersLoadError`). The dashboard route deliberately stays
   on the global default: a failed `/api/me` has no page-local recovery, so
   the full-page boundary with retry is the right answer.

## The Global Default — `pages/GlobalErrorPage/index.tsx`

Full-page Carbon `Tile` centered in the viewport (mirrors the LandingPage
auth-error tile styling):

- **Message ladder** — `extractErrorMessage` (see below) renders the caught
  error as human copy.
- **"Try again"** `Button` calls the router's `reset`, which clears the error
  and re-runs the failed loader (or re-renders the crashed component).
- **Stack trace** — a `<pre>` rendered only when `import.meta.env.DEV`; prod
  builds show the message only.
- **Nesting** — for routes under a layout (e.g. `_authenticated`) it renders
  inside the parent layout's `<Outlet />`, so the AppShell never disappears.

### The Ladder — `pages/GlobalErrorPage/extractErrorMessage.ts`

Ported from the reference app's `pages/GlobalError`:

| Order | Source |
|---|---|
| 1 | `Error.message` for `Error` instances |
| 2 | The value itself for string throws |
| 3 | `statusText ?? message` for objects carrying those fields |
| 4 | Static fallback — "An unexpected error has occurred. Please try again later." |

Two deliberate module/design decisions:

- **Own module, not re-exported from `index.tsx`** — the per-route UI shares
  the ladder via `../GlobalErrorPage/extractErrorMessage`, but re-exporting a
  function alongside the component would trip the
  `react-refresh/only-export-components` rule (same family as the
  route-file export rule in [File-Based Routing](File-Based-Routing)).
- **`??`, not `||`** — the repo's `@typescript-eslint/prefer-nullish-coalescing`
  lint rule forbids `||`. Semantic consequence, accepted and documented: an
  **empty-string** `statusText` is returned as-is instead of falling through
  to `message` (empty string is not nullish).

## The Per-Route Override — users

`UsersLoadError` is exported from `pages/UsersPage/index.tsx` (the page module
owns the error UI, consistent with the pages-split doctrine) and wired on the
route:

```typescript
// frontend_old/src/routes/_authenticated/_admin/users/index.tsx
export const Route = createFileRoute('/_authenticated/_admin/users/')({
  loader: /* ... */,
  errorComponent: UsersLoadError,
  component: UsersPage,
});
```

The component is a compact `ActionableNotification` replacing the table area —
users keep the page shell when only the list failed:

```typescript
<ActionableNotification
  inline
  kind="error"
  role="alert"
  title="Failed to load users"
  subtitle={extractErrorMessage(error)}
  lowContrast
  hideCloseButton
  actionButtonLabel="Retry"
  onActionButtonClick={reset}
/>
```

**Carbon 1.118 API note:** `InlineNotification` no longer accepts
`actionButtonLabel`/`onActionButtonClick` — that action-button API moved to
`ActionableNotification`. `role="alert"` is chosen over the component's
default `alertdialog` role to avoid the focus wrap.

## Code-Splitting Gotcha

`autoCodeSplitting` wraps a route file's `component` **and**
`errorComponent` references in a `Lazy` dynamic-import wrapper. In tests,
`Route.options.errorComponent` is therefore the wrapper, not the component
itself. Doctrine:

- assert **wiring** on the route — `expect(Route.options.errorComponent).toBeDefined()`
- test **behavior** by importing the exported component from its page module
  (`import { UsersLoadError } from '../../pages/UsersPage'`)

This is the same reason route components must be exported (the splitter
injects `lazyRouteComponent` into non-exported components); see
[File-Based Routing](File-Based-Routing).

## Deliberate Scope Decision: No Error-Code Map

The stub's step 3 ("map API error codes to human copy in one module") was
**not** built. The ladder already covers the app's `HttpError` messages —
`/path failed with status N` (built in `http/types.ts`) reaches the user via
`Error.message` — so a separate code→copy module added indirection without
copy worth showing. Treat it as a future extension if product copy demands
per-status text, not a gap.

## Tests

| Suite | Tests | What it proves |
|---|---|---|
| `pages/GlobalErrorPage/extractErrorMessage.unit.test.ts` | 5 | Ladder: `Error.message`, string pass-through, `statusText` first, `statusText` undefined → `message`, unknown value → fallback |
| `pages/GlobalErrorPage/index.unit.test.tsx` | 3 | Extracted message rendered + "Try again" click → `reset` once; fallback copy for non-Error; stack trace shown in dev |
| `pages/UsersPage/index.unit.test.tsx` | 2 | First colocated test in UsersPage — retry click → `reset` once; fallback copy for non-Error throw |
| `router.unit.test.tsx` | (added) | `router.options.defaultErrorComponent === GlobalErrorPage` |
| `routes/_authenticated/_admin/users/index.unit.test.tsx` | (added; moved in the layout/index split) | Route declares an `errorComponent` (wiring assertion — see the code-splitting gotcha) |

## Source Files

| File | Key symbols |
|---|---|
| `router.tsx` | `createAppRouter` — `defaultErrorComponent: GlobalErrorPage` |
| `pages/GlobalErrorPage/index.tsx` | `GlobalErrorPage` — full-page boundary, retry, dev-only stack |
| `pages/GlobalErrorPage/extractErrorMessage.ts` | `extractErrorMessage` — the message ladder |
| `routes/_authenticated/_admin/users/index.tsx` | `errorComponent: UsersLoadError` wiring |
| `pages/UsersPage/index.tsx` | `UsersLoadError` — inline notification replacing the table area |

Every file above carries a `// Wiki:` header line pointing back to this
page. Keep this filename stable — if the page is renamed, those code
pointers need updating too.

## Conventions Established

- A **global error default plus per-route overrides**: override only when
  recovery differs (keep the shell) — the dashboard stays on the default.
- **Error UI lives in the page module** (`UsersLoadError` in
  `pages/UsersPage`), wired by the route file — same routing/presentation
  split as components.
- **Share error helpers via a sibling module, not a component re-export** —
  `react-refresh/only-export-components` forbids function exports next to
  components.
- **Test wiring on the route, behavior on the page** — the code-splitter's
  `Lazy` wrapper makes `Route.options.errorComponent` unsuitable for
  behavior assertions.

## Related Pages

- [Route Loaders and Pending States](Routing-Planned-Route-Loaders) — what
  throws into these boundaries
- [File-Based Routing](File-Based-Routing) — lifecycle order, export rule,
  code-splitting
- [Redirect Hardening](Routing-Planned-Redirect-Hardening) — the other
  rendered error surface (LandingPage auth-error tile)
