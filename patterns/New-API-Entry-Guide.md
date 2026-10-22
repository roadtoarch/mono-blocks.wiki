---
type: Pattern
title: New API Entry Guide
description: Step-by-step guide for wiring new backend entities into the frontend
last_updated: '2026-10-21'
---

# Pattern: New API Entry Guide

> **Type:** Pattern
> **Domain:** HTTP / API Connection Layer
> **Applies to:** TypeScript, React, `frontend/src/api/`
> **Enforced by:** Code review
> **Last updated:** 2026-10-21
> **Status:** Current

## Overview

A step-by-step procedure for wiring a new backend entity into the frontend,
from schema definition through Resource class to TanStack Query hooks and
React routes.

Every entity type shares **one** collection. `CrudResource<T>` targets
`/api/entities` and discriminates by the `entity_type` query parameter
(list, query) or the `entity_type` request-body field (create). There is no
per-type collection path and no path map to register.

`CrudResource<T>` already provides `list`, `create`, `update`, `remove`,
`listTypes`, `relationships`, `events`, `related`, and `checkUnique` — you
only need to pass the entity type to `super(...)`. For endpoints beyond
CRUD, extend `Resource<T>` and add typed methods.

## Purpose

Every new backend entity added to the frontend follows the same wiring
path: define the entity in the schema, create a Resource class, register
the entity type, wire the hooks, consume it in a component. Without a
standard sequence, developers forget steps (schema registration, the
`entity_type` discriminator, cache invalidation) or skip the Resource
layer entirely and call the pipeline raw, losing type safety and
consistency.

This guide makes the wiring repeatable and verifiable. Follow the five
steps, then run the checklist at the end.

## Structure

The wiring has five steps, each producing one file or one section of a
file:

```text
Step 1  ──→  Step 2  ──→  Step 3  ──→  Step 4  ──→  Step 5
Schema         Resource       Register       Hooks          Route
(schema/)      (api/)        (schema/)      (hooks/)       (routes/)
```

| Step | Layer | File | What you do |
|------|-------|------|-------------|
| 1 | Schema | `src/schema/types.ts` + `src/schema/config.tsx` | Add the entity type to `ENTITY_TYPES` and its config to `SCHEMA` (fields, relations, title field, default sort) |
| 2 | Resource | `src/api/resources/entity-resources.ts` | Extend `CrudResource` and pass the **entity type** to `super(...)`; the base path is `/api/entities` for every type |
| 3 | Register | `src/schema/types.ts` + `src/schema/config.tsx` + `src/api/seed.ts` | Register the type in `ENTITY_TYPES`, `SCHEMA`, `TAG_MAPS`, `STORE_KEYS`, `CollectionKey`/`DataStore`, the route-path maps, and the seed data. The resource factory needs no change — it caches by `EntityType` |
| 4 | Hooks | `src/hooks/<hookName>/index.ts` | Reuse the generic `useEntityList` / `useEntityDetail`, which already take an entity type. Add a hook folder only when the entity needs custom queries or mutations |
| 5 | Route | `src/routes/_app/<entity>/` + `src/pages/` | Add the route files; they delegate to the generic `ListPage` / `FormPage` / `DetailPage` / `DeletePage` |

## Step-by-Step Procedure

### Step 1 — Define the Entity in the Schema

Entity types are a closed union. The tuple in `src/schema/types.ts` is the
single source of truth for what exists:

```typescript
// frontend/src/schema/types.ts

export const ENTITY_TYPES = ['customer', 'site', 'equipment', 'technician', 'work_order'] as const;

export type EntityType = (typeof ENTITY_TYPES)[number];
```

Add the entity config to `src/schema/config.tsx` (a `.tsx` file — it holds
JSX for the Carbon icon map):

