---
type: Pattern
title: New API Entry Guide
description: Step-by-step guide for wiring new backend entities into the frontend
last_updated: '2026-09-15'
---

# Pattern: New API Entry Guide

> **Type:** Pattern
> **Domain:** HTTP / API Connection Layer
> **Applies to:** TypeScript, React, `frontend/src/api/`
> **Enforced by:** Code review
> **Last updated:** 2026-09-15
> **Status:** Current

## Overview

A step-by-step procedure for wiring a new backend entity into the frontend, from type definitions through Resource class to TanStack Query hooks and React components.

For schema-driven CRUD entities (the most common case), the `CrudResource<T>` base class provides `list`, `get`, `create`, `update`, `remove`, `related`, and `checkUnique` out of the box — you only need to extend it and set the base path. For entities with custom endpoints beyond CRUD, extend `Resource<T>` and add typed methods.

## Purpose

Every new backend entity added to the frontend follows the same wiring path: define types, create a Resource class, register it in the entity resource factory, create hooks, re-export types, consume in components. Without a standard sequence, developers forget steps (factory registration, cache invalidation, `enabled` guards) or skip the Resource layer entirely and call the pipeline raw, losing type safety and consistency.

This guide makes the wiring repeatable and verifiable. Follow the five steps, then run the checklist at the end.

## Structure

The wiring has five steps, each producing one file or one section of a file:

```
Step 1  ──→  Step 2  ──→  Step 3  ──→  Step 4  ──→  Step 5
Types         Resource       Factory        Hooks          Component
(schema)      (resource)     (factory)      (hooks/)       (features/)
```

| Step | Layer | File | What you do |
|------|-------|------|-------------|
| 1 | Types | `src/schema/config.ts` + `src/schema/types.ts` | Add the entity to the schema config with field definitions, or define custom response/request interfaces for non-CRUD endpoints |
| 2 | Resource | `src/api/resources/entity-resources.ts` (CRUD) or `src/api/resources/<entity>-resource.ts` (custom) | Extend `CrudResource<T>` for CRUD entities, or `Resource<T>` for custom endpoints |
| 3 | Factory | `src/api/resources/entity-resource-factory.ts` | Register the new entity type in `BASE_PATHS` and the `getEntityResource` switch |
| 4 | Hooks | `src/hooks/` | Use `getEntityResource(type)` in query/mutation hooks, or create a module singleton for custom resources |
| 5 | Component | `src/components/` or `src/routes/` | Import hooks, render data, handle loading/error states |

## Step-by-Step Procedure

### Step 1 — Define the Entity in the Schema (CRUD) or Types (Custom)

**For schema-driven CRUD entities** (the most common case), add the entity config to `src/schema/config.ts`:

```typescript
// frontend/src/schema/config.ts

// 1. Add the entity type to EntityType in src/schema/types.ts
export type EntityType = 'customer' | 'site' | 'equipment' | 'technician' | 'work_order' | 'invoice';

// 2. Add the entity config in SCHEMA
const SCHEMA: Record<EntityType, EntityConfig> = {
  // ...existing entries...
  invoice: {
    displayName: 'Invoice',
    collectionKey: 'invoices',
    // field definitions, tag maps, etc.
  },
};

// 3. Add seed data in src/api/seed.ts
```

**For non-CRUD endpoints** with custom response types, define the interfaces directly in the resource file:

```typescript
// frontend/src/api/resources/invoice-resource.ts

/** Single invoice record. */
export interface InvoiceSummary {
  readonly id: string;
  readonly amount: number;
  readonly status: string;
}
```

**Rules:**

- Use `readonly` on all fields — response types represent server data that the frontend should not mutate
- Schema-driven entities go in `src/schema/`; custom response types go in the resource file
- Name single records `<Entity>Summary` or `<Entity>Response`
- Put request body types alongside the response types

### Step 2 — Create the Resource Class

**For CRUD entities**, extend `CrudResource<T>` — it provides `list`, `get`, `create`, `update`, `remove`, `related`, and `checkUnique` automatically:

```typescript
// frontend/src/api/resources/entity-resources.ts

import { CrudResource } from './crud-resource';
import type { EntityRecord } from '@/schema/types';

export class InvoiceResource extends CrudResource<EntityRecord> {
  constructor(transport: Transport) {
    super('/api/invoices', transport);
  }
}
```

