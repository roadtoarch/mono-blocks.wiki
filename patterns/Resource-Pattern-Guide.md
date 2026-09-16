---
type: Pattern
title: Resource Pattern Guide
description: How to create typed Resource classes, extend CrudResource for CRUD entities, and handle 204 responses
last_updated: '2026-09-15'
---

# Pattern: Resource Pattern Guide

> **Type:** Pattern
> **Domain:** HTTP / API Connection Layer
> **Applies to:** TypeScript, `frontend/src/api/`
> **Enforced by:** Code review
> **Last updated:** 2026-09-15
> **Status:** Current

## Overview

`Resource<T>` is a base class that wraps a `Transport` function with typed convenience methods for common HTTP patterns (GET, POST, PATCH, DELETE). `CrudResource<T>` extends it with full CRUD operations (`list`, `get`, `create`, `update`, `remove`, `related`, `checkUnique`). Concrete resources extend one of these, set a `basePath`, and add entity-specific methods with accurate type signatures.

## Purpose

Each backend entity needs a consistent way to call the API pipeline without repeating URL construction, header setup, and 204 handling. The Resource base class provides that consistency, ensuring every request flows through the middleware pipeline while keeping resource methods type-safe and framework-agnostic.

`CrudResource<T>` goes further — for the common case of schema-driven CRUD entities, it provides all 7 standard operations in one class, eliminating boilerplate per entity type.

Without this pattern, every hook or service would construct URLs by hand, set `Content-Type` inline, and handle 204 responses ad hoc — leading to divergent patterns and missed edge cases.

## Structure

### Resource<T> — Base Class

```typescript
class Resource<T> {
  protected readonly basePath: string;
  protected readonly transport: Transport;

  constructor(basePath: string, transport: Transport);

  protected get<R = T>(path?: string, config?: Partial<RequestConfig>): Promise<R>;
  protected post<R = T>(path?: string, data?: unknown, config?: Partial<RequestConfig>): Promise<R>;
  protected patch<R = T>(path?: string, data?: unknown, config?: Partial<RequestConfig>): Promise<R | undefined>;
  protected del<R = T>(path?: string, config?: Partial<RequestConfig>): Promise<R | undefined>;

  protected request<R = unknown>(method: HttpMethod, path: string, config?: Partial<RequestConfig>): Promise<ResponseContext<R>>;
}
```

Key design decisions:

- `basePath` is set once in the subclass constructor (e.g. `/api/users`)
- `path` arguments are appended to `basePath` (should start with `/`)
- `request()` builds the full `RequestContext` with `Content-Type: application/json`
- `patch` and `del` return `undefined` when the server responds with 204 No Content

### CrudResource<T> — CRUD Extension

```typescript
class CrudResource<T extends EntityRecord> extends Resource<T> {
  constructor(basePath: string, transport: Transport);

  list(opts?: ListOptions): Promise<ListResponse>;
  get(id: string, config?: Partial<RequestConfig>): Promise<T>;
  create(values: Partial<T>): Promise<T>;
  update(id: string, values: Partial<T>): Promise<T>;
  remove(id: string): Promise<DeleteResponse>;
  related(id: string): Promise<RelatedResult>;
  checkUnique(key: string, value: string, excludeId?: string): Promise<UniqueCheckResponse>;
}
```

REST mapping:

| Method | HTTP | URL pattern |
|--------|------|-------------|
| `list(opts)` | `GET` | `/api/{collection}?page=&size=&q=&...` |
| `get(id)` | `GET` | `/api/{collection}/{id}` |
| `create(values)` | `POST` | `/api/{collection}` |
| `update(id, values)` | `PATCH` | `/api/{collection}/{id}` |
| `remove(id)` | `DELETE` | `/api/{collection}/{id}` |
| `related(id)` | `GET` | `/api/{collection}/{id}/related` |
| `checkUnique(key, value)` | `GET` | `/api/{collection}/check-unique?key=&value=` |

**Important:** All CrudResource methods call `this.request()` directly — never `this.get()`/`this.post()` from a subclass, as they cause infinite recursion due to method shadowing.

## Canonical Example

### CRUD Entity Resource (most common)

Source: `frontend/src/api/resources/entity-resources.ts`