```tsx
// frontend/src/schema/config.tsx

const customer: EntityConfig = {
  singular: 'Customer',
  plural: 'Customers',
  icon: 'user',
  titleField: 'name',
  idPrefix: 'cust',
  defaultSort: { key: 'name', dir: 'asc' },
  searchFields: ['name', 'billing_email', 'phone'],
  eventTypes: ['contract_renewed', 'tier_changed'],
  fields: [
    { key: 'name', label: 'Name', type: 'text', required: true, sortable: true },
    {
      key: 'billing_email',
      label: 'Billing email',
      type: 'email',
      required: true,
      unique: true,
      mono: true,
      helper: 'Used for invoices. Must be unique across customers.',
    },
    { key: 'phone', label: 'Phone', type: 'tel', hiddenInList: true },
    {
      key: 'status',
      label: 'Status',
      type: 'select',
      required: true,
      filterable: true,
      sortable: true,
      options: [
        { value: 'active', label: 'Active' },
        { value: 'inactive', label: 'Inactive' },
        { value: 'prospective', label: 'Prospective' },
      ],
    },
  ],
};
```

**Rules:**

- `titleField` names the field that holds the record's display title. The
  backend requires a `name` column, so `CrudResource` derives it from the
  title field when the type has no `name` of its own.
- `sortable: true` marks a field the **backend** can sort. Attributes live
  in JSONB, not as JPA properties, so the client also filters sort keys
  against the `SORTABLE_COLUMNS` allowlist in `src/api/types.ts`.
- `filterable: true` marks a field that should render as a server-backed
  filter control in the list toolbar.
- `hiddenInList: true` keeps the field out of the table but available on the
  detail and form pages.
- `ref: '<entity_type>'` marks a foreign key. The list page resolves its
  display title through the ref caches built by `useRefCaches`.

### Step 2 — Create or Extend the Resource

**For schema-driven CRUD entities**, extend `CrudResource<T>` and pass the
entity type to `super(...)`:

```typescript
// frontend/src/api/resources/entity-resources.ts

import { CrudResource } from './crud-resource';

import type { Transport } from '@/http/types';

export class CustomerResource extends CrudResource {
  constructor(transport: Transport) {
    super('customer', transport);
  }
}
```

The canonical class signature and constructor:

```typescript
// frontend/src/api/resources/crud-resource.ts

export class CrudResource<T extends EntityRecord = EntityRecord> extends Resource<T> {
  /** Discriminator sent as `entity_type` on every request. */
  readonly entityType: EntityType;

  constructor(entityType: EntityType, transport: Transport) {
    super('/api/entities', transport);
    this.entityType = entityType;
  }
}
```

The first constructor argument is the **entity type**, not a base path. The
base path is fixed at `/api/entities` for every type; the type travels as
the `entity_type` query parameter (list) or body field (create).

**For entities with custom endpoints**, extend `Resource<T>` and add typed
methods that call `this.request()` directly:

```typescript
// frontend/src/api/resources/meter-reading-resource.ts  ← create this file

import type { Transport } from '@/http/types';
import { Resource } from '@/http/resource';

export interface MeterReading {
  readonly id: string;
  readonly meterId: string;
  readonly kwh: number;
}

export class MeterReadingResource extends Resource<MeterReading> {
  constructor(transport: Transport) {
    super('/api/meter-readings', transport);
  }

  /** Fetches the readings for one meter. */
  readonly listForMeter = (meterId: string, signal?: AbortSignal): Promise<MeterReading[]> => {
    return this.request<MeterReading[]>('GET', '', {
      params: { meterId },
      signal,
    });
  };
}
```

**Rules:**

- **Always call `this.request()` directly** in resource methods — never
  `this.get()` / `this.post()` from a subclass, where a same-named method
  shadows the base and recurses forever
- `request()` resolves with the **deserialised body**, not a
  `ResponseContext`. There is no `.data` to unwrap
- `patch` and `del` resolve `undefined` on a 204 No Content
- Use `encodeURIComponent()` on all dynamic URL segments
- Pass `signal` in the `config` argument so TanStack Query can cancel
  in-flight requests
- Resources are framework-agnostic — no React, no TanStack Query imports

