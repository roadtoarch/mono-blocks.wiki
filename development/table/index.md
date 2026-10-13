# Table

TableResource documentation baseline for mono-blocks — the typed config-opt-in table in `frontend/`: Carbon chrome over TanStack Table v9 behind the `toColumnDef` boundary, report-only doctrine, the controlled sort-state mirror, shipped-feature reference, ListPage integration, and known issues with status lines.

* [Table Overview](/development/table/Table-Overview.md) - Architecture: layers, config-opt-in surface, sort-state mirror (controlled-echo foundation), typed column layer, view-state machine, persistence, commit lineage
* [Table Features](/development/table/Table-Features.md) - Shipped features with status lines: sorting incl. controlled sorting.sort (null = cleared), pagination (1-based edge / 0-based API), isRefetching affordance, Edit-columns menu, EmptySection states, expansion, row actions, inline editing
* [ListPage Integration](/development/table/Table-ListPage-Integration.md) - The primary consumer: columns.tsx builder, per-entity sortable fields, controlled sorting wiring, pagination mapping, persistKey mb.table.list.<type>.*, the unmounted ListToolbar and its search chain
* [Table Known Issues](/development/table/Table-Known-Issues.md) - Four issues with status lines: --cds-layer-selected-hover undefined (OPEN), SearchBar stale defaultValues + URL-search decision (OPEN), sort determinism id-ASC tiebreaker (OPEN), dead .mb-table* CSS removal (PENDING)