```typescript
import { CrudResource } from './crud-resource';
import type { EntityRecord } from '@/schema/types';
import type { Transport } from '@/http/types';

export class CustomerResource extends CrudResource<EntityRecord> {
  constructor(transport: Transport) {
    super('/api/customers', transport);
  }
}

export class SiteResource extends CrudResource<EntityRecord> {
  constructor(transport: Transport) {
    super('/api/sites', transport);
  }
}

export class EquipmentResource extends CrudResource<EntityRecord> {
  constructor(transport: Transport) {
    super('/api/equipment', transport);
  }
}

export class TechnicianResource extends CrudResource<EntityRecord> {
  constructor(transport: Transport) {
    super('/api/technicians', transport);
  }
}

export class WorkOrderResource extends CrudResource<EntityRecord> {
  constructor(transport: Transport) {
    super('/api/work-orders', transport);
  }
}
```

Each resource:
1. Extends `CrudResource<EntityRecord>`, which extends `Resource<EntityRecord>`
2. Sets `basePath` to the REST collection path (e.g. `/api/customers`)
3. Inherits all 7 CRUD methods (`list`, `get`, `create`, `update`, `remove`, `related`, `checkUnique`)

### Custom Resource (non-CRUD endpoints)

For entities with endpoints beyond standard CRUD, extend `Resource<T>` and add typed methods:

```typescript
import type { Transport } from '@/http/types';
import { Resource } from '@/http/resource';

export interface UserSummary {
  readonly id: string;
  readonly username: string;
  readonly email: string | null;
  readonly enabled: boolean;
  readonly roles: readonly string[];
}

export class UserResource extends Resource<UserSummary> {
  constructor(transport: Transport) {
    super('/api/users', transport);
  }

  readonly list = (page: number, size: number, signal?: AbortSignal): Promise<UsersPageResponse> => {
    return this.request<UsersPageResponse>('GET', '', {
      params: { page, size },
      signal,
    }).then(res => res.data);
  };

  readonly invite = (request: InviteUserRequest): Promise<string> => {
    return this.request<string>('POST', '/invite', { data: request })
      .then(res => res.data);
  };

  readonly updateStatus = async (userId: string, enabled: boolean): Promise<void> => {
    const res = await this.request('PATCH', `/${encodeURIComponent(userId)}/status`, { data: { enabled } });
    if (res.status === 204) return;
  };

  readonly updateRoles = async (userId: string, roles: string[]): Promise<void> => {
    const res = await this.request('PATCH', `/${encodeURIComponent(userId)}/roles`, { data: { roles } });
    if (res.status === 204) return;
  };
}
```

**Critical:** Always call `this.request()` directly in custom methods — never `this.get()`/`this.post()` from a subclass, as method shadowing causes infinite recursion.

## Anti-Pattern (What to Avoid)

### Calling this.get() from a subclass

```typescript
// ❌ Infinite recursion — CrudResource.get(id) shadows Resource.get(path)
export class CustomerResource extends CrudResource<EntityRecord> {
  readonly list = (opts?: ListOptions) => {
    return this.get<ListResponse>('', { params: opts }); // ← infinite recursion
  };
}
```

**Why this is wrong:** When a subclass overrides a base class method (e.g. `CrudResource.get(id)` shadows `Resource.get(path)`), calling `this.get()` from the subclass hits the subclass's own method, causing infinite recursion. Always call `this.request()` directly.

### Constructing URLs outside the Resource

```typescript
// ❌ Bypasses basePath convention and Content-Type header
import { getTransport } from '@/api/transport-resolver';

const fetchUsers = async (page: number) => {
  const transport = getTransport();
  const res = await transport({
    config: {
      url: `/api/users?page=${page}&size=20`,
      method: 'GET',
      headers: { 'Content-Type': 'application/json' },
    },
    meta: {},
  });
  return res.data;
};
```

**Why this is wrong:** Manual URL construction duplicates the base path and header setup that `Resource` handles. It also string-interpolates query params instead of using the structured `params` field, which skips axios's built-in serialization and encoding.

### Ignoring 204 responses

```typescript
// ❌ Assumes every PATCH returns a body
const updateStatus = async (userId: string, enabled: boolean) => {
  const res = await this.request('PATCH', `/${userId}/status`, { data: { enabled } });
  return res.data; // res.data is undefined when server returns 204
};
```

**Why this is wrong:** The `patch` and `del` methods return `R | undefined` because 204 No Content has no body. Accessing properties on `undefined` causes runtime errors. The correct pattern is to return `void` when the endpoint is known to return 204.

## How to Create a New Resource