> **Known gap in the tracked `frontend/`.** The shared `CrudResource`
> collection methods do not thread a cancellation signal: `CrudResource.list()`
> in `frontend/src/api/resources/crud-resource.ts` accepts an
> `EntityListQuery` (which has no `signal` field in
> `frontend/src/api/types.ts`) and calls `this.request()` without one, and
> `frontend/src/hooks/useEntityList/index.ts` calls
> `getEntityResource(type).list(query)` from a `queryFn` that ignores the
> TanStack Query `signal`. A **custom** resource method can pass `signal`
> in its `config` argument — `RequestConfig` carries it and the transport
> honours it — so thread it through everywhere you own the method. The
> generic entity endpoints are the exception until the collection methods
> grow a signal parameter.

### Step 3 — Register the Entity Type

There is **no path map to register**. The factory is type-driven, so it
picks up any type that is in `EntityType`:

```typescript
// frontend/src/api/resources/entity-resource-factory.ts

const resourceCache = new Map<EntityType, CrudResource>();

export const getEntityResource = (type: EntityType, transport?: Transport): CrudResource => {
  const cached = resourceCache.get(type);
  if (cached && !transport) return cached;
  const t = transport ?? getTransport();
  const resource = new CrudResource(type, t);
  resourceCache.set(type, resource);
  return resource;
};

/**
 * Clear the resource cache. Call when the transport changes.
 */
export const clearResourceCache = (): void => {
  resourceCache.clear();
};
```

Registering the entity type is therefore a **schema** task. The tracked
code has seven places to touch:

| Where | What to add |
|-------|-------------|
| `src/schema/types.ts` — `ENTITY_TYPES` | The type string itself |
| `src/schema/types.ts` — `CollectionKey` + `DataStore` | The mock-storage collection key and the array it holds |
| `src/schema/config.tsx` — `SCHEMA` | The `EntityConfig` (fields, relations, title field, default sort) |
| `src/schema/config.tsx` — `TAG_MAPS` | Optional per-field tag colours (status, priority) |
| `src/schema/config.tsx` — `STORE_KEYS` + `navItems()` path map + `ICON_MAP` | The mock-storage key, the route path segment, and the Carbon icon |
| `src/schema/helpers.ts` — `PATH_SEGMENTS` | The route path segment used by `entityPath` / `listPath` / `detailPath` / `newPath` / `editPath` / `deletePath` |
| `src/api/seed.ts` | Seed records for the mock backend |

The transport itself needs no registration. `getTransport()` returns the
in-memory `mockTransport` by default; the app entry point swaps it for the
live axios pipeline before the first render:

```typescript
// frontend/src/main.tsx

import { clearResourceCache } from '@/api/resources';
import { setTransport } from '@/api/transport-resolver';
import { request } from '@/http';

// Point every Resource at the live API once, before any component renders.
setTransport(request);
clearResourceCache();
```

`clearResourceCache()` is mandatory there: cached resources hold a
reference to the transport they were built with, so swapping the transport
without flushing the cache leaves the already-cached resources pointing at
the mock.

### Step 4 — Create the Hooks

The generic hooks already take an entity type, so **a new entity type
usually needs no new hook file**. Reuse them:

```typescript
// frontend/src/hooks/useEntityList/index.ts

export interface UseEntityListOptions {
  /** Server-side full-text search. */
  search?: string;
  /** Exact status filter. */
  status?: string;
  /** Tag containment filter. */
  tag?: string;
  /** 0-based page number. */
  page?: number;
  /** Page size (max 100). */
  size?: number;
  /** Sort definition; non-column keys are dropped by the resource. */
  sort?: SortDef;
}

export const useEntityList = (type: EntityType, opts: UseEntityListOptions = {}) => {
  const query: EntityListQuery = {
    search: opts.search,
    status: opts.status,
    tag: opts.tag,
    page: opts.page,
    size: opts.size,
    sort: opts.sort ?? get(type).defaultSort,
  };
  return useQuery({
    queryKey: listKey(type, query),
    queryFn: () => getEntityResource(type).list(query),
    placeholderData: keepPreviousData,
  });
};
```

