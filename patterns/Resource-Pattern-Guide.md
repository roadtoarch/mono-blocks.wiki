---
type: Pattern
title: Resource Pattern Guide
description: How to create typed Resource classes, extend CrudResource for CRUD entities, and handle 204 responses
last_updated: '2026-10-21'
---

# Pattern: Resource Pattern Guide

> **Type:** Pattern
> **Domain:** HTTP / API Connection Layer
> **Applies to:** TypeScript, `frontend/src/api/`
> **Enforced by:** Code review
> **Last updated:** 2026-10-21
> **Status:** Current

## Overview

`Resource<T>` is a base class that wraps a `Transport` function with typed convenience methods for common HTTP patterns (GET, POST, PATCH, DELETE). `CrudResource<T>` extends it with the full CRUD surface (`list`, `create`, `update`, `remove`, `listTypes`, `relationships`, `events`, `related`, `checkUnique`). Concrete resources extend one of these and add entity-specific methods with accurate type signatures.

> Porting this base class into a different codebase? The [Porting the HTTP Layer to Another Project](Porting-HTTP-Layer-to-Another-Project) guide carries the canonical `Resource<T>` with the complete source of the whole HTTP layer.

## Purpose

Each backend entity needs a consistent way to call the API pipeline without repeating URL construction, header setup, and 204 handling. The Resource base class provides that consistency, ensuring every request flows through the middleware pipeline while keeping resource methods type-safe and framework-agnostic.

`CrudResource<T>` goes further — for the common case of schema-driven CRUD entities, it provides the whole entity surface in one class, eliminating boilerplate per entity type.

Without this pattern, every hook or service would construct URLs by hand, set `Content-Type` inline, and handle 204 responses ad hoc — leading to divergent patterns and missed edge cases.

## Structure

### Resource<T> — Base Class

```typescript
class Resource<T = unknown> {
  readonly basePath: string;
  readonly transport: Transport;

  constructor(basePath: string, transport: Transport);

  async get<R = T>(path?: string, config?: Partial<RequestConfig>): Promise<R>;
  protected post<R = T>(path?: string, data?: unknown, config?: Partial<RequestConfig>): Promise<R>;
  protected patch<R = T>(path?: string, data?: unknown, config?: Partial<RequestConfig>): Promise<R | undefined>;
  protected del<R = T>(path?: string, config?: Partial<RequestConfig>): Promise<R | undefined>;

  protected request<R = T>(method: HttpMethod, path: string, config?: Partial<RequestConfig>): Promise<R>;
}
```

`request()` resolves with the **deserialised body**, not the whole `ResponseContext`. A non-2xx status never resolves — the transport throws an `HttpError` (or a `RedirectError` for a 3xx), so a caller never has to inspect a status code to know whether the call succeeded.

> **Known defect in the tracked `frontend/`.** The tracked `frontend/src/http/types.ts` has no `RedirectError` — the hierarchy is `ApiError` → `HttpError` / `NetworkError` / `AbortError` — and `frontend/src/http/resource.ts` throws a plain `HttpError` for any status outside 2xx, so a 3xx surfaces as `HttpError`, not `RedirectError`. The tracked `frontend/src/http/transport.ts` also sets `validateStatus: () => true`, so every status resolves and the error is raised outside the middleware pipeline. The canonical model — 3xx is not a success, surfaces as `RedirectError`, and is never retried — is specified in [API Connection Layer Pattern](API-Connection-Layer-Pattern) and [ADR-004: HTTP Layer Contract for Ports](ADR-004-HTTP-Layer-Contract-for-Ports) and carried in full by the [porting guide](Porting-HTTP-Layer-to-Another-Project). A porting project should implement the canonical model, not copy the tracked file.

Key design decisions:

- `basePath` is set once in the subclass constructor (e.g. `/api/users`)
- `path` arguments are appended to `basePath` (should start with `/`)
- `request()` builds the full `RequestContext` with `Content-Type: application/json`
- `patch` and `del` return `undefined` when the server responds with 204 No Content

### CrudResource<T> — CRUD Extension

