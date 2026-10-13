---
type: Reference
title: Table Known Issues
description: Documented open issues around the table stack with status lines — the undefined layer-selected-hover token, stale SearchBar defaults plus the URL-search decision, sort determinism on /api/entities, and the dead .mb-table* CSS removal
last_updated: '2026-10-12'
---

# Table Known Issues

Four issues are documented here with status lines. **This page documents;
it fixes nothing** — per house doctrine the status line on each issue is the
truth, and every location below was verified against the working tree on
2026-10-12 (`main`, HEAD `3c0aa54`). Two issues are tracked as mono-blocks
memory tasks and cite their ids; do not close an issue here without the
code change and gate evidence behind it.

## Issue a — `--cds-layer-selected-hover` is undefined

**Status: OPEN**

Carbon's data-table theming paints the sorted/selected states with
`--cds-layer-selected-hover` — a token this app never defines. Commit
`5a6ddd4` records the symptom: "Carbon paints `.cds--table-sort--active`
with `--cds-layer-selected-hover`, a token this app never defines, so the
sorted header fell back to light gray on the dark table."

Verified state:

- The app's only in-repo consumer is
  `frontend/src/styles/components.scss` line 432 —
  `.mb-table tbody tr.is-selected:hover { background-color:
  var(--cds-layer-selected-hover); }` — which sits inside the dead
  `.mb-table` block (issue d). Table rows never carry `.is-selected`
  anywhere in `frontend/src` (the only `is-selected` user is the AppShell
  skin chip, a different component).
- `frontend/src/styles/tokens.scss` emits the layer aliases
  (`--cds-layer-01`, `--cds-layer-hover-01`, `--cds-layer-active-01`, …)
  but **no selected-hover pair**; grep across `frontend/src` finds the
  token referenced once and defined zero times.
- Current mitigation: `frontend/src/styles/_overrides.scss` lines 41–48
  keep the sorted header on `var(--cds-layer-accent)` via
  `.mb--table-sort.mb--table-sort--active:not(:hover)` — a product
  decision that sort state is conveyed by the header arrow + `aria-sort`
  only, with `:not(:hover)` stepping aside for Carbon's native hover.

Proposed fix (recorded, **not applied**): define the pair from Carbon's
layer-selected-hover scale, guarded in `_overrides.scss` — so any Carbon
surface reading the token computes correctly instead of falling back — then
re-audit whether the sorted-header override is still wanted on top. Note
the interaction with issue d: after the dead-CSS removal the token has no
in-repo consumer left, but Carbon's internal usage remains, so this issue
stays open independently of d.

## Issue b — SearchBar stale `defaultValues`; URL-search decision

**Status: OPEN**

Location (corrected against source — earlier references cited a
`ListToolbar/SearchBar.tsx` file that does not exist): the `SearchBar`
component lives **inside** `frontend/src/components/ListToolbar/index.tsx`
(function at line 92), and line 102 reads:

```ts
const form = useForm({
  defaultValues: { q: value },
  onSubmit: ({ value: vals }) => { onSubmit(vals.q); },
});
```

TanStack Form snapshots `defaultValues` at mount. When the toolbar
re-mounts or the `value` prop changes — exactly what a URL-driven search
would do — the input can display stale text: whatever was snapshotted at
first mount, not the current param. Today the trap is **unreachable in
production** because the ListToolbar is unmounted from ListPage (JSX removed
by the product owner; the `ListToolbarState` wiring stays and re-mounting
is a one-line restore — see
[ListPage Integration](Table-ListPage-Integration)). It becomes live the
moment the toolbar returns with an externally-driven initial query.

Decision context (owner, 2026-10-12; memory task `39ee957f5e4be23b`, item
3): **URL-driven search is adopted in mono as the nrw reference** —
`?search=` as zod-validated router search params feeding the query key —
and nrw pairs its rollout with an advanced-search form refactor. The full
proposal lives in the owner-maintained Obsidian vault at
`/mnt/nas/Obsidian/massCode/notes/nrw-frontend-proposals/url-driven-search.md`.
Any fix here (resetting or keying form state to the URL param) belongs to
that rollout, not to a standalone patch.

## Issue c — sort determinism: no id tiebreaker on `/api/entities`

**Status: OPEN** (memory task `5b10b559bdfaefc5`; owner decision
2026-10-12 — stays in memory, will load later)

Symptom: pages duplicate or skip rows at page boundaries when many rows
tie on the sort key. Recorded repro (2026-10-05):
`GET /api/entities?entity_type=work_order&size=10&sort=status,asc` → the
last row of page 0 equals the first row of page 1 (id `...0004`).

Verified against the backend on 2026-10-12 — **still unfixed**:

- `backend/src/main/java/io/github/paulushcgcj/roadtoarch/spat/controller/EntityController.java`
  (line 53): `@PageableDefault(size = 10, sort = "createdAt", direction =
  Sort.Direction.DESC)` — the client's `sort` param replaces this default
  wholesale; nothing appends a tiebreaker.
- `backend/src/main/java/io/github/paulushcgcj/roadtoarch/spat/service/EntityService.java`
  (`list`, lines 31–41): passes the `Pageable` straight into
  `entityRepository.findAll(specification, pageable)` — no secondary sort
  anywhere in the chain. Ties are ordered at the database's discretion, so
  two pages of the same query can overlap.