```typescript
// frontend/src/hooks/useEntityDetail/index.ts

export const useEntityDetail = (type: EntityType, id: string) => {
  return useQuery({
    queryKey: detailKey(type, id),
    queryFn: () => getEntityResource(type).related(id),
  });
};
```

The hooks that ship today are `useEntityList`, `useEntityDetail`,
`useDashboard`, `useNav`, `useTheme`, and `useToasts` — all re-exported
from the `src/hooks/index.ts` barrel.

**When the entity needs its own queries**, add a hook **folder** with an
`index.ts` — the convention is `src/hooks/<hookName>/index.ts`, not a flat
`src/hooks/<hookName>.ts`:

```typescript
// frontend/src/hooks/useContractList/index.ts  ← create this file

import { useQuery } from '@tanstack/react-query';

import { getEntityResource } from '@/api/resources/entity-resource-factory';

import type { EntityListQuery } from '@/api/types';

export const useContractList = (query: EntityListQuery) => {
  return useQuery({
    queryKey: ['list', 'contract', query],
    queryFn: () => getEntityResource('contract').list(query),
  });
};
```

Then re-export it from the barrel:

```typescript
// frontend/src/hooks/index.ts

export { useContractList } from './useContractList';   // add this line
```

**Rules:**

- CRUD entities go through `getEntityResource(type)` — never instantiate
  `CrudResource` by hand in a hook
- Custom (non-CRUD) resources use `new XResource(getTransport())` as a
  module-level singleton, and re-create it after a transport swap
- Always use `getTransport()` from `@/api/transport-resolver` — never
  import `request` or `createApiClient` directly in a hook
- Query keys follow `['list', <entity type>, ...distinguishingValues]` and
  `['detail', <entity type>, id]`; the invalidation helpers key off the
  same shape
- Mutations invalidate the entity's list, detail, and ref-cache queries on
  success

### Step 5 — Use the Hooks in React Components

The app renders every entity type through the same generic pages. A route
file is a thin wrapper that names the entity type:

```tsx
// frontend/src/routes/_app/customers/index.tsx

import { createFileRoute } from '@tanstack/react-router';

import { ListPage } from '@/pages/ListPage';

export const Route = createFileRoute('/_app/customers/')({
  component: CustomerListPage,
});

function CustomerListPage() {
  return <ListPage type="customer" />;
}
```

Each entity type gets a route folder with five files:

```text
frontend/src/routes/_app/customers/
├── index.tsx        # list        → <ListPage type="customer" />
├── new.tsx          # create     → <FormPage type="customer" />
├── $id.tsx          # detail     → <DetailPage type="customer" id={id} />
├── $id.edit.tsx     # edit       → <FormPage type="customer" id={id} />
└── $id.delete.tsx   # delete     → <DeletePage type="customer" id={id} />
```

The route path segment comes from the schema (`PATH_SEGMENTS` in
`src/schema/helpers.ts` and the `navItems()` path map in
`src/schema/config.tsx`), so the folder name and the path must agree.

**Rules:**

- Never call resource methods directly in a component — always go through
  hooks
- Handle all three states: `isLoading`, `error`, and the data-present case
- Components read `data.content` and `data.totalElements` from the Spring
  `Page<T>` envelope

## Worked Example: Adding a CRUD Entity

This example adds a `contract` entity type. Every snippet below is the
real `customer` implementation with the entity type swapped, so the shape
to copy is the shape that ships.

### Step 1: Schema

```typescript
// frontend/src/schema/types.ts — add 'contract' to the tuple
export const ENTITY_TYPES = [
  'customer',
  'site',
  'equipment',
  'technician',
  'work_order',
  'contract',       // add this line
] as const;

export type EntityType = (typeof ENTITY_TYPES)[number];
```

```typescript
// frontend/src/schema/types.ts — add the mock-storage collection
export type CollectionKey = 'customers' | 'sites' | 'equipment' | 'technicians' | 'work_orders' | 'contracts';

export interface DataStore {
  version: number;
  customers: EntityRecord[];
  sites: EntityRecord[];
  equipment: EntityRecord[];
  technicians: EntityRecord[];
  work_orders: EntityRecord[];
  contracts: EntityRecord[];   // add this line
  events: EntityEvent[];
}
```