**For entities with custom endpoints**, extend `Resource<T>` and add typed methods that call `this.request()` directly:

```typescript
// frontend/src/api/resources/invoice-resource.ts

import type { Transport } from '@/http/types';
import { Resource } from '@/http/resource';

export class InvoiceResource extends Resource<InvoiceSummary> {
  constructor(transport: Transport) {
    super('/api/invoices', transport);
  }

  /**
   * Fetches a page of invoices.
   */
  readonly list = (page: number, size: number, signal?: AbortSignal): Promise<InvoicesPageResponse> => {
    return this.request<InvoicesPageResponse>('GET', '', {
      params: { page, size },
      signal,
    }).then(res => res.data);
  };

  /**
   * Approves an invoice — custom endpoint beyond CRUD.
   */
  readonly approve = (invoiceId: string): Promise<void> => {
    return this.request('PATCH', `/${encodeURIComponent(invoiceId)}/approve`)
      .then(res => { if (res.status === 204) return; return res.data; });
  };
}
```

**Rules:**

- **Always call `this.request()` directly** in CrudResource and custom Resource methods — never call `this.get()`/`this.post()` from a subclass, as they shadow the base class methods and cause infinite recursion
- `basePath` matches the backend controller prefix (e.g. `/api/invoices`)
- Use `encodeURIComponent()` on all dynamic URL segments
- Pass `signal` from the hook layer so TanStack Query can cancel requests
- For `PATCH`/`DELETE` that return 204, type the method as `Promise<void>` and handle the 204 status

### Step 3 — Register in the Entity Resource Factory

For CRUD entities, register the new type in the factory so hooks can look it up by entity type:

```typescript
// frontend/src/api/resources/entity-resource-factory.ts

// 1. Add the base path mapping
const BASE_PATHS: Record<string, string> = {
  customer: '/api/customers',
  site: '/api/sites',
  equipment: '/api/equipment',
  technician: '/api/technicians',
  work_order: '/api/work-orders',
  invoice: '/api/invoices',  // ← add this
};

// 2. Add the case in getEntityResource
export function getEntityResource(type: EntityType, transport?: Transport): CrudResource<EntityRecord> {
  const basePath = BASE_PATHS[type];
  if (!basePath) throw new Error(`Unknown entity type: ${type}`);
  // ...caching logic...
}
```

For non-CRUD resources with custom hooks, skip this step and create a module-level singleton instead (see Step 4).

### Step 4 — Create the Hooks

**For CRUD entities** using the factory pattern, use `getEntityResource(type)` in hooks:

```typescript
// frontend/src/hooks/useInvoices.ts

import { useQuery } from '@tanstack/react-query';
import { getEntityResource } from '@/api/resources/entity-resource-factory';

export const useInvoicesQuery = (page: number, size: number) => {
  return useQuery({
    queryKey: ['list', 'invoice', page, size],
    queryFn: ({ signal }) => getEntityResource('invoice').list({ page, size, signal }),
  });
};
```

**For custom resources** with a module singleton:

```typescript
// frontend/src/hooks/useInvoices.ts

import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
import { InvoiceResource } from '@/api/resources/invoice-resource';
import { getTransport } from '@/api/transport-resolver';

const invoiceResource = new InvoiceResource(getTransport());

export const useInvoicesQuery = (page: number, size: number) => {
  return useQuery({
    queryKey: ['invoices', page, size],
    queryFn: ({ signal }) => invoiceResource.list(page, size, signal),
  });
};

export const useApproveInvoiceMutation = () => {
  const queryClient = useQueryClient();
  return useMutation({
    mutationFn: (invoiceId: string) => invoiceResource.approve(invoiceId),
    onSuccess: () => {
      void queryClient.invalidateQueries({ queryKey: ['invoices'] });
    },
  });
};
```

**Rules:**

- CRUD entities use `getEntityResource(type)` from the factory — no manual instantiation
- Custom resources use `new XResource(getTransport())` as a module-level singleton
- Always use `getTransport()` from `@/api/transport-resolver` — never import `request` or `createApiClient` directly in hooks
- Query keys follow the pattern `['<entity>', ...distinguishingValues]`
- For mutations, invalidate the entity's query cache on success
- Pass `signal` from the query function context to the resource method so TanStack Query can abort stale requests

### Step 5 — Use the Hooks in React Components

Import hooks in the component and handle loading, error, and success states.

