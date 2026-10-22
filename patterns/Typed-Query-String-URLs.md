---
type: Pattern
title: Typed Query-String URLs
description: Make the query string a type-safe contract in TanStack Router with a zod schema, validateSearch, loaderDeps, and typed Link/navigate writers
last_updated: '2026-10-21'
---

# Pattern: Typed Query-String URLs

> **Type:** Pattern
> **Domain:** Routing / Frontend
> **Applies to:** TypeScript, TanStack Router v1.170+, `zod` 3.25+
> **Enforced by:** Code review
> **Last updated:** 2026-10-21
> **Status:** Current

## Overview

The query string is part of a route's public interface. This page shows how to make it a typed one: a zod schema declares the contract, `validateSearch` enforces it on every navigation, and `useSearch`, `loaderDeps`, `beforeLoad`, `<Link>`, and `navigate()` all read and write that same contract.

## Purpose

An untyped query string is a bug factory. It breaks in four ways, and none of them announce themselves:

| How it breaks | What happens |
|---|---|
| A hand-edited URL | Someone types `?page=oops`. The code does `Number(search.page)` and gets `NaN`, or does `search.page - 1` and gets `NaN`, and the list renders an empty table with no error. |
| A shared link | A colleague pastes `?page=2` into Slack. The recipient lands on page 2 — but only because the code happened to read the right key. Nothing in the type system says so. |
| Browser Back / Forward | The URL changes but the component state does not, or the component state changes but the URL does not. Now the two disagree and the user is on a page the URL does not describe. |
| A bookmark | A bookmark saved six months ago points at `?filter=archived`. The filter was renamed. The bookmark now silently shows the unfiltered list, and nobody notices for a week. |

Each of these is a missing type. If the query string were a function signature — names, types, optionality, defaults — then `?page=oops` would be a compile-time-impossible value at every call site that writes it, and a runtime-normalised value at every site that reads it.

That is the whole idea: **the query string is a function signature, so type it like one.**

## Scope

In scope:

- Declaring the search schema and wiring it into `validateSearch`.
- Reading validated search in components, loaders, and `beforeLoad` gates.
- Writing search from `<Link>`, `navigate()`, `redirect()`, and `router.buildLocation()`.
- The `loaderDeps` → `deps` seam and why it is the only way a loader sees typed search.
- Defaults, garbage handling, and strictness.
- Preserving the query string across a login round trip.
- Bridging a validated URL search into an HTTP request.
- Headless testing of real URL strings.