```tsx
// frontend/src/schema/config.tsx — add the entity config
const contract: EntityConfig = {
  singular: 'Contract',
  plural: 'Contracts',
  icon: 'document',
  titleField: 'title',
  idPrefix: 'ctr',
  defaultSort: { key: 'status', dir: 'asc' },
  searchFields: ['title'],
  eventTypes: ['signed', 'renewed'],
  fields: [
    { key: 'title', label: 'Title', type: 'text', required: true },
    { key: 'customer_id', label: 'Customer', type: 'select', ref: 'customer', required: true },
    {
      key: 'status',
      label: 'Status',
      type: 'select',
      required: true,
      filterable: true,
      sortable: true,
      options: [
        { value: 'draft', label: 'Draft' },
        { value: 'active', label: 'Active' },
        { value: 'expired', label: 'Expired' },
      ],
    },
  ],
};
```

```tsx
// frontend/src/schema/config.tsx — register the config, tags, store key, path, icon
export const SCHEMA: Record<EntityType, EntityConfig> = {
  customer,
  site,
  equipment,
  technician,
  work_order,
  contract,         // add this line
};

export const TAG_MAPS: Record<
  EntityType,
  Partial<Record<string, Partial<Record<string, TagColor>>>>
> = {
  // ...
  contract: {
    status: { draft: 'gray', active: 'green', expired: 'red' },
  },
};

export const STORE_KEYS: Record<EntityType, CollectionKey> = {
  // ...
  contract: 'contracts',   // add this line
};
```

```typescript
// frontend/src/schema/helpers.ts — add the route path segment
const PATH_SEGMENTS: Record<EntityType, string> = {
  // ...
  contract: '/contracts',   // add this line
};
```

Add the seed records for the new type to `frontend/src/api/seed.ts` — the
`seed()` function returns a `DataStore`, so the new collection needs its
array filled.

### Step 2: Resource

```typescript
// frontend/src/api/resources/entity-resources.ts — add the class
import { CrudResource } from './crud-resource';

import type { Transport } from '@/http/types';

export class ContractResource extends CrudResource {
  constructor(transport: Transport) {
    super('contract', transport);
  }
}
```

The class is optional — `getEntityResource('contract')` builds the same
`CrudResource` on demand. Add the subclass when the entity needs
domain-specific methods (a work-order status transition, a contract
renewal action).

### Step 3: Registration

Registration is the schema work in Step 1. The factory needs no edit: it
caches by `EntityType`, so `getEntityResource('contract')` resolves as
soon as `'contract'` is in `ENTITY_TYPES`.

### Step 4: Hooks

No new hook file is needed. The generic hooks already accept the type:

```typescript
// frontend/src/pages/ListPage/index.tsx
const { data, isLoading, isError, error, refetch } = useEntityList(type, {
  search: toolbarState.q,
  status: toolbarState.filters.status,
  page,
  size,
  sort: toolbarState.sort,
});
```

Add a hook folder only when the entity needs a query the generic hooks do
not cover — for example a contract-specific aggregate. When you do, put it
at `frontend/src/hooks/useContractList/index.ts` and re-export it from
`frontend/src/hooks/index.ts`.

### Step 5: Route

```tsx
// frontend/src/routes/_app/contracts/index.tsx
import { createFileRoute } from '@tanstack/react-router';

import { ListPage } from '@/pages/ListPage';

export const Route = createFileRoute('/_app/contracts/')({
  component: ContractListPage,
});

function ContractListPage() {
  return <ListPage type="contract" />;
}
```

Repeat the same four-line pattern for `new.tsx`, `$id.tsx`, `$id.edit.tsx`,
and `$id.delete.tsx`, swapping `ListPage` for `FormPage`, `DetailPage`, and
`DeletePage`.

## Checklist

