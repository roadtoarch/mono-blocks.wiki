---
type: Guide
title: ListPage Integration
description: How the generic entity ListPage wires TableResource — the schema-to-columns builder, controlled sorting, 1-based/0-based pagination, persistKey, the search chain, and the unmounted ListToolbar
last_updated: '2026-10-12'
---

# ListPage Integration

**Status: Implemented** — `frontend/src/pages/ListPage/` renders every
entity list through TableResource since commit `9f38d12` ("migrate list
page onto tableresource"); wiring verified against the working tree on
2026-10-12, suites green at **150/150** across TableResource, ListPage, and
EmptySection (11 files). One component serves all five entity routes
(`/customers`, `/sites`, `/equipment`, `/technicians`, `/work-orders`) —
`ListPage({ type })` reads the entity's schema config and drives the table
from it.

## Page Shape

The page renders a header (`mb-page-header`: plural title + an "Add
&lt;singular&gt;" primary CTA) and a single `TableResource<EntityRecord>`
that **owns every body state** — loading skeleton, error + retry, and both
empty flavors. The status mapping is direct:

```tsx
status={isLoading ? 'loading' : isError ? 'error' : 'success'}
isRefetching={isRefetching}
error={errorMessage}          // error instanceof Error ? error.message : 'Something went wrong.'
onRetry={handleRetry}         // () => void refetch()
persistKey={`list.${type}`}   // → mb.table.list.<type>.visibility / .order
```

Data comes from `useEntityList(type, {...})` (`frontend/src/hooks/useEntityList/index.ts`),
a TanStack Query hook over the CRUD resource: query key
`['list', type, query]`, `placeholderData: keepPreviousData` so refetches
never collapse the list to a skeleton — the `isRefetching` passthrough is
what feeds the table's 2px sweep affordance (see
[Table Features](Table-Features)). Rows are `data.content`; `totalItems` is
`data.totalElements` from the Spring `Page<T>` envelope.

## Column Builder (`columns.tsx`)

`buildListColumns(type, schema, refCaches)` maps the schema entity config
onto `TableResourceColumn<EntityRecord>[]` (Batch A2):

- **Visible fields in schema order** — `schema.fields` filtered by
  `!field.hiddenInList`.
- **First field becomes the detail link** — a TanStack Router `Link` to
  `detailPath(type, record.id)` with class `mb-table__entity-link` and text
  from `titleOf(type, record)`.
- **Sortable fields carry a `sortKey`** — `field.sortable === true` adds
  `{ sortKey: field.key }`; everything else gets no sort affordance.
- **Cell content resolution** mirrors the legacy EntityTable precedence
  minus the first-column link case: foreign-key refs resolve through
  `refCaches` (id → title, em dash when unresolved); tag-family values
  render as Carbon `Tag` pills; `type: 'date'` formats via `utils/format`
  `date`; numeric fields via `number`; `mono` fields pass through; arrays
  use `optionLabel`; nullish → `—`.
- **Body-cell classes only** — `cds--mono` for dates/mono fields,
  `mb-table__cell--numeric` for right-aligned numerics. The view has no
  header-class hook, so the legacy `mb-table__th--numeric` header alignment
  is deliberately not reproduced.
- **Synthetic trailing actions column** — key `actions`, visually-hidden
  "Actions" header, class `mb-table__cell--actions`, rendering inline
  Edit/Delete `LinkButton`s (`hasIconOnly`, per-row accessible names like
  `Edit <title>`). Kept per product decision; TableResource's own overflow
  `actions` config stays unused here.

### Sortable fields per entity (verified)

`sortable: true` marks the fields the backend can sort (`frontend/src/schema/config.tsx`,
checked field-by-field on 2026-10-12):

| Entity | Sortable fields | `defaultSort` |
|---|---|---|
| `customer` | `name`, `status` | `name` asc |
| `site` | `name`, `status` | `name` asc |
| `equipment` | `status` | `status` asc |
| `technician` | `name`, `status` | `name` asc |
| `work_order` | `status` | `status` asc |

So entities carry **one or two** server-sortable fields — not exactly one
each, an earlier phrasing this page corrects against source. What *is*
exactly one: the **active sort**. TableResource is single-column
(`enableMultiSort: false`), so precisely one field sorts at a time, and the
client-side `SORTABLE_COLUMNS` allowlist (`frontend/src/api/types.ts`)
mirrors the JPA-sortable properties — keys outside it are dropped by
`normalizeSort` before the request is built.

## Controlled Sorting

ListPage drives the header arrows through the `sorting.sort` echo — the
controlled-echo foundation from [Table Overview](Table-Overview):

```tsx
sorting={{
  enabled: true,
  sort: {
    key: toolbarState.sort.key,
    direction: toolbarState.sort.dir === 'asc' ? 'ASC' : 'DESC',
  },
  onChange: (next) => {
    handleSort(
      next === null
        ? schema.defaultSort
        : { key: next.key, dir: next.direction === 'ASC' ? 'asc' : 'desc' },
    );
  },
}}
```

Sort lives in `toolbarState` (initialized to `schema.defaultSort`), so the
arrows track the schema default from first paint and every header click
round-trips `onChange` → `handleSort` → state → echo. Two ListPage-specific
behaviors:

- **A cleared sort falls back to the schema default.** The table reports
  `null` on the third click; `handleSort(schema.defaultSort)` re-arms the
  default instead of sitting cleared — the list always has a deterministic
  order matching a `defaultSort` the backend understands.
- **Every sort change resets to page 0** (`setPage(0)` inside
  `handleSort`), so a re-sorted list never opens on a stale page index.

## Pagination: 1-Based Edge, 0-Based API

Local state is 0-based to match the API (`const [page, setPage] =
React.useState(0)`, size from `DEFAULT_PAGE_SIZE` = 10); the component edge
is 1-based:

- Down: `pagination={{ page: page + 1, pageSize: size, totalItems, onChange:
  handlePageChange }}`.
- Up: `handlePageChange(nextPage, nextSize)` → `setPage(nextPage - 1)`,
  `setSize(nextSize)`.

`crud-resource.ts` sends `page`/`size` as-is (0-based, Spring Data convention).

## Persistence

`persistKey={`list.${type}`}` puts each entity's column visibility and order
under `mb.table.list.<type>.visibility` and `mb.table.list.<type>.order` —
the Edit-columns menu appears on every list page because `persistKey` is one
of the derived-enablement triggers.

## The Search Chain — Wired, UI Unmounted

The full search path exists and is query-keyed, but **no search UI is
mounted**:

```text
toolbarState.q (ListPage state, line 100)
  → useEntityList(type, { search: toolbarState.q, ... })   (line 110)
    → EntityListQuery.search
      → crud-resource.ts buildListParams:
        if (query.search) params.search = query.search;    (line 74)
        → GET /api/entities?entity_type=...&search=...
```

**The page-level ListToolbar was removed by the product owner** (the
component is kept for later): its JSX is gone from the page, but the
`ListToolbarState` wiring stays — `q`, `filters`, and `sort` remain in
state and feed `useEntityList` — so **re-mounting is a one-line restore**
(header comment, `pages/ListPage/index.tsx` lines 12–16). Consequences:

- `hasActiveSearch` (`q` non-blank or any filter set) stays `false` for
  every visit, so the **no-results empty state is currently unreachable** —
  an empty list always renders the no-records flavor.
- The `SearchBar` inside the kept toolbar component carries a
  stale-defaultValues trap that a URL-driven remount would expose — see
  [Table Known Issues](Table-Known-Issues), issue b, which also records the
  owner's URL-driven search decision (`?search=` zod-validated router
  search params → query key).