Out of scope: path parameters, route layout, and data-fetching strategy. Path params have their own rules; see the router guide linked under [Related patterns](#related-patterns).

## Version baseline

Every API on this page was checked against the router installed in this repository:

| Package | Installed version |
|---|---|
| `@tanstack/react-router` | 1.170.42 |
| `@tanstack/router-core` | 1.171.35 |
| `zod` | 3.25.x |

Three facts about that baseline shape the rest of the page, and each was verified against the installed source rather than assumed:

1. **Standard Schema is native.** `validateSearch` accepts any object with a `~standard` property, a `parse` method, or a plain function. A zod schema goes straight in — **no `@tanstack/zod-adapter`, no adapter package of any kind**.
2. **No `z.coerce` needed.** The router's `defaultParseSearch` is `parseSearchWith(JSON.parse)`, and its `decode` step already turns `?page=2` into the number `2`. A letter-starting value such as `?page=oops` stays the string `'oops'`. A plain `z.number()` is the correct schema.
3. **Loaders have no `search` field.** `LoaderFnContext` has no `search` in its type and none at runtime. The typed-search-to-loader seam is `loaderDeps` → `deps`. Section 6 covers why.

The in-repo record of this work is [validateSearch with Zod](Routing-Planned-Validate-Search-Zod). Read it alongside this page if you want the commit-level history.

## 1. The three-layer model

Typed search has exactly three layers. Each layer has one job, and skipping a layer is how the pattern breaks.

```mermaid
flowchart TD
    A["Schema (zod)<br/>the contract"] --> B["validateSearch on the route<br/>the enforcement point"]
    B --> C1["Route.useSearch()<br/>components read it"]
    B --> C2["loaderDeps → deps<br/>loaders read it"]
    B --> C3["beforeLoad gates<br/>they read it"]
    B --> C4["Link / navigate / redirect<br/>they write it"]
```

**Layer 1 — the schema.** A zod object that names every query parameter, its type, whether it is optional, and what happens when the URL carries garbage.

**Layer 2 — `validateSearch`.** The route hands the schema to the router. The router runs it on every match, parent → child, against the raw parsed URL values. The result is the *validated* search object. Every consumer downstream sees the validated shape, never the raw one.

**Layer 3 — the consumers.** Four kinds, and they all read the same validated object:

| Consumer | How it reads the validated search |
|---|---|
| A component | `Route.useSearch()` |
| A loader | `loaderDeps: ({ search }) => ({ ... })` → the loader reads `deps` |
| A `beforeLoad` gate | `beforeLoad: ({ search }) => { ... }` |
| A writer | `<Link search={...} />`, `navigate({ search })`, `redirect({ search })` |

The important property: **the schema is declared once.** The `<Link>` that writes `page: 2`, the loader that reads `deps.page`, and the component that renders `search.page` cannot disagree, because all three are projections of the same zod object.

## 2. Declaring the schema

### 2.1 The canonical route file

This is the real file, verbatim. It is the reference implementation for everything that follows.

```typescript
// frontend_old/src/routes/_authenticated/_admin/users/index.tsx:1-45
import { createFileRoute } from '@tanstack/react-router';
import { z } from 'zod';

import { pageHead } from '../../../-head';
import { redirectOnUnauthorized } from '../../../-loaderRedirect';
import { usersQueryOptions } from '../../../../api/users';
import { UsersLoadError, UsersPage } from '../../../../pages/UsersPage';

/** Default page size — enough for tenants with dozens of users. */
const DEFAULT_PAGE_SIZE = 20;

/**
 * Search schema for the users list — passed straight to `validateSearch`
 * (the router accepts any Standard Schema, zod included: no adapter).
 *
 * `page` is 1-based in the URL (human-friendly), 0-based in the API.
 * `.default(1)` makes the param optional for `<Link>`/`navigate`
 * callers (`/users` needs no `search` prop); `.catch(1)` normalises
 * anything a hand-edited URL throws at us (`?page=0`, `?page=oops`) to
 * page 1 instead of failing navigation.
 */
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
  // In-place error UI: an inline notification in the table area beats a
  // full-page reset when only the list failed to load.
  errorComponent: UsersLoadError,
  head: ({ match }) => pageHead('Users', match.context),
  component: UsersPage,
});
```

Read the schema line by line, because every modifier in it is doing a job:

```typescript
// frontend_old/src/routes/_authenticated/_admin/users/index.tsx:25-27
const usersSearchSchema = z.object({
  page: z.number().int().min(1).default(1).catch(1),
});
```

- `z.number()` — the URL carries a number. No `z.coerce`, because the router already parsed `?page=2` into the number `2`.
- `.int()` — a page is a whole number. `?page=1.5` is a hand-edit and should be normalised, not honoured.
- `.min(1)` — page 0 is not a page. The URL is 1-based; the API is 0-based. The conversion happens in the loader, never in the URL.
- `.default(1)` — the param is **optional** for writers. `<Link to="/users">` compiles with no `search` prop at all. The default is *not* injected into the URL: `location.href` stays `/users`.
- `.catch(1)` — the param is **total** for readers. Anything the URL throws at us (`?page=0`, `?page=oops`, `?page=-3`) becomes page 1 instead of failing the navigation.

### 2.2 A fuller schema

The users schema has one field. A real list route usually has four or five. The same idea, extended — **illustrative**, not from the repository:

```typescript
// Illustrative — a richer list schema showing each modifier in isolation.
import { z } from 'zod';

const equipmentSearchSchema = z.object({
  // A defaulted number: optional for writers, always a number for readers.
  page: z.number().int().min(1).default(1).catch(1),

  // A defaulted enum: the writer may omit it; the reader always gets a
  // valid member of the union, never an arbitrary string.
  sort: z.enum(['name', 'updatedAt', 'status']).default('name').catch('name'),

  // An optional string: absent is a legitimate state, so it is NOT
  // defaulted. `undefined` means "no filter", which is different from
  // "filter for the empty string". The `.catch(undefined)` matters:
  // `?q=` reaches the schema as the empty string, and without the catch
  // that is a validation failure, not an absent filter.
  q: z.string().min(1).optional().catch(undefined),

  // A nullable field: the filter may be explicitly cleared. `null` and
  // `undefined` are different states, so `.nullable()` and not `.optional()`.
  assignedTo: z.string().min(1).nullable().optional().catch(undefined),

  // A boolean that is total: a hand-edited `?active=maybe` must not break
  // the route, so the catch value is the safe default.
  active: z.boolean().default(true).catch(true),
});

export const Route = createFileRoute('/_app/equipment/')({
  validateSearch: equipmentSearchSchema,
  loaderDeps: ({ search }) => ({
    page: search.page,
    sort: search.sort,
    q: search.q,
    assignedTo: search.assignedTo,
    active: search.active,
  }),
  component: EquipmentListPage,
});
```

Two rules fall out of that schema:

**Rule 1 — every field carries a total fallback.** A `.catch(...)` is not optional politeness. Without it, `?page=oops` throws a `SearchParamError` during match construction and the route falls into its error boundary. With it, the URL is untrusted input that gets normalised rather than obeyed.

**Rule 2 — the schema carries no field that nothing reads.** A `q` field that no filter UI and no API consumer uses is speculation; it becomes a promise you have to keep. Add the field when the consumer lands.

### 2.3 What the schema buys you at the type level

The router derives two types from the schema: the **input** type (what a writer must supply) and the **output** type (what a reader gets). This is the mechanism behind `.default()`:

| Schema field | Input type (writers) | Output type (readers) |
|---|---|---|
| `page: z.number().default(1)` | `page?: number` — optional | `page: number` — always present |
| `q: z.string().optional()` | `q?: string` — optional | `q?: string` — may be absent |
| `range: z.enum(['7d', '30d'])` | `range` — required, one of the enum members | `range` — required, one of the enum members |

Consequences at the call site, all verified against the installed router's types:

```tsx
// Illustrative — the three shapes a writer can produce.
<Link to="/equipment" />                                // OK  — every param is optional
<Link to="/equipment" search={{ page: 3 }} />            // OK  — partial object is fine
<Link to="/equipment" search={{ page: 3, q: 'pump' }} /> // OK  — extra known params fine
<Link to="/equipment" search={{ page: 3, nope: 1 }} />   // TS error — unknown key
```

```tsx
// Illustrative — a route whose search param has NO default.
<Link to="/reports" search={{ range: '30d' }} /> // OK
<Link to="/reports" />                          // TS error: Property 'search' is missing
<Link to="/reports" search={{ range: '1y' }} />  // TS error: '1y' is not '7d' | '30d' | '90d'
```

That is the contract enforced at compile time: a writer cannot omit a required param, cannot invent a param, and cannot pass a value outside the enum.

## 3. Reading search

There are four ways to read validated search, and picking the wrong one is the most common mistake in this area.

### 3.1 `Route.useSearch()` — the component's own search

This is the hook to reach for inside a route's own component. It is typed against that route's output schema, with no options and no ceremony.

```tsx
// Illustrative — a component rendered by the users index route.
import { Link } from '@tanstack/react-router';

import { Route } from './index';

export function UsersPage() {
  // `page` is `number` — the default has been applied, so there is no
  // `undefined` to guard against.
  const { page } = Route.useSearch();

  return (
    <nav aria-label="Pagination">
      <Link
        to="/users"
        search={(prev) => ({ ...prev, page: prev.page - 1 })}
        aria-disabled={page <= 1}
      >
        Previous
      </Link>
      <span>Page {page}</span>
      <Link to="/users" search={(prev) => ({ ...prev, page: prev.page + 1 })}>
        Next
      </Link>
    </nav>
  );
}
```

`Route.useSearch()` is bound to the route. It takes an optional `select` for narrowing and nothing else — no `from`, no `strict`. There is no `Route.useValidatedSearch()`; that method does not exist in this router version.

### 3.2 `useSearch({ from })` — another route's search

Use this when a component that is *not* the route's own component needs a route's search — a shared pagination component, a sidebar filter, a breadcrumb.

```tsx
// Illustrative — reading the users route's search from a shared component.
import { useSearch } from '@tanstack/react-router';

export function UsersFilterSummary() {
  // `from` is a route ID (the same string `getRouteApi()` takes), not a URL path.
  const { page } = useSearch({ from: '/_authenticated/_admin/users/' });

  return <p>Showing page {page}</p>;
}
```

Route ID or route path — they are different strings in a file-based route tree, and mixing them up is a common compile error. The rule of thumb:

| API | Takes | Example in this repository |
|---|---|---|
| `useSearch({ from })` | route **id** | `/_authenticated/_admin/users/` |
| `getRouteApi(...)` | route **id** | `/_authenticated/_admin/users/` |
| `<Link from=...>` | route **path** (the URL) | `/users` |

### 3.3 `useSearch({ strict: false })` — the loose read

`strict: false` loosens the *type*, not the runtime. It returns the nearest match's search, typed as the merged search schema of every route in the tree, with every property optional.

```tsx
// Illustrative — a shared component that does not know which route it is in.
import { useSearch } from '@tanstack/react-router';

export function BreadcrumbSearchState() {
  // Every property is optional here, because the union spans every route.
  const search = useSearch({ strict: false });

  return <code>{JSON.stringify(search)}</code>;
}
```

Use it in shared chrome — a header, a debug panel — where the route is genuinely unknown. Do not use it to reach a parent's params: `strict: false` gives you *everything, loosely*, not *the parent, precisely*. For the parent, use `from`.

### 3.4 The raw current location

When you need the URL as a string — for analytics, for a copy button, for a "share this view" link — read the location, not the search schema.

```tsx
// Illustrative — reading the raw location.
import { useLocation, useRouterState } from '@tanstack/react-router';

export function CurrentUrl() {
  // `useLocation` re-renders on every navigation.
  const location = useLocation();

  // Or, without re-rendering on unrelated changes:
  const { href, searchStr } = useRouterState({ select: (s) => s.location });

  return <code>{href}</code>; // e.g. "/users?page=2"
}
```

`ParsedLocation` exposes `href` (path + query + hash), `pathname`, `searchStr` (the raw query string including the `?`), `search` (the parsed object), and `hash`. Section 5.4 uses `buildLocation` to build such a string without navigating.

### 3.5 `beforeLoad` gates read the validated search too

`beforeLoad` runs after validation and before the loader. A gate can therefore branch on typed search.

```tsx
// Illustrative — a gate that narrows the URL before the loader runs.
import { createFileRoute, redirect } from '@tanstack/react-router';

import { z } from 'zod';

const reportSearchSchema = z.object({
  range: z.enum(['7d', '30d', '90d']).default('30d').catch('30d'),
});

export const Route = createFileRoute('/reports/')({
  validateSearch: reportSearchSchema,
  beforeLoad: ({ search }) => {
    // `search.range` is typed as the union — no cast, no runtime check.
    if (search.range === '90d' && !canExportLargeRanges()) {
      throw redirect({ to: '/reports/', search: { range: '7d' } });
    }
  },
  component: ReportsPage,
});
```

`beforeLoad` receives typed search because `BeforeLoadContextOptions` extends `FullSearchSchemaOption`. This is the one place where a gate can *rewrite* the query string: throwing a `redirect` with a `search` object replaces it.

## 4. Writing search — the `<Link>` half

### 4.1 The rule that governs every example below

> **A `search` object REPLACES the entire query string. A `search` function UPDATES it.**

The router's own documentation puts it as a wrong/right pair, and the runtime agrees:

```tsx
// WRONG — replaces ALL search params with just { page: 2 }
// (the `?q=pump` filter is silently dropped)
<Link to="/equipment" search={{ page: 2 }}>Page 2</Link>

// CORRECT — preserves existing search params, updates page
<Link to="/equipment" search={(prev) => ({ ...prev, page: 2 })}>Page 2</Link>
```

Read that as: the object form is a **whole new query string**; the function form is a **patch**. If you want "set these, keep the rest", you must use the function form and spread `prev` yourself.

### 4.2 A simple link

```tsx
// Illustrative — a link to the users list.
<Link to="/users">All users</Link>
// href → "/users"
```

No `search` prop, because every param in the users schema has a default. The router's types make the prop optional, and the default is not written into the URL.

### 4.3 A link with a path param and a search param

`params` and `search` are two different things that compose into one href: `params` interpolate into the path, `search` serialises into the query string.

```tsx
// Illustrative — a link to a detail route that also carries a search.
<Link to="/users/$userId" params={{ userId: 'u-42' }} search={{ page: 2 }}>
  Second page of this user
</Link>
// href → "/users/u-42?page=2"
```

The composition rule is fixed: `pathname` + `?query` + `#hash`. Path params never leak into the query string and search params never leak into the path.

### 4.4 A link that omits a defaulted param

```tsx
// Illustrative — the default stays out of the href.
<Link to="/users">Users</Link>
// href → "/users"      (not "/users?page=1")
```

This is the behaviour the repository's own test pins:

```typescript
// frontend_old/src/routes/_authenticated/_admin/users/index.unit.test.tsx:136-145
it('applies the page default when the URL has no query string', async () => {
  listMock.mockResolvedValue({ content: [] });

  const router = await loadAt('/users');

  // The default lives in state only — the URL stays clean.
  expect(router.state.location.href).toBe('/users');
  expect(usersSearch(router)).toEqual({ page: 1 });
  expect(listMock).toHaveBeenCalledWith(0, 20, expect.any(AbortSignal));
});
```

The default lives in the router's state, not in the URL. That keeps the URL short and shareable: `?page=1` says nothing that `/users` does not already say.

### 4.5 A link with the function form — a real page N+1 button

This is the canonical pagination control.

```tsx
// Illustrative — the "next page" button of a paginated list.
import { Link } from '@tanstack/react-router';

import { Route } from './index';

export function UsersPagination() {
  const { page } = Route.useSearch();

  return (
    <nav aria-label="Pagination">
      <Link
        to="/users"
        search={(prev) => ({ ...prev, page: prev.page - 1 })}
        aria-disabled={page <= 1}
      >
        Previous
      </Link>

      <Link to="/users" search={(prev) => ({ ...prev, page: prev.page + 1 })}>
        Next
      </Link>
    </nav>
  );
}
```

What `prev` is, precisely: the current validated search, after the destination route's schema has been applied. For the users route that is `{ page: 1 }` on a fresh load — the default has already been applied, so `prev.page` is a number, never `undefined`.

The resulting hrefs:

| Current URL | Click | Resulting href |
|---|---|---|
| `/users` | Next | `/users?page=2` |
| `/users?page=2` | Next | `/users?page=3` |
| `/users?page=2` | Previous | `/users?page=1` |

### 4.6 A link to a route that requires a param

Two flavours of "requires a param", and they fail differently.

**A path param.** The route declares `/users/$userId`; the writer must supply `userId`.

```tsx
// Illustrative — a required path param.
<Link to="/users/$userId" params={{ userId: 'u-42' }}>
  Ada Lovelace
</Link>
// href → "/users/u-42"
```

Omit `params` and TypeScript rejects the link. There is no default for a path param.

**A search param with no default.** The schema field has no `.default()`, so the input type requires it and the `search` prop itself becomes required.

```tsx
// Illustrative — a required search param.
<Link to="/reports" search={{ range: '30d' }}>
  Last 30 days
</Link>
// href → "/reports?range=30d"
```

Omit the `search` prop and TypeScript rejects the link with `Property 'search' is missing`.

### 4.7 `from` and relative targets

`to="."` and `to="../"` are relative. Their types only resolve if you say which route you are relative to, and that is what `from` is for.

```tsx
// Illustrative — a relative link on the users route.
<Link from="/users" to="." search={(prev) => ({ ...prev, page: 2 })}>
  Page 2 of this list
</Link>
// href → "/users?page=2"
```

`Link`'s `from` takes a route **path** (the URL), while `useSearch`'s `from` takes a route **id**. Section 3.2 has the table.

## 5. Writing search — the imperative half

### 5.1 `navigate` with a complete search object

```tsx
// Illustrative — imperative navigation with a whole query string.
import { useNavigate } from '@tanstack/react-router';

export function GoToUsersPageThree() {
  const navigate = useNavigate();

  return (
    <button onClick={() => void navigate({ to: '/users', search: { page: 3 } })}>
      Page 3
    </button>
  );
}
// → "/users?page=3"
```

This is the exact call the repository's test suite makes:

```typescript
// frontend_old/src/routes/_authenticated/_admin/users/index.unit.test.tsx:166-175
it('serialises typed search back into the URL on navigation', async () => {
  listMock.mockResolvedValue({ content: [] });
  const router = await loadAt('/users');

  await router.navigate({ to: '/users', search: { page: 3 } });

  expect(router.state.location.href).toBe('/users?page=3');
  expect(usersSearch(router)).toEqual({ page: 3 });
  expect(listMock).toHaveBeenLastCalledWith(2, 20, expect.any(AbortSignal));
});
```

### 5.2 `navigate` with the function form

```tsx
// Illustrative — a partial update from an event handler.
const navigate = useNavigate();

const goToNextPage = () => {
  void navigate({
    to: '/users',
    // `prev` is the current search; spreading it keeps every other param.
    search: (prev) => ({ ...prev, page: prev.page + 1 }),
  });
};
// on "/users?page=2" → "/users?page=3"
```

The function form is the only one that can *read* the current search. `navigate({ to, search: { page: 3 } })` cannot, because the object replaces everything.

### 5.3 `useNavigate` and the `from` option

`useNavigate` returns a stable function. Give it a `from` so relative `to` values resolve the same way they do on a `<Link>`.

```tsx
// Illustrative — a navigate bound to a route.
import { useNavigate } from '@tanstack/react-router';

export function RefreshUsersButton() {
  // `from` is a route path here, matching `<Link from=...>`.
  const navigate = useNavigate({ from: '/users' });

  return (
    <button
      onClick={() =>
        void navigate({
          to: '.',
          search: (prev) => ({ ...prev, page: 1 }),
        })
      }
    >
      Back to first page
    </button>
  );
}
// on "/users?page=4" → "/users?page=1"
```

### 5.4 `router.buildLocation` — build a URL without navigating

`buildLocation` returns a `ParsedLocation` and commits nothing. Use it for a copy button, an `<a href>` that a third party consumes, an analytics beacon, or a canonical-URL tag.

```tsx
// Illustrative — a "copy link to this view" button.
import { useRouter } from '@tanstack/react-router';

export function CopyViewLink() {
  const router = useRouter();

  const copyLink = () => {
    const location = router.buildLocation({
      to: '/users',
      search: { page: 3 },
    });

    // `location.href` → "/users?page=3"
    void navigator.clipboard.writeText(window.location.origin + location.href);
  };

  return <button onClick={copyLink}>Copy link to this view</button>;
}
```

`buildLocation` accepts the same `params` / `search` / `hash` / `state` options as `navigate`, and the same four search forms:

| `search` value | Meaning |
|---|---|
| omitted | the destination gets an empty query string |
| `true` | keep the current search |
| an object | replace the query string with it |
| a function | `fn(currentSearch)` — the result replaces the query string |

`buildLocation` also returns `location.searchStr` (the raw `"?page=3"` string) and `location.search` (the parsed object), which is handy when you need the query string without the path.

### 5.5 `redirect({ to, search })` — a gate that preserves the query string

`redirect` is thrown from `beforeLoad` or a loader. It accepts `search`, so a gate can send the user somewhere *and* carry the filter state along.

```tsx
// Illustrative — an auth gate that keeps the current filter.
import { createFileRoute, redirect } from '@tanstack/react-router';

export const Route = createFileRoute('/_authenticated')({
  beforeLoad: ({ location }) => {
    if (!isAuthenticated()) {
      throw redirect({
        to: '/login',
        search: {
          // The current location, query string included, rides along in the
          // login URL. After sign-in the app can restore it exactly.
          redirect: location.href,
        },
      });
    }
  },
});
```

Two details that matter:

- `location.href` includes the query string, so `?page=3&sort=name` survives the round trip.
- The redirect's `search` is written into the destination URL. When the destination route is matched, its own `validateSearch` validates what it finds there; a route with no `validateSearch` takes the object as written.

A gate that redirects *within* the same route family can also normalise the search:

```tsx
// Illustrative — a gate that narrows an out-of-range filter.
beforeLoad: ({ search }) => {
  if (search.range === '90d' && !allowed) {
    throw redirect({ to: '/reports/', search: { range: '7d' } });
  }
},
```

### 5.6 `notFound()` is not a redirect

`notFound()` takes a `Partial<NotFoundError>` — `routeId`, `data`, and `throw`. It does **not** take `to` or `search`. A "not found" is a render state, not a location.

```tsx
// Illustrative — a loader that reports a missing record.
import { notFound } from '@tanstack/react-router';

export const Route = createFileRoute('/users/$userId/')({
  loader: async ({ params }) => {
    const user = await getUser(params.userId);
    if (!user) throw notFound();
    return user;
  },
});
```

## 6. The `loaderDeps` → `deps` seam

### 6.1 Why the loader cannot read `search`

In this router version, `LoaderFnContext` has no `search` field — not in its type, not at runtime. A loader that wants the validated search has to ask for it explicitly, and the router hands it over under a different name.

```typescript
// Illustrative — what does NOT compile against the installed router.
export const Route = createFileRoute('/_authenticated/_admin/users/')({
  validateSearch: usersSearchSchema,
  loader: ({ search }) => {
    // Property 'search' does not exist on type 'LoaderFnContext'.
    return fetchUsers(search.page);
  },
});
```

The working shape:

```typescript
// frontend_old/src/routes/_authenticated/_admin/users/index.tsx:30-39
export const Route = createFileRoute('/_authenticated/_admin/users/')({
  validateSearch: usersSearchSchema,
  loaderDeps: ({ search }) => ({ page: search.page }),
  loader: ({ context: { queryClient }, deps }) =>
    queryClient
      .query({ ...usersQueryOptions(deps.page - 1, DEFAULT_PAGE_SIZE), staleTime: 'static' })
      .catch(redirectOnUnauthorized),
});
```

`loaderDeps` runs immediately after validation, during match construction. Its output is the loader's `deps` — and the loader's `deps` is typed from `loaderDeps`'s return type, so `deps.page` is a `number`.

### 6.2 Why `loaderDeps` is the right shape, not just a workaround

`loaderDeps` output is JSON-hashed into the match id:

```text
matchId = route.id + interpolatedPath + loaderDepsHash
```

That single fact gives you two things:

1. **The loader re-runs when the search changes.** A different `deps` hash means a different match id, which means a fresh loader run for that match. Pagination invalidation comes for free — there is no manual `invalidate()` call and no cache key to get wrong.
2. **The loader does NOT re-run when the search does not change.** Two URLs that produce the same `deps` share a match id, so the loader result is reused. That is why `loaderDeps` should project the *minimum* the loader needs: `({ search }) => ({ page: search.page })`, not the whole search object. A dep that changes on every keystroke would re-run the loader on every keystroke.

The projection is the design point. `loaderDeps` is not "give me the search"; it is "here is the part of the search that should re-trigger this loader".

### 6.3 The 1-based URL / 0-based API mapping

The repository's convention is that the URL is human-facing and the API is not. The conversion lives in the loader, never in the URL and never in the component.

```typescript
// frontend_old/src/routes/_authenticated/_admin/users/index.tsx:12-13, 25-27, 35-39
/** Default page size — enough for tenants with dozens of users. */
const DEFAULT_PAGE_SIZE = 20;

const usersSearchSchema = z.object({
  page: z.number().int().min(1).default(1).catch(1),
});

export const Route = createFileRoute('/_authenticated/_admin/users/')({
  validateSearch: usersSearchSchema,
  loaderDeps: ({ search }) => ({ page: search.page }),
  loader: ({ context: { queryClient }, deps }) =>
    queryClient
      .query({ ...usersQueryOptions(deps.page - 1, DEFAULT_PAGE_SIZE), staleTime: 'static' })
      .catch(redirectOnUnauthorized),
});
```

`deps.page - 1` is the whole conversion. The component renders `search.page` (1-based) and never learns that the API is 0-based.

The end-to-end trace for `/users?page=2`:

| Stage | Value |
|---|---|
| Raw URL | `/users?page=2` |
| `defaultParseSearch` | `{ page: 2 }` — the number, because `decode` converted it |
| `validateSearch` | `{ page: 2 }` — validated, unchanged |
| `loaderDeps` | `{ page: 2 }` |
| `deps` in the loader | `{ page: 2 }` |
| `usersQueryOptions(deps.page - 1, 20)` | `(1, 20)` — API index 1 |
| `Route.useSearch()` in the component | `{ page: 2 }` — still 1-based for the UI |

The repository's test pins the middle of that table:

```typescript
// frontend_old/src/routes/_authenticated/_admin/users/index.unit.test.tsx:89-95
it('maps the URL page (1-based) to the API index (0-based)', async () => {
  listMock.mockResolvedValue({ content: [] });

  await loader({ context: { queryClient: createTestQueryClient() }, deps: { page: 2 } });

  expect(listMock).toHaveBeenCalledWith(1, 20, expect.any(AbortSignal));
});
```

### 6.4 A complete paginated list, end to end

Route, loader, and component, as one unit:

```typescript
// Illustrative — the full paginated list, schema through loader.
import { createFileRoute } from '@tanstack/react-router';
import { z } from 'zod';

import { listQueryOptions } from '../../api/equipment';

const DEFAULT_PAGE_SIZE = 20;

const equipmentSearchSchema = z.object({
  page: z.number().int().min(1).default(1).catch(1),
  q: z.string().min(1).optional().catch(undefined),
});

export const Route = createFileRoute('/_app/equipment/')({
  validateSearch: equipmentSearchSchema,

  // The loader re-runs when `page` or `q` change, and only then.
  loaderDeps: ({ search }) => ({ page: search.page, q: search.q }),

  loader: ({ context: { queryClient }, deps }) =>
    queryClient.query({
      ...listQueryOptions('equipment', {
        // URL page is 1-based, API page is 0-based.
        page: deps.page - 1,
        size: DEFAULT_PAGE_SIZE,
        search: deps.q,
      }),
      staleTime: 'static',
    }),

  component: EquipmentListPage,
});
```

Note what the `loaderDeps` projection did: `q` is `string | undefined`, so it is part of the hash only when it is present. `?q=` (an empty value) reaches the schema as `''`, which `.min(1)` rejects and `.catch(undefined)` absorbs — so the hash is stable for identical intent, and a half-typed filter URL never crashes the route.

## 7. Defaults, garbage, and strictness

### 7.1 The four modifiers

| Modifier | Effect on the href | Effect on a hand-edited URL | Use when |
|---|---|---|---|
| `.default(v)` | The value is **not** written into the URL. Writers may omit the param. | The missing param becomes `v`. | The param has one sensible starting value. |
| `.catch(v)` | None — it only fires on invalid input. | The invalid value becomes `v`; navigation never fails. | Always, on any param a user can type. |
| `.optional()` | Writers may omit it; nothing is written. | An absent param stays absent — but `?q=` (empty value) arrives as `''`, so pair it with `.catch(undefined)`. | "No filter" is a real, distinct state. |
| `.nullable()` | Writers may pass `null`; it is written as `null` in the query string. | `?x=null` parses to `null`; `?x=` parses to `''`. | The filter can be explicitly cleared, and "cleared" differs from "never set". |

`.default()` and `.catch()` are complements: `.default()` handles *absence*, `.catch()` handles *garbage*. A field that has a default but no catch will still explode on `?page=oops` — `.default(1)` alone does not make the field total.

### 7.2 What a hand-edited URL does

The rule: **a hand-edited URL must never break navigation.**

```typescript
// frontend_old/src/routes/_authenticated/_admin/users/index.unit.test.tsx:157-164
it('normalises a hand-edited invalid ?page back to 1 instead of failing', async () => {
  listMock.mockResolvedValue({ content: [] });

  const router = await loadAt('/users?page=oops');

  expect(usersSearch(router)).toEqual({ page: 1 });
  expect(listMock).toHaveBeenCalledWith(0, 20, expect.any(AbortSignal));
});
```

The URL keeps saying `?page=oops`; the *search* says `{ page: 1 }`. The router does not rewrite the URL behind the user's back — it normalises what the code reads.

| URL | `Route.useSearch()` | Loader's `deps` | Result |
|---|---|---|---|
| `/users` | `{ page: 1 }` | `{ page: 1 }` | first page |
| `/users?page=2` | `{ page: 2 }` | `{ page: 2 }` | second page |
| `/users?page=0` | `{ page: 1 }` | `{ page: 1 }` | `.min(1)` fails, `.catch(1)` recovers |
| `/users?page=oops` | `{ page: 1 }` | `{ page: 1 }` | not a number, `.catch(1)` recovers |
| `/users?page=-3` | `{ page: 1 }` | `{ page: 1 }` | below the minimum, `.catch(1)` recovers |

Without `.catch(1)`, `?page=oops` throws a `SearchParamError` during match construction and the route renders its error boundary instead of its component. That is a crash triggered by a URL — the exact failure mode this pattern exists to prevent.

One more URL shape deserves its own line, because it is easy to miss: `?q=` — a key with an **empty** value. The router's parser hands that to the schema as the empty string, not as an absent key. A schema of `z.string().min(1).optional()` rejects it, and the route errors. The fix is `.optional().catch(undefined)`, which turns the empty value back into "no filter":

```typescript
// Illustrative — the empty-value case, verified against zod 3.25.
const bad = z.object({ q: z.string().min(1).optional() });
const good = z.object({ q: z.string().min(1).optional().catch(undefined) });

bad.parse({ q: '' });   // throws: "String must contain at least 1 character(s)"
good.parse({ q: '' });  // {} — the key is absent, the route keeps working
```

### 7.3 Strictness: what happens to unknown params

The router's `search.strict` option controls what happens to query parameters that no `validateSearch` returned.

| `search.strict` | Unknown params | When you want it |
|---|---|---|
| `false` (the default) | **Kept** in the URL and in the search object. | The default. A param another layer understands (an analytics tag, a feature flag) should not be destroyed by this route's schema. |
| `true` | **Removed** when the router builds a location for a navigation, for every param that no `validateSearch` on the destination route returned. | The route owns the query string completely and you want typos to disappear rather than linger. |

`false` is the default because a query string is often shared between layers: a server-side tag, a campaign marker, a deep link from another product. Stripping unknown params by default would break those.

### 7.4 `notFoundMode` — a router option, not a search option

`notFoundMode` controls which route's `notFoundComponent` renders when a **pathname** does not match any route.

| Value | Behaviour |
|---|---|
| `'fuzzy'` (the default) | The router finds the closest matching route and renders its `notFoundComponent`; falls back to the root route. |
| `'root'` | Every not-found error is handled by the root route's `notFoundComponent`, regardless of how deep the match went. |

It has nothing to do with the query string: a `?page=999` that fails validation does not become a not-found, it becomes the catch value. Use `notFoundMode: 'root'` when a single global 404 page is the right experience for your product.

## 8. Search state that survives a redirect

A query string is often the only record of what the user was looking at. If a login round trip drops it, the user lands back on a default view and has to rebuild their filters by hand.

The repository's answer is a two-line seam: persist `pathname + searchStr`, restore it after sign-in.

### 8.1 Persist the path and the query string

```typescript
// frontend_old/src/routes/-redirectStorage.ts:1-16
const REDIRECT_KEY = 'redirectAfterLogin';

/**
 * Persists a post-login redirect target in session storage.
 *
 * @param url The in-app URL (path + query) to restore after authentication
 *   completes.
 */
export const persistRedirectUrl = (url: string): void => {
  try {
    sessionStorage.setItem(REDIRECT_KEY, url);
  } catch {
    // Storage unavailable (e.g. private-browsing quota exceeded) — silently skip.
  }
};
```

### 8.2 Capture it in the auth gate

```typescript
// frontend_old/src/routes/_authenticated.tsx:23-33
export const AuthenticatedLayout = () => {
  const auth = useAuth();
  const navigate = useNavigate();
  const { pathname, searchStr } = useRouterState({ select: (s) => s.location });

  useEffect(() => {
    if (!auth.isLoading && !auth.isAuthenticated) {
      /* Persist the attempted URL — path AND query string — so we can
         restore it after OIDC login completes. The landing page reads
         this value post-login, sanitises it, and navigates there.
         `navigate` is intentionally unused in the dependency list:
         signinRedirect() leaves the SPA entirely. */
      if (pathname !== '/login') {
        persistRedirectUrl(`${pathname}${searchStr}`);
      }
      void auth.signinRedirect();
    }
  }, [auth, pathname, searchStr, navigate]);
```

`useRouterState({ select: (s) => s.location })` gives the current location without re-rendering on unrelated state changes. `pathname` and `searchStr` are separate fields, and **both** are needed: `pathname` alone loses `?page=3&sort=name`.

### 8.3 Restore it after sign-in, safely

```typescript
// frontend_old/src/pages/LandingPage/index.tsx:73-88
const target = getSafeRedirectTarget(readPersistedRedirect());
clearPersistedRedirect();

if (target) {
  /* `as never` is the single escape hatch for a dynamic in-app path —
     the value is already origin-checked and path-validated by
     getSafeRedirectTarget. `viewTransition: false`: this is an auth
     handoff (post-OIDC callback), not user wayfinding — it must not
     cross-fade in over the landing page. */
  void navigate({ to: target as never, replace: true, viewTransition: false });
  return;
}
```

The restore target is a raw string, so it must be sanitised before it becomes a navigation. The repository's guard is worth copying verbatim:

```typescript
// frontend_old/src/routes/-redirectStorage.ts:58-69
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

Four rejections, each for a reason: empty, not path-relative, protocol-relative (`//evil.example` is an absolute URL to the browser), a different origin, and the two routes that mount the restore logic (which would loop).

### 8.4 The same pattern with a typed search

The raw-string approach above restores the URL and lets the destination route re-validate it. That is the right default: the schema is the single source of truth for what `?page=3` means.

If you need the *typed* search before the user is authenticated — for example to render a "you were viewing page 3" hint on the login screen — read it with the same schema:

```tsx
// Illustrative — parse the persisted target with the destination's schema.
import { z } from 'zod';

const usersSearchSchema = z.object({
  page: z.number().int().min(1).default(1).catch(1),
});

const parsePersistedSearch = (target: string) => {
  const [, searchStr = ''] = target.split('?');
  const params = new URLSearchParams(searchStr);

  // The router's own parser is JSON-aware; for a single numeric param a
  // plain Number() is enough — and the schema's `.catch()` still guards it.
  return usersSearchSchema.parse({ page: Number(params.get('page')) });
};
```

The point of the round trip is that the query string never becomes a second, untyped source of truth. It is a string on the wire and a typed object everywhere else.

## 9. Connecting typed search to the HTTP layer

A validated URL search and an API request are two different vocabularies. The URL is human-facing; the API is not. The bridge is a single mapping function.

### 9.1 The repository's canonical mapping function

```typescript
// frontend/src/api/resources/crud-resource.ts:63-91
/**
 * Translate the frontend list query into the backend's query parameters.
 *
 * `entity_type` is always sent; `page`/`size` default to the backend defaults.
 */
function buildListParams(type: EntityType, query: EntityListQuery): Record<string, unknown> {
  const params: Record<string, unknown> = {
    entity_type: type,
    page: query.page ?? 0,
    size: query.size ?? DEFAULT_PAGE_SIZE,
  };
  if (query.search) params.search = query.search;
  if (query.status) params.status = query.status;
  if (query.tag) params.tag = query.tag;
  if (query.geo) {
    params.lat = query.geo.lat;
    params.lng = query.geo.lng;
    params.radius_km = query.geo.radiusKm;
  }
  if (query.bbox) {
    params.min_lat = query.bbox.minLat;
    params.min_lng = query.bbox.minLng;
    params.max_lat = query.bbox.maxLat;
    params.max_lng = query.bbox.maxLng;
  }
  const sort = normalizeSort(query.sort);
  if (sort) params.sort = sort;
  return params;
}
```

The shape to copy: the function takes a **typed list query** and returns a flat record of API query parameters. It knows nothing about the router, and the router knows nothing about the API.

### 9.2 Feeding it from a validated search

```typescript
// Illustrative — the bridge: validated URL search → API query.
import { createFileRoute } from '@tanstack/react-router';
import { z } from 'zod';

import { getEntityResource } from '@/api/resources/entity-resource-factory';
import type { EntityListQuery } from '@/api/types';

const equipmentSearchSchema = z.object({
  page: z.number().int().min(1).default(1).catch(1),
  size: z.number().int().min(1).max(100).default(20).catch(20),
  q: z.string().min(1).optional().catch(undefined),
  sort: z.enum(['name', 'updatedAt', 'status']).default('name').catch('name'),
});

export const Route = createFileRoute('/_app/equipment/')({
  validateSearch: equipmentSearchSchema,

  loaderDeps: ({ search }) => ({
    page: search.page,
    size: search.size,
    q: search.q,
    sort: search.sort,
  }),

  loader: ({ context: { queryClient }, deps }) => {
    // The one place the two vocabularies meet.
    const apiQuery: EntityListQuery = {
      // URL page is 1-based; the API page is 0-based.
      page: deps.page - 1,
      size: deps.size,
      search: deps.q,
      sort: { key: deps.sort, dir: 'asc' },
    };

    return queryClient.query({
      queryKey: ['equipment', apiQuery],
      queryFn: ({ signal }) => getEntityResource('equipment').list(apiQuery, signal),
    });
  },

  component: EquipmentListPage,
});
```

Read that bridge as three separate decisions, each of which belongs in a different place:

| Decision | Where it lives | Why |
|---|---|---|
| What the URL calls it (`page`, `q`, `sort`) | the zod schema | the URL is the public contract |
| What the API calls it (`page`, `search`, `sort`) | `buildListParams` | the API is the backend's contract |
| The 1-based → 0-based conversion | the loader | a presentation concern, not a URL concern |

### 9.3 How this connects to the HTTP layer

`buildListParams` is called from `CrudResource.list`:

```typescript
// frontend/src/api/resources/crud-resource.ts:243-252
/**
 * List records with optional server-side search, filters, sort and paging.
 * Maps to `GET /api/entities`.
 */
async list(query: EntityListQuery = {}): Promise<Page<T>> {
  const wire = await this.request<PagedModel<T>>('GET', '', {
    params: buildListParams(this.entityType, query),
  });
  return normalizePage(wire);
}
```

So the full chain is:

```text
URL /_app/equipment?page=2&q=pump
  → defaultParseSearch            { page: 2, q: 'pump' }          (raw parsed values)
  → validateSearch                { page: 2, q: 'pump', size: 20, sort: 'name' }
  → loaderDeps                    { page: 2, size: 20, q: 'pump', sort: 'name' }
  → loader (bridge)               EntityListQuery { page: 1, size: 20, search: 'pump', sort: {...} }
  → buildListParams               { entity_type: 'equipment', page: 1, size: 20, search: 'pump', sort: 'name,asc' }
  → GET /api/entities?entity_type=equipment&page=1&size=20&search=pump&sort=name,asc
```

The `Resource<T>` / `CrudResource<T>` classes, the middleware pipeline, and the Cognito token seam are all documented in [API Connection Layer Pattern](API-Connection-Layer-Pattern) and [Resource Pattern Guide](Resource-Pattern-Guide). The [Porting the HTTP Layer to Another Project](Porting-HTTP-Layer-to-Another-Project) guide carries the complete, copy-pasteable source of that layer for a codebase that authenticates with AWS Amplify v6 + Cognito — including the `TokenProvider` seam that keeps the HTTP layer independent of the identity provider.

The two guides compose: this page owns the URL half of the contract, the porting guide owns the wire half.

## 10. Anti-patterns

### 10.1 Reading the query string by hand

```tsx
// WRONG — untyped, unvalidated, and wrong the moment a URL is hand-edited.
const page = Number(new URLSearchParams(window.location.search).get('page') ?? '1');
```

```tsx
// RIGHT — the route's validated search.
const { page } = Route.useSearch();
```

**Why this is wrong:** the value is a string until you parse it, `NaN` propagates silently, and nothing tells the reader which keys the route understands.

### 10.2 Parsing a page number by hand

```tsx
// WRONG — three sources of truth for "what page am I on?".
const [page, setPage] = useState(1);
const urlPage = Number(searchParams.get('page'));
const apiPage = urlPage - 1;
```

```tsx
// RIGHT — one source of truth: the URL, validated, with the API offset derived.
const { page } = Route.useSearch();
const apiPage = page - 1;
```

**Why this is wrong:** the component state, the URL, and the API offset drift apart the moment the user presses Back.

### 10.3 Putting filter state in component state

```tsx
// WRONG — the filters vanish on reload and cannot be shared.
const [query, setQuery] = useState('');
const [status, setStatus] = useState('active');
```

```tsx
// RIGHT — filters live in the URL, validated by the route's schema.
<Link to="/equipment" search={(prev) => ({ ...prev, q: 'pump' })}>
  Pumps
</Link>
```

**Why this is wrong:** component state is not addressable. A filtered view cannot be bookmarked, shared, reloaded, or reached with Back.

### 10.4 Using `search` where a path param belongs

```tsx
// WRONG — the record is a path, not a filter.
<Link to="/equipment" search={{ id: 'e-42' }}>Open equipment</Link>
```

```tsx
// RIGHT — the identity is in the path, the view state is in the query.
<Link to="/equipment/$id" params={{ id: 'e-42' }} search={{ tab: 'history' }}>
  Open equipment
</Link>
// href → "/equipment/e-42?tab=history"
```

**Why this is wrong:** two different records can share a path, and only one of them can be addressed. A path param identifies the resource; a search param describes the view of it.

### 10.5 Dropping `loaderDeps`

```typescript
// WRONG — the loader has no `deps`, so nothing tells it the page changed.
export const Route = createFileRoute('/_authenticated/_admin/users/')({
  validateSearch: usersSearchSchema,
  loader: ({ context: { queryClient } }) =>
    queryClient.query({ ...usersQueryOptions(0, DEFAULT_PAGE_SIZE) }),
});
```

```typescript
// RIGHT — the deps hash is part of the match id, so the loader re-runs.
export const Route = createFileRoute('/_authenticated/_admin/users/')({
  validateSearch: usersSearchSchema,
  loaderDeps: ({ search }) => ({ page: search.page }),
  loader: ({ context: { queryClient }, deps }) =>
    queryClient.query({ ...usersQueryOptions(deps.page - 1, DEFAULT_PAGE_SIZE) }),
});
```

**Why this is wrong:** without `loaderDeps` the loader is pinned to whatever it closed over. Changing `?page=2` re-renders the component but never re-fetches — the classic "the URL says page 2 and the table still shows page 1" bug.

### 10.6 Reaching for a parent's params with a bare `useSearch`

```tsx
// WRONG — `useSearch()` is the NEAREST match's search: the current route's
// own params, not the parent's.
const { page } = useSearch();
```

```tsx
// RIGHT — target the parent explicitly, by route id.
const { page } = useSearch({ from: '/_authenticated/_admin/users/' });
```

**Why this is wrong:** a bare `useSearch()` silently resolves to the current route. If you meant the parent's filter, you get the child's, and the mismatch only shows up on a nested route.

### 10.7 Serialising a complex value into the URL

```tsx
// WRONG — a JSON blob in the address bar.
<Link to="/reports" search={{ filters: JSON.stringify({ status: 'open', owner: 'ada' }) }}>
  Report
</Link>
// href → "/reports?filters=%7B%22status%22%3A%22open%22…%7D"
```

```tsx
// RIGHT — one param per field, each with its own type.
<Link to="/reports" search={{ status: 'open', owner: 'ada' }}>
  Report
</Link>
// href → "/reports?status=open&owner=ada"
```

**Why this is wrong:** a JSON blob is one opaque string with no schema. Nothing validates it, nothing defaults it, and the reader has to parse it by hand. If you genuinely need a structured value, hand the router the object — its parser is JSON-aware and will round-trip it:

```tsx
// Illustrative — the router parses a JSON-looking value back into an object.
<Link to="/reports" search={{ filters: { status: 'open', owner: 'ada' } }}>
  Report
</Link>
// href → "/reports?filters=%7B%22status%22%3A%22open%22%2C%22owner%22%3A%22ada%22%7D"
// parsed back → { filters: { status: 'open', owner: 'ada' } }
```

Even then, prefer one param per field: a flat query string is readable in the address bar, in the browser history, and in a server access log.

### 10.8 Putting secrets or PII in the query string

```tsx
// WRONG — a token in the URL.
<Link to="/invite" search={{ token: 'eyJhbGciOi...' }}>Accept invite</Link>
```

```tsx
// RIGHT — a token belongs in a path segment handled server-side, or in a
// POST body. If it must travel in a URL, at least do not put it in the
// query string: query strings are logged, bookmarked, and sent in
// Referer headers.
```

**Why this is wrong:** the query string lands in browser history, in server access logs, in analytics tools, in screenshots, and in the `Referer` header of every outbound request from the page. It is the least private part of a URL.

### 10.9 Rewriting the URL to a canonical value

```tsx
// WRONG — fighting the user over their own URL.
useEffect(() => {
  if (search.page !== 1) {
    navigate({ to: '/users', search: { page: 1 }, replace: true });
  }
}, [search.page]);
```

```tsx
// RIGHT — leave the URL alone; the schema already normalised the value.
const { page } = Route.useSearch(); // { page: 1 } even for "/users?page=oops"
```

**Why this is wrong:** a redirect loop is one more thing to get wrong, and the user loses their place in the history for no benefit. Normalise on read; leave the URL alone.

## 11. Testing

The repository's testing seam is a real router driven headlessly with a memory history. That is the right shape for this pattern, because it exercises the whole chain — `defaultParseSearch` → `validateSearch` → `loaderDeps` → `loader` — against a real URL string.

### 11.1 The seam

The router factory takes an optional `history`, which is a test-only parameter:

```typescript
// frontend_old/src/router.tsx:65-72
export const createAppRouter = (
  context: AppRouterContext,
  options?: { history?: RouterHistory },
) => {
  return createRouter({
    routeTree,
    history: options?.history,
    context,
    // ... the rest of the router options
  });
};
```

Production callers are unchanged: `main.tsx` still calls `createAppRouter({ queryClient, tenant })`.

### 11.2 The test helper

```typescript
// frontend_old/src/routes/_authenticated/_admin/users/index.unit.test.tsx:56-74
/**
 * Loads the real route tree headlessly at a URL string — query string
 * included — so `defaultParseSearch` → `validateSearch` runs exactly as
 * it would in a browser.
 */
const loadAt = async (url: string) => {
  const router = createAppRouter(
    { queryClient: createTestQueryClient(), tenant: TEST_TENANT },
    { history: createMemoryHistory({ initialEntries: [url] }) },
  );
  await router.load();
  return router;
};

/** Validated search of the users index match — `validateSearch`'s output. */
const usersSearch = (router: ReturnType<typeof createAppRouter>) => {
  const match = router.state.matches.find((m) => m.routeId === '/_authenticated/_admin/users/');
  return match?.search;
};
```

`createMemoryHistory({ initialEntries: [url] })` puts the router at a URL with no browser. `await router.load()` runs the match, the validation, and the loader.

### 11.3 A complete URL test

```typescript
// Illustrative — the shape of a URL-driven test for a typed-search route.
// Based on frontend_old/src/routes/_authenticated/_admin/users/index.unit.test.tsx:131-175
import { createMemoryHistory } from '@tanstack/react-router';
import { beforeEach, describe, expect, it, vi } from 'vitest';

import { createAppRouter } from '../../../../router';

import { Route } from './index';

const { listMock } = vi.hoisted(() => ({ listMock: vi.fn() }));

vi.mock('../../../../api/resources/user-resource', () => ({
  UserResource: class {
    list = (page: number, size: number, signal: AbortSignal) =>
      listMock(page, size, signal) as Promise<{ content: unknown[] }>;
  },
}));

/** Loads the real route tree headlessly at a URL string. */
const loadAt = async (url: string) => {
  const router = createAppRouter(
    { queryClient: createTestQueryClient(), tenant: TEST_TENANT },
    { history: createMemoryHistory({ initialEntries: [url] }) },
  );
  await router.load();
  return router;
};

/** Validated search of the users index match — `validateSearch`'s output. */
const usersSearch = (router: ReturnType<typeof createAppRouter>) => {
  const match = router.state.matches.find((m) => m.routeId === '/_authenticated/_admin/users/');
  return match?.search;
};

describe('users index route search — URL with and without a query string', () => {
  beforeEach(() => {
    listMock.mockReset();
  });

  it('applies the page default when the URL has no query string', async () => {
    listMock.mockResolvedValue({ content: [] });

    const router = await loadAt('/users');

    // The default lives in state only — the URL stays clean.
    expect(router.state.location.href).toBe('/users');
    expect(usersSearch(router)).toEqual({ page: 1 });
    expect(listMock).toHaveBeenCalledWith(0, 20, expect.any(AbortSignal));
  });

  it('parses ?page=2 from the URL as a typed number and fetches that page', async () => {
    listMock.mockResolvedValue({ content: [] });

    const router = await loadAt('/users?page=2');

    expect(router.state.location.href).toBe('/users?page=2');
    expect(usersSearch(router)).toEqual({ page: 2 });
    expect(listMock).toHaveBeenCalledWith(1, 20, expect.any(AbortSignal));
  });

  it('normalises a hand-edited invalid ?page back to 1 instead of failing', async () => {
    listMock.mockResolvedValue({ content: [] });

    const router = await loadAt('/users?page=oops');

    expect(usersSearch(router)).toEqual({ page: 1 });
    expect(listMock).toHaveBeenCalledWith(0, 20, expect.any(AbortSignal));
  });

  it('serialises typed search back into the URL on navigation', async () => {
    listMock.mockResolvedValue({ content: [] });
    const router = await loadAt('/users');

    await router.navigate({ to: '/users', search: { page: 3 } });

    expect(router.state.location.href).toBe('/users?page=3');
    expect(usersSearch(router)).toEqual({ page: 3 });
    expect(listMock).toHaveBeenLastCalledWith(2, 20, expect.any(AbortSignal));
  });
});
```

### 11.4 What each assertion proves

| Assertion | What it pins |
|---|---|
| `router.state.location.href === '/users'` | The default is applied in state and **not** written into the URL. |
| `usersSearch(router)` equals `{ page: 1 }` | `validateSearch` ran and applied the default. |
| `usersSearch(router)` equals `{ page: 2 }` for `?page=2` | The URL was parsed into a **number**, not a string. |
| `usersSearch(router)` equals `{ page: 1 }` for `?page=oops` | `.catch()` absorbed the garbage instead of throwing. |
| `listMock` called with `(1, 20, signal)` | The 1-based URL page was mapped to the 0-based API index. |
| `router.state.location.href === '/users?page=3'` after `navigate` | The writer serialised the typed object back into the URL. |

### 11.5 Test the schema directly too

The URL tests prove the wiring. A schema unit test proves the contract, and it is cheap. Export the schema from the route module so the test can import it:

```typescript
// Illustrative — the schema on its own.
import { describe, expect, it } from 'vitest';

import { usersSearchSchema } from './index';

describe('usersSearchSchema', () => {
  it('applies the default when the param is absent', () => {
    expect(usersSearchSchema.parse({})).toEqual({ page: 1 });
  });

  it('accepts a valid page', () => {
    expect(usersSearchSchema.parse({ page: 3 })).toEqual({ page: 3 });
  });

  it.each([[0], [-1], [1.5], ['oops'], [null]])(
    'normalises %p back to page 1',
    (page: unknown) => {
      expect(usersSearchSchema.parse({ page })).toEqual({ page: 1 });
    },
  );
});
```

### 11.6 The wiring assertions

Two more cheap assertions pin the parts of the contract that live on the route object:

```typescript
// frontend_old/src/routes/_authenticated/_admin/users/index.unit.test.tsx:118-128
it('wires the in-place error component', () => {
  expect(Route.options.errorComponent).toBeDefined();
});

it('wires a search validator on the route (Standard Schema, no adapter)', () => {
  expect(Route.options.validateSearch).toBeDefined();
});

it('projects validated search into loader deps (typed loader seam)', () => {
  expect(Route.options.loaderDeps?.({ search: { page: 2 } })).toEqual({ page: 2 });
});
```

The last one is the important one: it asserts that the projection from validated search to loader deps is the identity on the field the loader needs. If someone changes `loaderDeps` to project the wrong field, this test fails before a user sees an empty page.

## 12. Copy-paste checklist

Wiring typed search into a new route:

1. **Write the schema.** A zod object naming every query parameter. No adapter package — the router accepts Standard Schema natively.
2. **Give every field a total fallback.** `.default(v)` for absence, `.catch(v)` for garbage. A field with neither can break navigation on a hand-edited URL.
3. **Do not use `z.coerce`.** The router already parses `?page=2` into the number `2`.
4. **Attach it to the route.** `validateSearch: mySchema`. Nothing else is needed for the schema to be enforced.
5. **Project what the loader needs.** `loaderDeps: ({ search }) => ({ ... })`. Project the minimum — every dep you add is part of the loader's invalidation hash.
6. **Read `deps`, not `search`, in the loader.** The loader context has no `search` field in this router version.
7. **Convert indices in the loader.** URL 1-based, API 0-based: `deps.page - 1`.
8. **Read the search in components with `Route.useSearch()`.** Not `useSearch()` — that is the nearest match, and it is not necessarily the route you meant.
9. **Target another route with `useSearch({ from })`** using its route **id**. Target a relative `<Link to=".">` with `from` using its route **path**.
10. **Write with the function form for partial updates.** `search={(prev) => ({ ...prev, page: 2 })}`. The object form replaces the whole query string.
11. **Let defaults stay out of the URL.** Do not add `?page=1` by hand, and do not redirect to a canonical URL.
12. **Keep secrets out of the query string.** It lands in history, logs, referrers, and screenshots.
13. **Persist `pathname + searchStr` across a login round trip**, and sanitise the restored target before navigating to it.
14. **Test with real URL strings.** `createMemoryHistory({ initialEntries: [url] })` + `await router.load()`, then assert the validated search, the href, and the loader call.
15. **Bridge to the API in one place.** A mapping function from the validated search to the API's query parameters — never inline string concatenation at the call site.

## Related patterns

- [Porting the HTTP Layer to Another Project](Porting-HTTP-Layer-to-Another-Project) — the canonical `Resource<T>`, the middleware pipeline, and the Cognito token seam; the wire half of the contract, of which this page owns the URL half
- [Resource Pattern Guide](Resource-Pattern-Guide) — typed resource classes over the transport, and the `CrudResource` list query shape that `buildListParams` consumes
- [API Connection Layer Pattern](API-Connection-Layer-Pattern) — the full middleware pipeline, the resource pattern, and the transport resolver
- [Router Pattern Guide](Router-Pattern-Guide) — route tree layout, file-based routing, path parameters, and the rest of the routing conventions
- [Middleware Authoring Guide](Middleware-Authoring-Guide) — how middlewares intercept requests before they reach the transport

## See Also

- [validateSearch with Zod](Routing-Planned-Validate-Search-Zod) — the in-repo record of this feature: the Standard Schema decision, the deviations from the original stub, and the test inventory
- `frontend_old/src/routes/_authenticated/_admin/users/index.tsx` — the canonical route: schema, `validateSearch`, `loaderDeps`, `deps`-based loader
- `frontend_old/src/routes/_authenticated/_admin/users/index.unit.test.tsx` — the headless URL tests
- `frontend_old/src/router.tsx` — `createAppRouter(context, options?)` and the `history` test seam
- `frontend_old/src/routes/-redirectStorage.ts` — persisting `pathname + searchStr` across a login round trip
- `frontend/src/api/resources/crud-resource.ts` — `buildListParams(type, query)`, the bridge from a typed list query to API query parameters
- `@tanstack/react-router` 1.170.42 / `@tanstack/router-core` 1.171.35 — the versions every API on this page was verified against