After adding a new API entry, verify each item:

- [ ] Entity type added to `ENTITY_TYPES` in `src/schema/types.ts`
- [ ] Entity config added to `SCHEMA` in `src/schema/config.tsx`
- [ ] `CollectionKey` and `DataStore` extended in `src/schema/types.ts`
- [ ] `TAG_MAPS`, `STORE_KEYS`, the `navItems()` path map, and `ICON_MAP`
      updated in `src/schema/config.tsx`
- [ ] `PATH_SEGMENTS` updated in `src/schema/helpers.ts`
- [ ] Seed data added in `src/api/seed.ts`
- [ ] Resource class extends `CrudResource<T>` and passes the **entity
      type** to `super(...)` (CRUD) or `Resource<T>` with a base path
      (custom endpoints)
- [ ] Resource methods call `this.request()` directly — never
      `this.get()` / `this.post()` from a subclass
- [ ] Resource methods use `encodeURIComponent()` on dynamic URL segments
- [ ] Resource methods read the resolved body directly — no `.data`
- [ ] Hooks use `getEntityResource(type)` (CRUD) or a module singleton
      built from `getTransport()` (custom)
- [ ] Custom hooks live at `src/hooks/<hookName>/index.ts` and are
      re-exported from the `src/hooks/index.ts` barrel
- [ ] Mutation hooks invalidate the entity's list, detail, and ref-cache
      queries on `onSuccess`
- [ ] Route files under `src/routes/_app/<entity>/` delegate to the generic
      `ListPage` / `FormPage` / `DetailPage` / `DeletePage`
- [ ] Components import hooks, not resource methods directly
- [ ] `yarn lint` passes
- [ ] `yarn build` passes (typecheck + build)
- [ ] No direct `axios` imports added outside `http/transport.ts`

## Anti-Pattern (What to Avoid)

### Inventing a per-type collection path

```typescript
// ❌ Every entity type shares the single /api/entities collection
export class ContractResource extends CrudResource {
  constructor(transport: Transport) {
    super('/api/contracts', transport);
  }
}
```

**Why this is wrong:** the constructor's first argument is the **entity
type**, not a base path. Passing a path string sends
`entity_type=/api/contracts`, which the backend rejects as an unknown type.
The base path is fixed at `/api/entities`; the type travels as the
`entity_type` query parameter or body field.

### Calling this.get() from a subclass

```typescript
// ❌ A subclass get(id) shadows Resource.get(path) and recurses
export class ContractResource extends CrudResource {
  readonly get = (id: string) => {
    return this.get<EntityRecord>(id); // ← infinite recursion
  };
}
```

**Why this is wrong:** `Resource.get(path, config)` is public, and a
subclass that declares its own `get` shadows it. The call then hits the
subclass's own method and recurses forever. The tracked `CrudResource`
does not declare a `get`, so `this.get(path)` is safe there today — but
the hazard returns the moment a subclass adds one. Always call
`this.request()` directly; it is the only helper whose signature does not
change shape between the base class and a subclass.

### Skipping the Resource layer

```typescript
// ❌ Calls the pipeline raw, losing type safety and the basePath convention
import { getTransport } from '@/api/transport-resolver';

const fetchContracts = async (page: number) => {
  const transport = getTransport();
  const res = await transport({
    config: { url: '/api/entities?entity_type=contract', method: 'GET', headers: {} },
    meta: {},
  });
  return res.data;
};
```

**Why this is wrong:** this bypasses the `Resource` / `CrudResource` base
class, losing automatic `Content-Type` header injection, the `basePath`
convention, 204 handling, and the typed method pattern that makes
resources discoverable and consistent. It also skips the `entity_type`
discriminator the backend requires.

### Missing cache invalidation in mutations

```typescript
// ❌ After creating a record, the list still shows stale data
export const useCreateContractMutation = () => {
  return useMutation({
    mutationFn: (data: Record<string, unknown>) => getEntityResource('contract').create(data),
    // no onSuccess → stale query cache
  });
};
```

