---
type: Reference
title: validateSearch with Zod
description: Implemented typed, validated search params in frontend_old — Standard Schema zod on the users index route, the loaderDeps loader seam, and headless URL tests
last_updated: '2026-10-21'
---

# validateSearch with Zod

**Status: Implemented** in `frontend_old` — tsc clean, eslint clean, route
regen clean (0 warnings), 233/233 vitest tests passing (28 files; 6 new for
this feature — the users index suite grew 5 → 11). This page was originally
a planned stub; the filename keeps its `Routing-Planned-` prefix because the
wiki updates stubs in place (code → test → document). All paths below are
under `frontend_old/src/`.

## How It Works

The users index route — the stub's designated first target — carries the
schema, validation, and the loader seam:

```typescript
// frontend_old/src/routes/_authenticated/_admin/users/index.tsx
const usersSearchSchema = z.object({
  page: z.number().int().min(1).default(1).catch(1),
});

export const Route = createFileRoute('/_authenticated/_admin/users/')({
  validateSearch: usersSearchSchema,
  // Typed search reaches loaders as `deps`: in this router version loaders
  // get no direct `search` — `loaderDeps` runs right after validation and
  // its output is hashed into the match id, so `?page=2` both types the
  // value and re-runs the loader for that page.
  loaderDeps: ({ search }) => ({ page: search.page }),
  loader: ({ context: { queryClient }, deps }) =>
    queryClient
      .query({ ...usersQueryOptions(deps.page - 1, DEFAULT_PAGE_SIZE), staleTime: 'static' })
      .catch(redirectOnUnauthorized),
  errorComponent: UsersLoadError,
  head: ({ match }) => pageHead('Users', match.context),
  component: UsersPage,
});
```

- **Standard Schema is native** — `SearchValidator` includes
  `StandardSchemaValidator` in router-core v1.171.35 (the installed
  `@tanstack/react-router` is v1.170.42), and zod 3.25.76
  implements `~standard`. The schema goes straight into `validateSearch`:
  **no `@tanstack/zod-adapter`** (or any adapter package) — confirmed
  absent from `package.json`.
- **No `z.coerce` needed** — the router's `defaultParseSearch` is
  `parseSearchWith(JSON.parse)`: `?page=2` arrives as the number `2`, and
  letter-starting values (`?page=oops`) stay strings. A plain `z.number()`
  is correct.
- **`page` is 1-based in the URL, 0-based in the API** — the loader maps
  with `deps.page - 1`.
- **`.default(1)`** makes the param optional for `<Link>`/`navigate`
  callers (`/users` needs no `search` prop) and the default is *not*
  injected into the URL (`location.href` stays `/users`).
- **`.catch(1)`** normalises anything a hand-edited URL throws at us
  (`?page=0`, `?page=oops`) to page 1 instead of failing navigation — the
  schema never throws, so a `SearchParamError` fallback never fires.
- **Unknown params are tolerated** — router `search.strict` defaults to
  `false` (`this.options.search?.strict`, optional chain → falsy).
- Validation runs **per match, parent → child**
  (`validateSearch(route.options.validateSearch, { ...parentSearch })` in
  router-core `router.js`); the URL's raw parsed values are the input.
- **`beforeLoad` DOES receive typed search** (`BeforeLoadContextOptions
  extends FullSearchSchemaOption`) — gates can read it. **Components read
  via `Route.useSearch()`** (the stub's `Route.useValidatedSearch()` is not
  a real API — see deviation 5).

## ⚠ Deviations from the Stub's Target Design

Each is deliberate; the stub's pseudo-code was written against a different
assumption than what shipped.

1. **Loader search access is `loaderDeps`/`deps`, not `search`** (version
   constraint). `LoaderFnContext` has no `search` field — neither in its
   type nor in the runtime loader context — in the installed router
   (`@tanstack/react-router` v1.170.42 over `@tanstack/router-core`
   v1.171.35). The typed-search-to-loader seam is
   `loaderDeps: ({ search }) => ({ … })` → the loader reads `deps`.
   `loaderDeps` runs right after validation during match construction and
   its output is JSON-hashed into the match id
   (`matchId = route.id + interpolatedPath + loaderDepsHash`), so a search
   change creates a new match and **re-runs the loader** — the correct
   pagination invalidation semantics for free. The stub's
   `loader: ({ context, search })` is wrong for this version.