1. **For CRUD entities** — extend `CrudResource<T>` in `entity-resources.ts`:

   ```typescript
   import { CrudResource } from './crud-resource';
   import type { EntityRecord } from '@/schema/types';
   import type { Transport } from '@/http/types';

   export class InvoiceResource extends CrudResource<EntityRecord> {
     constructor(transport: Transport) {
       super('/api/invoices', transport);
     }
   }
   ```

   Then register it in `entity-resource-factory.ts`:
   
   ```typescript
   const BASE_PATHS: Record<string, string> = {
     // ...existing entries...
     invoice: '/api/invoices',
   };
   ```

2. **For custom endpoints** — extend `Resource<T>` and add typed methods:

   ```typescript
   import type { Transport } from '@/http/types';
   import { Resource } from '@/http/resource';

   export interface ThingResponse {
     readonly id: string;
     readonly name: string;
   }

   export class ThingResource extends Resource<ThingResponse> {
     constructor(transport: Transport) {
       super('/api/things', transport);
     }

     readonly list = (signal?: AbortSignal): Promise<ThingResponse[]> => {
       return this.request<ThingResponse[]>('GET', '', { signal }).then(res => res.data);
     };

     readonly create = (data: Omit<ThingResponse, 'id'>): Promise<ThingResponse> => {
       return this.request<ThingResponse>('POST', '', { data }).then(res => res.data);
     };
   }
   ```

3. **Wire into hooks** using `getEntityResource(type)` (CRUD) or module singleton (custom):

   ```typescript
   // CRUD factory pattern
   import { getEntityResource } from '@/api/resources/entity-resource-factory';

   export const useInvoicesQuery = () => {
     return useQuery({
       queryKey: ['list', 'invoice'],
       queryFn: ({ signal }) => getEntityResource('invoice').list({ signal }),
     });
   };

   // Custom singleton pattern
   import { getTransport } from '@/api/transport-resolver';
   const thingResource = new ThingResource(getTransport());

   export const useThingsQuery = () => {
     return useQuery({
       queryKey: ['things'],
       queryFn: ({ signal }) => thingResource.list(signal),
     });
   };
   ```

## Path Appending Rules

The `request` method builds the full URL as `basePath + path`:

```typescript
// basePath = '/api/customers'

this.request('GET', '')              // → /api/customers
this.request('GET', '/check-unique') // → /api/customers/check-unique
this.request('GET', `/${id}`)        // → /api/customers/{id}
this.request('PATCH', `/${id}`, { data: values })  // → /api/customers/{id}
```

Always start `path` with `/` (or pass `''` for the base). The `basePath` does not include a trailing slash, and the `path` should not include a leading slash duplication.

Use `encodeURIComponent()` for dynamic segments to handle special characters in IDs:

```typescript
this.request('GET', `/${encodeURIComponent(userId)}`)
```

## 204 No Content Handling

`patch` and `del` in `Resource<T>` check for HTTP 204 and return `undefined`:

```typescript
protected async patch<R = T>(path = '', data?: unknown, config?: Partial<RequestConfig>): Promise<R | undefined> {
  const res = await this.request<R>('PATCH', path, { ...config, data });
  if (res.status === 204) return undefined;
  return res.data;
}
```

`CrudResource` methods handle 204 internally:

```typescript
async update(id: string, values: Partial<T>): Promise<T> {
  const res = await this.request<T>('PATCH', id, { data: values });
  if (res.status === 204) return undefined as T;
  return res.data;
}
```

When an endpoint is known to return 204, type the method as returning `Promise<void>`:

```typescript
readonly updateStatus = async (userId: string, enabled: boolean): Promise<void> => {
  const res = await this.request('PATCH', `/${encodeURIComponent(userId)}/status`, { data: { enabled } });
  if (res.status === 204) return;
};
```

`get` and `post` do not handle 204 — they always return `res.data`. If an endpoint might return 204 on GET or POST, call `request()` directly and check `res.status`.

## Entity Resource Factory

For CRUD entities, the `getEntityResource(type)` factory provides cached resource instances:

```typescript
import { getEntityResource } from '@/api/resources/entity-resource-factory';

// Returns a cached CrudResource<EntityRecord> for the given entity type
const resource = getEntityResource('customer');
await resource.list({ page: 0, size: 20 });
```

The factory caches resources by type. If the transport changes (e.g. swapping from mock to real backend), call `clearResourceCache()` to invalidate cached resources:

```typescript
import { clearResourceCache } from '@/api/resources/entity-resource-factory';
import { setTransport } from '@/api/transport-resolver';

setTransport(realTransport);
clearResourceCache();
```