```typescript
class CrudResource<T extends EntityRecord> extends Resource<T> {
  /** Discriminator sent as `entity_type` on every request. */
  readonly entityType: EntityType;

  constructor(entityType: EntityType, transport: Transport);

  list(query?: EntityListQuery): Promise<Page<T>>;
  create(values: Record<string, unknown>): Promise<T>;
  update(id: string, values: Record<string, unknown>): Promise<T>;
  remove(id: string): Promise<void>;
  listTypes(): Promise<string[]>;
  related(id: string): Promise<RelatedResult>;
  checkUnique(key: string, value: unknown, excludeId?: string): Promise<boolean>;
}
```

REST mapping — every entity type shares the single `/api/entities` collection and is discriminated by the `entity_type` query parameter or body field:

| Method | HTTP | URL pattern |
|--------|------|-------------|
| `list(query)` | `GET` | `/api/entities?entity_type=&page=&size=&search=&status=&sort=` |
| `create(values)` | `POST` | `/api/entities` |
| `update(id, values)` | `PATCH` | `/api/entities/{id}` |
| `remove(id)` | `DELETE` | `/api/entities/{id}` |
| `listTypes()` | `GET` | `/api/entities/types` |
| `related(id)` | `GET` | `/api/entities/{id}` + `/relationships` + `/events` |
| `checkUnique(key, value)` | `GET` | `/api/entities/check-unique?entity_type=&key=&value=` |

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
    super('customer', transport);
  }
}

export class SiteResource extends CrudResource<EntityRecord> {
  constructor(transport: Transport) {
    super('site', transport);
  }
}

export class EquipmentResource extends CrudResource<EntityRecord> {
  constructor(transport: Transport) {
    super('equipment', transport);
  }
}

export class TechnicianResource extends CrudResource<EntityRecord> {
  constructor(transport: Transport) {
    super('technician', transport);
  }
}

export class WorkOrderResource extends CrudResource<EntityRecord> {
  constructor(transport: Transport) {
    super('work_order', transport);
  }
}
```

Each resource:

1. Extends `CrudResource<EntityRecord>`, which extends `Resource<EntityRecord>`
2. Passes its **entity type** to `super(...)`; the collection path is `/api/entities` for every type
3. Inherits the CRUD methods (`list`, `create`, `update`, `remove`, `listTypes`, `related`, `checkUnique`)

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
    });
  };

  readonly invite = (request: InviteUserRequest): Promise<string> => {
    return this.request<string>('POST', '/invite', { data: request });
  };

  readonly updateStatus = async (userId: string, enabled: boolean): Promise<void> => {
    await this.request('PATCH', `/${encodeURIComponent(userId)}/status`, { data: { enabled } });
  };

  readonly updateRoles = async (userId: string, roles: string[]): Promise<void> => {
    await this.request('PATCH', `/${encodeURIComponent(userId)}/roles`, { data: { roles } });
  };
}
```

`request()` already resolves with the deserialised body, so there is nothing to unwrap. A 204 response resolves with no body, and `patch` / `del` turn that into `undefined`.

**Critical:** Always call `this.request()` directly in custom methods. It is the only helper whose signature does not change shape between the base class and a subclass, so it is the only call that cannot shadow itself.

## Anti-Pattern (What to Avoid)

### Calling this.get() from a subclass

```typescript
// ❌ CrudResource.get(id) shadows Resource.get(path)
export class CustomerResource extends CrudResource<EntityRecord> {
  readonly list = (opts?: ListOptions) => {
    return this.get<ListResponse>('', { params: opts }); // ← infinite recursion
  };
}
```