**Why this is wrong:** without invalidating the `['list', 'contract']`
query, the list query keeps serving the cached response. The new record
does not appear until the cache expires or a manual refetch. The
`useInvalidateList` and `useInvalidateDetail` helpers exist for exactly
this.

### Swapping the transport without flushing the resource cache

```typescript
// ❌ Cached resources still hold the old transport
setTransport(request);
```

**Why this is wrong:** the factory caches one `CrudResource` per
`EntityType`, and each cached resource holds a reference to the transport
it was built with. Swapping the transport without calling
`clearResourceCache()` leaves the cached instances talking to the mock.
`frontend/src/main.tsx` does both, in that order.

## When to Apply

- A new backend entity needs frontend CRUD access (extend `CrudResource<T>`
  and register the type in the schema)
- An existing entity gains custom endpoints beyond CRUD (extend
  `Resource<T>` with typed methods)
- A one-off endpoint that will have multiple operations sharing a base path

## When NOT to Apply

- A single one-off request with no shared base path — call `getTransport()`
  directly
- An endpoint that returns a non-JSON response (e.g. file download) — call
  `getTransport()` and handle the `ResponseContext` directly
- An endpoint requiring a different `Content-Type` — override the header in
  the resource method's `config` argument rather than abandoning the
  Resource class

## Escape Hatch

If a resource method needs to bypass `Content-Type: application/json`,
pass the override in the `config` argument:

```typescript
readonly uploadLogo = (id: string, file: File): Promise<void> => {
  return this.request<void>('POST', `/${encodeURIComponent(id)}/logo`, {
    data: file,
    headers: { 'Content-Type': 'multipart/form-data' },
  });
};
```

`request()` resolves with the body, so there is no `.data` to unwrap. A
method that needs a response **header** (a `Location`, a rate-limit
counter) cannot get it from `request()` — the body is all it returns.
Read it from the `headers` middleware instead: configure `extractHeaders`
on the API client and read `res.meta.headers` in the caller.

## Detection

In code review, look for:

- Direct `getTransport()` or `axios` calls in hook files or components —
  these should go through a Resource
- Subclass methods calling `this.get()` / `this.post()` — causes infinite
  recursion, use `this.request()` instead
- A `super(...)` first argument that looks like a URL path — it must be an
  entity type
- A per-type collection path or a base-path map — the model is one
  collection discriminated by `entity_type`
- Resources that import React or TanStack Query — resources are
  framework-agnostic
- Mutation hooks missing `onSuccess` cache invalidation
- Missing `encodeURIComponent()` on dynamic URL segments
- `.data` read off a `request()` result — the resolved value is already the
  body
- `setTransport()` without a following `clearResourceCache()`
- A hook file at `src/hooks/<name>.ts` instead of
  `src/hooks/<name>/index.ts`

## Related Patterns

- [Resource-Pattern-Guide](Resource-Pattern-Guide) — how to create and
  wire typed Resource classes
- [Middleware-Authoring-Guide](Middleware-Authoring-Guide) — how middlewares
  intercept requests before they reach the transport
- [API Connection Layer Pattern](API-Connection-Layer-Pattern) — full architecture overview
  of the middleware pipeline

## See Also

- `frontend/src/api/resources/crud-resource.ts` — `CrudResource` base class
  and the full REST mapping
- `frontend/src/api/resources/entity-resources.ts` — concrete entity
  resource classes
- `frontend/src/api/resources/entity-resource-factory.ts` — cached factory
  for CRUD resources
- `frontend/src/api/transport-resolver.ts` — transport selection
  (`getTransport` / `setTransport`)
- `frontend/src/http/resource.ts` — `Resource<T>` base class source
- `frontend/src/schema/config.tsx` — entity configs, tag maps, store keys
- `frontend/src/hooks/index.ts` — the hook barrel
- `frontend/src/hooks/useEntityList/index.ts` — the generic list hook
- `frontend/src/hooks/useEntityDetail/index.ts` — the generic detail hook
- `frontend/src/routes/_app/` — the file-based route tree