## Wiring into TanStack Query

Resources are **framework-agnostic** — they have no React imports. The wiring happens in the hooks layer:

| Layer | File | Owns |
| ------- | ------ | ------ |
| Resource | `api/resources/*` | API methods, request/response types |
| Factory | `api/resources/entity-resource-factory.ts` | Cached CRUD resource lookup by entity type |
| Transport | `api/transport-resolver.ts` | Which transport the app uses (mock or real) |
| Hooks | `hooks/` | TanStack Query `queryFn`/`mutationFn`, cache invalidation |

For CRUD entities, hooks use the factory:

```typescript
import { getEntityResource } from '@/api/resources/entity-resource-factory';

export const useEntityList = (type: EntityType, opts?: ListOptions) => {
  return useQuery({
    queryKey: ['list', type, opts?.page, opts?.size],
    queryFn: ({ signal }) => getEntityResource(type).list({ ...opts, signal }),
  });
};
```

For custom resources, the hook file creates the resource as a **module-level singleton** using `getTransport()`:

```typescript
import { getTransport } from '@/api/transport-resolver';
const userResource = new UserResource(getTransport());
```

This ensures one instance per module, avoiding redundant construction while keeping the resource itself stateless. When the transport is swapped via `setTransport()`, the singleton still references the old transport — call `clearResourceCache()` and re-create singletons.

Mutations invalidate the relevant query cache on success:

```typescript
export const useDeleteEntity = () => {
  const queryClient = useQueryClient();
  return useMutation({
    mutationFn: ({ type, id }: { type: EntityType; id: string }) =>
      getEntityResource(type).remove(id),
    onSuccess: (_data, { type }) => {
      void queryClient.invalidateQueries({ queryKey: ['list', type] });
      void queryClient.invalidateQueries({ queryKey: ['detail', type] });
    },
  });
};
```

## When to Apply

- An API endpoint family shares a common base path (e.g. `/api/customers`, `/api/users`)
- Multiple methods operate on the same entity type
- The endpoint needs typed request/response contracts
- The hook layer should be separated from the HTTP details
- CRUD operations follow standard REST patterns (use `CrudResource<T>`)

## When NOT to Apply

- A single one-off request — use `getTransport()` directly instead of creating a resource class
- The endpoint does not follow REST conventions — call `getTransport()` or `transport()` with a custom config
- The endpoint requires a different `Content-Type` (e.g. multipart form) — override the header in the method's `config` argument

## Escape Hatch

If a resource method needs to bypass the default `Content-Type: application/json`, pass the override in the `config` argument:

```typescript
readonly uploadAvatar = (file: File): Promise<AvatarResponse> => {
  return this.request<AvatarResponse>('POST', '/avatar', {
    data: file,
    headers: { 'Content-Type': 'multipart/form-data' },
  }).then(res => res.data);
};
```

For methods that need access to the full `ResponseContext` (e.g. to read a `Location` header), call `this.request()` and work with the returned `ResponseContext` directly instead of unwrapping `.data`.

## Detection

In code review, look for:

- Direct `axios` imports or `getTransport()` calls in hook files — these should go through a Resource
- Subclass methods calling `this.get()` / `this.post()` — causes infinite recursion, use `this.request()` instead
- Resources that import React or TanStack Query — resources are framework-agnostic
- Missing `encodeURIComponent()` on dynamic URL segments — unescaped IDs cause routing errors
- `patch`/`del` return types that ignore the `undefined` case for 204 endpoints

## Related Patterns

- [Middleware-Authoring-Guide](Middleware-Authoring-Guide) — how middlewares intercept requests before they reach the transport
- [New-API-Entry-Guide](New-API-Entry-Guide) — step-by-step procedure for wiring new backend entities
- [API-Connection-Layer](API-Connection-Layer) — full architecture overview of the pipeline

## See Also

- `frontend/src/http/resource.ts` — `Resource<T>` base class source
- `frontend/src/api/resources/crud-resource.ts` — `CrudResource<T>` with 7 CRUD methods
- `frontend/src/api/resources/entity-resources.ts` — concrete entity resource classes
- `frontend/src/api/resources/entity-resource-factory.ts` — cached factory for CRUD resources
- `frontend/src/api/mock-transport.ts` — mock transport that routes URLs to mockDb
- `frontend/src/hooks/useEntityList.ts` — TanStack Query hooks using the factory pattern