```tsx
// frontend/src/routes/_app/invoices/index.tsx

import { useInvoicesQuery } from '@/hooks/useInvoices';

export function InvoicesListPage() {
  const { data, isLoading, error } = useInvoicesQuery(0, 20);

  if (isLoading) return <div>Loading invoices...</div>;
  if (error) return <div>Failed to load invoices</div>;

  return (
    <ul>
      {data?.items.map((invoice) => (
        <li key={invoice.id}>{invoice.amount}</li>
      ))}
    </ul>
  );
}
```

**Rules:**

- Never call resource methods directly in components — always go through hooks
- Handle all three states: `isLoading`, `error`, and the data-present case

## Worked Example: Adding a CRUD Entity

This example adds a `Product` entity to the schema-driven CRUD system.

### Step 1: Schema

```typescript
// frontend/src/schema/types.ts — add 'product' to EntityType
export type EntityType = 'customer' | 'site' | 'equipment' | 'technician' | 'work_order' | 'product';

// frontend/src/schema/config.ts — add the entity config
const SCHEMA: Record<EntityType, EntityConfig> = {
  // ...existing entries...
  product: {
    displayName: 'Product',
    collectionKey: 'products',
    fields: [
      { key: 'name', label: 'Name', type: 'text', required: true },
      { key: 'price', label: 'Price', type: 'number', required: true },
      { key: 'status', label: 'Status', type: 'tag', tagFamily: 'status' },
    ],
    tagFamilies: { status: ['active', 'discontinued'] },
    storeKey: 'products',
  },
};

// frontend/src/api/seed.ts — add seed data
```

### Step 2: Resource

```typescript
// frontend/src/api/resources/entity-resources.ts — add the class
import { CrudResource } from './crud-resource';
import type { EntityRecord } from '@/schema/types';

export class ProductResource extends CrudResource<EntityRecord> {
  constructor(transport: Transport) {
    super('/api/products', transport);
  }
}
```

### Step 3: Factory Registration

```typescript
// frontend/src/api/resources/entity-resource-factory.ts — add to BASE_PATHS
const BASE_PATHS: Record<string, string> = {
  // ...existing entries...
  product: '/api/products',
};

// Add the case in getEntityResource (it works automatically via BASE_PATHS lookup)
```

### Step 4: Hooks

```typescript
// frontend/src/hooks/useProducts.ts
import { useQuery } from '@tanstack/react-query';
import { getEntityResource } from '@/api/resources/entity-resource-factory';

export const useProductsQuery = (opts?: { page?: number; size?: number }) => {
  return useQuery({
    queryKey: ['list', 'product', opts?.page, opts?.size],
    queryFn: ({ signal }) => getEntityResource('product').list({ ...opts, signal }),
  });
};
```

### Step 5: Component

```tsx
// frontend/src/routes/_app/products/index.tsx
import { useProductsQuery } from '@/hooks/useProducts';

export function ProductsListPage() {
  const { data, isLoading, error } = useProductsQuery({ page: 0, size: 20 });

  if (isLoading) return <div>Loading products...</div>;
  if (error) return <div>Failed to load products</div>;

  return (
    <ul>
      {data?.items.map((product) => (
        <li key={product.id}>{product.name}</li>
      ))}
    </ul>
  );
}
```

## Checklist

After adding a new API entry, verify each item:

- [ ] Entity type added to `EntityType` union in `src/schema/types.ts` (for CRUD entities)
- [ ] Entity config added to `SCHEMA` in `src/schema/config.ts` (for CRUD entities)
- [ ] Seed data added in `src/api/seed.ts` (for CRUD entities)
- [ ] Resource class extends `CrudResource<T>` (CRUD) or `Resource<T>` (custom)
- [ ] Resource methods call `this.request()` directly — never `this.get()`/`this.post()` from a subclass
- [ ] Resource methods use `encodeURIComponent()` on dynamic URL segments
- [ ] Resource methods pass `signal` through to support request cancellation
- [ ] Base path registered in `entity-resource-factory.ts` `BASE_PATHS` (for CRUD entities)
- [ ] Hooks use `getEntityResource(type)` (CRUD) or module singleton with `getTransport()` (custom)
- [ ] Mutation hooks invalidate the entity's query cache on `onSuccess`
- [ ] Components import hooks, not resource methods directly
- [ ] `yarn lint` passes
- [ ] `yarn build` passes (typecheck + build)
- [ ] No direct `axios` imports added outside `http/transport.ts`