**Why this is wrong:** When a subclass overrides a base class method with a different shape (e.g. `CrudResource.get(id)` shadowing `Resource.get(path)`), calling `this.get()` from the subclass hits the subclass's own method, and the call recurses forever. The tracked `CrudResource` does not override `get`, so `this.get(path)` is safe today — but the hazard returns the moment a subclass adds a `get(id)`. Always call `this.request()` directly.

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
  return res.data; // res IS the body — there is no `.data` to read
};
```

**Why this is wrong:** `request()` resolves with the deserialised body, so `res` is already the payload. Reading `res.data` returns `undefined`. The `patch` and `del` helpers return `R | undefined` because 204 No Content has no body — access the resolved value directly, and type the method as returning `void` when the endpoint is known to return 204.

## How to Create a New Resource

1. **For CRUD entities** — extend `CrudResource<T>` in `entity-resources.ts`:

   ```typescript
   import { CrudResource } from './crud-resource';
   import type { EntityRecord } from '@/schema/types';
   import type { Transport } from '@/http/types';

   export class InvoiceResource extends CrudResource<EntityRecord> {
     constructor(transport: Transport) {
       super('invoice', transport);
     }
   }
   ```

   The constructor takes the **entity type**, not a base path. Every entity type shares the single `/api/entities` collection and is discriminated by the `entity_type` query parameter or body field, so there is no path map to register. The factory caches one `CrudResource` per `EntityType`; see [API Connection Layer Pattern](API-Connection-Layer-Pattern) for the registration steps.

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
       return this.request<ThingResponse[]>('GET', '', { signal });
     };

     readonly create = (data: Omit<ThingResponse, 'id'>): Promise<ThingResponse> => {
       return this.request<ThingResponse>('POST', '', { data });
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
// basePath = '/api/users'

this.request('GET', '')              // → /api/users
this.request('GET', '/check-unique') // → /api/users/check-unique
this.request('GET', `/${id}`)        // → /api/users/{id}
this.request('PATCH', `/${id}`, { data: values })  // → /api/users/{id}
```

Always start `path` with `/` (or pass `''` for the base). The `basePath` does not include a trailing slash, and the `path` should not include a leading slash duplication.

Use `encodeURIComponent()` for dynamic segments to handle special characters in IDs:

```typescript
this.request('GET', `/${encodeURIComponent(userId)}`)
```

## 204 No Content Handling

`patch` and `del` in `Resource<T>` resolve with `undefined` when the server answers 204 No Content:

```typescript
protected async patch<R = T>(path = '', data?: unknown, config?: Partial<RequestConfig>): Promise<R | undefined> {
  const res = await this.request<R>('PATCH', path, { ...config, data });
  // 204 No Content → undefined
  if ((res as unknown) === undefined || (res as unknown) === null) return undefined;
  return res;
}
```

`CrudResource` methods handle 204 internally by typing the result as `void`:

```typescript
async remove(id: string): Promise<void> {
  await this.request<unknown>('DELETE', id);
}
```

When an endpoint is known to return 204, type the method as returning `Promise<void>`:

```typescript
readonly updateStatus = async (userId: string, enabled: boolean): Promise<void> => {
  await this.request('PATCH', `/${encodeURIComponent(userId)}/status`, { data: { enabled } });
};
```

`get` and `post` do not handle 204 — they always resolve with the body the server sent. If an endpoint might return 204 on GET or POST, call `request()` directly and treat an empty body as no result.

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
  });
};
```

`request()` resolves with the body, so there is no `.data` to unwrap. A method that needs a response **header** (a `Location`, a rate-limit counter) cannot get it from `request()` — the body is all it returns. Read it from the `headers` middleware instead: configure `extractHeaders` on the client and read `res.meta.headers` in the caller.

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
- [API Connection Layer Pattern](API-Connection-Layer-Pattern) — full architecture overview of the pipeline
- [Porting-HTTP-Layer-to-Another-Project](Porting-HTTP-Layer-to-Another-Project) — the canonical `Resource<T>` and the rest of the HTTP layer to copy into a different codebase

## See Also

- `frontend/src/http/resource.ts` — `Resource<T>` base class source
- `frontend/src/api/resources/crud-resource.ts` — `CrudResource<T>` and the full REST mapping
- `frontend/src/api/resources/entity-resources.ts` — concrete entity resource classes
- `frontend/src/api/resources/entity-resource-factory.ts` — cached factory for CRUD resources
- `frontend/src/api/mock-transport.ts` — mock transport that routes URLs to mockDb
- `frontend/src/hooks/useEntityList/index.ts` — TanStack Query hooks using the factory pattern