## Empty-State Overrides

ListPage replaces TableResource's default EmptySection bodies with its own
CTA-bearing nodes, passed via `emptyState` only while `records.length === 0`
(otherwise `undefined`, so the defaults apply):

- **No records** (`EmptyNoRecords`) — `Add` icon, "No &lt;plural&gt; yet",
  get-started copy, and an "Add first &lt;singular&gt;" primary
  `LinkButton` to the new-entity route.
- **No results** (`EmptyNoResults`, currently unreachable) — `Search` icon,
  "No results found", a why-message quoting the active query or filters,
  the schema's `searchFields` as hints, and a ghost "Clear search" button
  (only when a query is active) that resets `q`/filters and page.

Both use the legacy `mb-empty` styling rather than `EmptySection` — the
override renders verbatim, exactly as [Table Features](Table-Features)
documents.

## Dashboard Contrast

`pages/DashboardPage` is the bare-config consumer: `recentColumns` from
`constants.tsx`, `rows={data.recent}`, `getRowId`, `status="success"` — no
sorting, pagination, persistence, or state overrides. It demonstrates the
opt-in surface from the other end: zero configs, plain table.

## Source Files

| File | Key symbols |
|---|---|
| `frontend/src/pages/ListPage/index.tsx` | `ListPage`, `EmptyNoRecords`, `EmptyNoResults`, `handleSort`, `handlePageChange`, `handleClearSearch`, `hasActiveSearch` |
| `frontend/src/pages/ListPage/columns.tsx` | `buildListColumns`, `resolveCellContent`, `cellClassName`, synthetic actions column |
| `frontend/src/hooks/useEntityList/index.ts` | `useEntityList`, `useRefCaches`, `useInvalidateList`, `keepPreviousData` |
| `frontend/src/api/resources/crud-resource.ts` | `buildListParams` (search at line 74), `normalizeSort`, REST mapping |
| `frontend/src/api/types.ts` | `SORTABLE_COLUMNS`, `DEFAULT_PAGE_SIZE`, `MAX_PAGE_SIZE`, `EntityListQuery` |
| `frontend/src/schema/config.tsx` | Per-entity fields, `sortable: true` marks, `defaultSort` |
| `frontend/src/schema/types.ts` | `FieldDef.sortable` ("the backend can only sort JPA columns"), `SortDef` |
| `frontend/src/components/ListToolbar/index.tsx` | The unmounted toolbar: `ListToolbarState`, filter/sort selects, `SearchBar` |