## Anti-Pattern (What to Avoid)

### Skipping the Resource layer

```typescript
// ❌ Calls the pipeline raw, losing type safety and basePath convention
import { getTransport } from '@/api/transport-resolver';

const fetchInvoices = async (page: number) => {
  const transport = getTransport();
  const res = await transport({
    config: { url: '/api/invoices', method: 'GET', headers: {} },
    meta: {},
  });
  return res.data;
};
```

**Why this is wrong:** This bypasses the `Resource` / `CrudResource` base class, losing automatic `Content-Type` header injection, `basePath` convention, 204 handling, and the typed method pattern that makes resources discoverable and consistent.

### Calling this.get() from a subclass

```typescript
// ❌ Causes infinite recursion — CrudResource.get() shadows Resource.get()
export class InvoiceResource extends CrudResource<EntityRecord> {
  readonly list = (opts?: ListOptions) => {
    return this.get<InvoiceListResponse>('', { params: opts }); // ← infinite recursion
  };
}
```

**Why this is wrong:** `CrudResource.get(id)` and `Resource.get(path)` have different signatures. When a subclass calls `this.get()` without arguments matching the subclass signature, it recursively calls itself. Always use `this.request()` directly in subclass methods.

### Missing cache invalidation in mutations

```typescript
// ❌ After creating a record, the list still shows stale data
export const useCreateInvoiceMutation = () => {
  return useMutation({
    mutationFn: (data: CreateInvoiceRequest) => getEntityResource('invoice').create(data),
    // no onSuccess → stale query cache
  });
};
```

**Why this is wrong:** Without `queryClient.invalidateQueries({ queryKey: ['list', 'invoice'] })`, the list query keeps serving the cached response. The new record does not appear until the cache expires or a manual refetch.

## When to Apply

- A new backend entity needs frontend CRUD access (use `CrudResource<T>` + factory)
- An existing entity gains custom endpoints beyond CRUD (extend `Resource<T>` with custom methods)
- A one-off endpoint that will have multiple operations sharing a base path

## When NOT to Apply

- A single one-off request with no shared base path — call `getTransport()` directly
- An endpoint that returns a non-JSON response (e.g. file download) — call `getTransport()` and handle the `ResponseContext` directly
- An endpoint requiring a different `Content-Type` — override the header in the resource method's `config` argument rather than abandoning the Resource class

## Escape Hatch

If a resource method needs to bypass `Content-Type: application/json`, pass the override in the `config` argument:

```typescript
readonly uploadLogo = (id: string, file: File): Promise<void> => {
  return this.request<void>('POST', `/${encodeURIComponent(id)}/logo`, {
    data: file,
    headers: { 'Content-Type': 'multipart/form-data' },
  }).then(res => res.data);
};
```

For methods that need access to the full `ResponseContext` (e.g. to read a `Location` header), call `this.request()` and work with the returned `ResponseContext` directly.

## Detection

In code review, look for:

- Direct `getTransport()` or `axios` calls in hook files or components — these should go through a Resource
- Subclass methods calling `this.get()` / `this.post()` — causes infinite recursion, use `this.request()` instead
- Resources that import React or TanStack Query — resources are framework-agnostic
- Mutation hooks missing `onSuccess` cache invalidation
- Missing `encodeURIComponent()` on dynamic URL segments
- Missing `signal` passthrough on resource methods used by query hooks
- Missing `BASE_PATHS` entry in `entity-resource-factory.ts` for new CRUD entities

## Related Patterns

- [Resource-Pattern-Guide](Resource-Pattern-Guide) — how to create and wire typed Resource classes
- [Middleware-Authoring-Guide](Middleware-Authoring-Guide) — how middlewares intercept requests before they reach the transport

## See Also

- [API-Connection-Layer](API-Connection-Layer) — full architecture overview of the middleware pipeline
- `frontend/src/api/resources/crud-resource.ts` — CrudResource base class with 7 CRUD methods
- `frontend/src/api/resources/entity-resources.ts` — concrete entity resource classes
- `frontend/src/api/resources/entity-resource-factory.ts` — cached factory for CRUD resources
- `frontend/src/api/mock-transport.ts` — mock transport that routes URLs to mockDb
- `frontend/src/hooks/useEntityList.ts` — TanStack Query hooks using the factory pattern