2. **The `q` field was NOT shipped.** The stub's schema carried
   `q: z.string().optional().catch(undefined)`, but no search/filter UI or
   API consumer exists — a schema field nothing reads is speculative. Add
   it when the filter UI lands.
3. **`createAppRouter` gained an optional `{ history }` param** — a
   test-only seam (`options?: { history?: RouterHistory }`, passed through
   as `history: options?.history`) so tests can drive real URL strings
   (query strings included) headlessly with `createMemoryHistory`.
   Production callers are unchanged: `main.tsx` still calls
   `createAppRouter({ queryClient, tenant })`.
4. **No zod adapter package** — Standard Schema is native to this router
   version (deviation 1's cousin); the stub's "add `zod` if absent" step
   needed no companion adapter.
5. **`Route.useValidatedSearch()` is not a real API** — the real hook is
   `Route.useSearch()` (validated output, since `validateSearch` runs
   before render). The stub cited a phantom method.

## Tests (+6 → 233/233)

`routes/_authenticated/_admin/users/index.unit.test.tsx` grew 5 → 11
tests. Loader tests now take `deps: { page }` (the old `search` shape
never existed on loaders). The URL suite runs headless through a real
router — `createAppRouter(ctx, { history: createMemoryHistory({ initialEntries: [url] }) })`
plus `await router.load()` — asserting validated search via
`router.state.matches.find(m => m.routeId === '/_authenticated/_admin/users/')?.search`:

| Suite | Tests | What it proves |
|---|---|---|
| Loader | 4 | First page at 0/20; **maps the URL page (1-based) → API index (0-based)**; cache-hit → single request; 401 → redirect |
| Wiring | 3 | `Route.options.validateSearch` defined (Standard Schema, no adapter); `Route.options.loaderDeps?.({ search: { page: 2 } })` → `{ page: 2 }`; errorComponent wiring |
| URL (with and without querystrings) | 4 | `/users` → search `{ page: 1 }`, `href` stays `/users` (default not injected), loader fetched index 0 · `/users?page=2` → typed `{ page: 2 }`, `href` `/users?page=2`, fetched index 1 · `/users?page=oops` → normalised to `{ page: 1 }` instead of failing navigation · typed `router.navigate({ to: '/users', search: { page: 3 } })` → `href === '/users?page=3'`, fetched index 2 |

## Source Files

| File | Key symbols |
|---|---|
| `routes/_authenticated/_admin/users/index.tsx` | `usersSearchSchema`, `validateSearch`, `loaderDeps`, `deps`-based loader (route id `…/users/`) |
| `router.tsx` | `createAppRouter(context, options?)` — optional `{ history }` test seam |
| `routes/_authenticated/_admin/users/index.unit.test.tsx` | 11 tests — loader via `deps`, wiring assertions, the 4 URL tests |

The first file carries a `// Wiki:` header line pointing back to this
page. Keep this filename stable — if the page is renamed, that code
pointer needs updating too.

## Conventions Established

- **Schemas go straight into `validateSearch`** — Standard Schema native,
  zod direct; no adapter package, ever.
- **Loaders read typed search via `loaderDeps` → `deps`** — never
  `search` on the loader context (it does not exist in this version); the
  deps hash gives search-driven loader invalidation for free.
- **URL params are human-facing (1-based), API params are not** — the
  conversion lives in `loaderDeps`/loader, not in the page.
- **Defaults stay out of the URL; `.catch()` absorbs garbage** — a
  hand-edited URL must never break navigation.
- **`q` (and any filter state) joins the schema when the UI that reads it
  lands** — no speculative fields.
- **Headless URL tests drive a real router with memory history** — the
  optional `{ history }` param on `createAppRouter` is the seam.

## Related Pages

- [Route Loaders and Pending States](Routing-Planned-Route-Loaders) — the
  loader `deps` seam and match-id invalidation sit on top of this feature
- [Redirect Hardening](Routing-Planned-Redirect-Hardening) — the persisted
  redirect target keeps its search string; this schema re-parses it after
  login
- [File-Based Routing](File-Based-Routing) — per-route API table
  (`validateSearch`, `loaderDeps`), execution order
- [Side-Nav Registry](Routing-Planned-Side-Nav-Registry) — next consumer
  of typed search (filter state in the URL)

## References

- Restore path this composes with: `frontend_old/src/pages/LandingPage/index.tsx`
  (wired by `routes/index.tsx`), `-redirectStorage.ts`
- Reference passthrough (the pattern upgraded here):
  `nr-waste-plus/frontend/src/routes/guards/withPersistentRedirect.tsx`