### Pending `// Wiki:` pointers

For a future code session:

```text
frontend/src/pages/ListPage/index.tsx
// Wiki: development/table/Table-ListPage-Integration.md — controlled sorting, 1-based edge / 0-based API pagination, persistKey, empty-state overrides, and the unmounted-toolbar doctrine.

frontend/src/pages/ListPage/columns.tsx
// Wiki: development/table/Table-ListPage-Integration.md — the schema-to-columns builder: detail link, sortKey opt-in, cell precedence, synthetic actions column.

frontend/src/hooks/useEntityList/index.ts
// Wiki: development/table/Table-ListPage-Integration.md — list query hook: keepPreviousData soft transitions and the defaultSort fallback.

frontend/src/api/resources/crud-resource.ts
// Wiki: development/table/Table-ListPage-Integration.md — REST mapping, the search param at buildListParams, and normalizeSort's Spring wire format.

frontend/src/api/types.ts
// Wiki: development/table/Table-ListPage-Integration.md — SORTABLE_COLUMNS allowlist and page-size constants.

frontend/src/components/ListToolbar/index.tsx
// Wiki: development/table/Table-ListPage-Integration.md — the unmounted toolbar kept for a one-line restore; SearchBar carries the stale-defaultValues trap (Known Issue b).
```

## Related Pages

- [Table Overview](Table-Overview) — the architecture this integration sits
  on, including the sort-state mirror
- [Table Features](Table-Features) — feature-level mechanics: pagination
  edge, refetch affordance, column menu, states
- [Table Known Issues](Table-Known-Issues) — issue b (SearchBar defaults +
  the URL-search decision) and issue c (sort determinism) both surface on
  this page's wiring

## References

- TanStack Query `placeholderData: keepPreviousData` — the soft-transition
  mechanism behind the `isRefetching` affordance
- Spring Data `Pageable` — the 0-based page convention the API speaks