Recorded fix (from the memory task, **not applied**): java-side
deterministic sort on `/api/entities` — append an **id ASC tiebreaker** to
client-supplied sorts. Constraint: do **not** change the frontend
`normalizeSort` wire format (`field,dir` — the allowlisted
`SORTABLE_COLUMNS` contract documented on
[ListPage Integration](Table-ListPage-Integration)). Gate: `backend_check`.

## Issue d — dead `.mb-table*` CSS removal pending

**Status: PENDING** (memory task `39ee957f5e4be23b`, A7 item 1 —
owner-approved 2026-10-12, queued for a tooling session)

Dead selectors in `frontend/src/styles/components.scss`, each grep-verified
on 2026-10-12 to have **zero consumers** in `frontend/src` TSX:

| Selector block | Approx. lines | Why dead |
|---|---|---|
| `.mb-table-wrapper` | 384–390 | Declares `container-type: inline-size; container-name: table`; no element carries the class since the legacy EntityTable was replaced |
| `.mb-table` and descendants (`th`/`td`, `thead th`, `tbody tr`, `:hover`, `.is-selected`, `.is-selected:hover`, `.is-selected > td:first-child`) | 391–437 | The legacy table element class; TableResource uses `.mb-table-resource` on its container instead |
| `.mb-table__th--hide-narrow` / `.mb-table__cell--hide-narrow` `@container` rules | ~1141–1147 | They query the `table` container that only `.mb-table-wrapper` established — orphaned once the wrapper dies |

History: commit `5a6ddd4` already deleted 125 lines of dead list sass (the
sortable/sort-icon/header-numeric selectors); the blocks above survived it.

**Keep — alive despite the shared prefix** (grep-verified consumers):

- `.mb-table__entity-link` (rule at ~439) — `pages/ListPage/columns.tsx`
  line 120, `pages/DetailPage/index.tsx` lines 85 and 175
- `.mb-table__cell--numeric` (~449) — `columns.tsx` line 93
- `.mb-table__cell--actions` (~453) — `columns.tsx` line 140

The memory task's KEEP list (`.mb-skeleton*`, `.mb-empty-section*`,
`.mb-table-resource*`, `.table-action-menu*`) does **not** name these
three — the task's own "grep-verify each first" rule is the guard that
catches them, and the removal session must run it. A blanket
`.mb-table*` delete would strip live ListPage/DetailPage styling.

Interaction with issue a: components.scss line 432 — the app's only
`--cds-layer-selected-hover` consumer — lives inside the dead block, so
this removal erases that reference; issue a stays OPEN on Carbon's
internal usage regardless.

## Source Files

| File | Relevance |
|---|---|
| `frontend/src/styles/components.scss` | Issue a (line 432 token reference), issue d (dead blocks + live BEM keeps) |
| `frontend/src/styles/_overrides.scss` | Issue a — sorted-header mitigation; the guard site for the proposed token pair |
| `frontend/src/styles/tokens.scss` | Issue a — the emitted layer aliases, selected-hover pair absent |
| `frontend/src/components/ListToolbar/index.tsx` | Issue b — `SearchBar` (line 92), `defaultValues: { q: value }` (line 102) |
| `backend/.../spat/controller/EntityController.java` | Issue c — `/api/entities`, `@PageableDefault` (line 53) |
| `backend/.../spat/service/EntityService.java` | Issue c — `list` passes the pageable through with no tiebreaker |
| `frontend/src/api/resources/crud-resource.ts` | Issues b/c context — search param (line 74), `normalizeSort` (lines 97–99) |

### Pending `// Wiki:` pointers

For a future code session:

```text
frontend/src/styles/components.scss
// Wiki: development/table/Table-Known-Issues.md — dead .mb-table* blocks pending removal (issue d) and the undefined --cds-layer-selected-hover reference (issue a); the live .mb-table__* BEM classes must be kept.

frontend/src/styles/_overrides.scss
// Wiki: development/table/Table-Known-Issues.md — sorted-header mitigation for the undefined layer-selected-hover token (issue a) and the guard site for the proposed pair.

backend/src/main/java/io/github/paulushcgcj/roadtoarch/spat/service/EntityService.java
// Wiki: development/table/Table-Known-Issues.md — pageable pass-through with no id tiebreaker; sort determinism issue (c).

backend/src/main/java/io/github/paulushcgcj/roadtoarch/spat/controller/EntityController.java
// Wiki: development/table/Table-Known-Issues.md — /api/entities PageableDefault and the client-sort contract; issue (c).
```

(`frontend/src/components/ListToolbar/index.tsx` carries its pending
pointer from [ListPage Integration](Table-ListPage-Integration); issue b is
cross-referenced there.)

## Related Pages

- [Table Overview](Table-Overview) — the architecture these issues sit
  against
- [Table Features](Table-Features) — sorting and state mechanics referenced
  by issues a, c, and d
- [ListPage Integration](Table-ListPage-Integration) — the unmounted
  toolbar and search chain behind issue b; the `normalizeSort` wire format
  issue c must not change

## References

- Memory tasks: `5b10b559bdfaefc5` (backend id tiebreaker — global, parked
  by owner decision), `39ee957f5e4be23b` (A7 tooling session — dead CSS
  removal, ListPage integration test, URL-search decision, devtools
  doc-only mount)
- URL-driven search proposal (owner-maintained, Obsidian vault):
  `/mnt/nas/Obsidian/massCode/notes/nrw-frontend-proposals/url-driven-search.md`
- Commits cited: `5a6ddd4` (sort-color override + first dead-sass sweep),
  `3c0aa54` (HEAD at verification time)
