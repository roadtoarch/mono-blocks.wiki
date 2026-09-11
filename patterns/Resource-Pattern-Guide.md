---
type: Pattern
title: Resource Pattern Guide
description: How to create typed Resource classes, wire them into TanStack Query hooks, and handle 204 responses
last_updated: '2026-09-11'
---

# Pattern: Resource Pattern Guide

> **Type:** Pattern
> **Domain:** HTTP / API Connection Layer
> **Applies to:** TypeScript, `frontend/src/api/`
> **Enforced by:** Code review
> **Last updated:** 2026-09-11
> **Status:** Current

## Overview

`Resource<T>` is a base class that wraps a `Transport` function with typed convenience methods for common HTTP patterns (GET, POST, PATCH, DELETE). Concrete resources extend it, set a `basePath`, and add entity-specific methods with accurate type signatures.

## Purpose

Each backend entity (users, tenants, invites) needs a consistent way to call the API pipeline without repeating URL construction, header setup, and 204 handling. The Resource base class provides that consistency, ensuring every request flows through the middleware pipeline while keeping resource methods type-safe and framework-agnostic.

Without this pattern, every hook or service would construct URLs by hand, set `Content-Type` inline, and handle 204 responses ad hoc — leading to divergent patterns and missed edge cases.

## Structure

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

## Canonical Example

Source: `frontend/src/api/resources/user-resource.ts`

```typescript
import type { Transport } from '@/http/types';
import { Resource } from '@/http/resource';

export interface UserSummary {
  readonly id: string;
  readonly username: string;
  readonly firstName: string | null;
  readonly lastName: string | null;
  readonly email: string | null;
  readonly enabled: boolean;
  readonly roles: readonly string[];
}

export interface UsersPageResponse {
  readonly content: readonly UserSummary[];
  readonly totalElements: number;
  readonly totalPages: number;
  readonly number: number;
  readonly size: number;
}

export interface InviteUserRequest {
  readonly email: string;
  readonly firstName: string;
  readonly lastName: string;
  readonly role: string;
}

export class UserResource extends Resource<UserSummary> {
  constructor(transport: Transport) {
    super('/api/users', transport);
  }

  readonly list = (page: number, size: number, signal?: AbortSignal): Promise<UsersPageResponse> => {
    return this.get<UsersPageResponse>('', {
      params: { page, size },
      signal,
    });
  };

  readonly invite = (request: InviteUserRequest): Promise<string> => {
    return this.post<string>('/invite', request);
  };

  readonly updateStatus = async (userId: string, enabled: boolean): Promise<void> => {
    await this.patch(`/${encodeURIComponent(userId)}/status`, { enabled });
  };

  readonly updateRoles = async (userId: string, roles: string[]): Promise<void> => {
    await this.patch(`/${encodeURIComponent(userId)}/roles`, { roles });
  };
}
```

This resource:

1. Extends `Resource<UserSummary>`, setting `basePath` to `/api/users`
2. Uses `get<UsersPageResponse>` with query params for the paginated list
3. Uses `post<string>` for the invite endpoint, which returns a user ID
4. Uses `patch` for status and role updates, which return 204 (so the methods return `void`)

### Simpler Example: MeResource

Source: `frontend/src/api/resources/me-resource.ts`

```typescript
import type { Transport } from '@/http/types';
import { Resource } from '@/http/resource';

export interface MeResponse {
  readonly tenant_id: string;
}

export class MeResource extends Resource<MeResponse> {
  constructor(transport: Transport) {
    super('/api/me', transport);
  }

  readonly me = (signal?: AbortSignal): Promise<MeResponse> => {
    return this.get<MeResponse>('', { signal });
  };
}
```

## Anti-Pattern (What to Avoid)

### Constructing URLs outside the Resource

```typescript
// ❌ Bypasses basePath convention and Content-Type header
const fetchUsers = async (page: number) => {
  const res = await request({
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
  const result = await this.patch(`/users/${userId}/status`, { enabled });
  return result; // result is undefined when server returns 204
};
```

**Why this is wrong:** The `patch` and `del` methods return `R | undefined` because 204 No Content has no body. Accessing properties on `undefined` causes runtime errors. The correct pattern is to return `void` when the endpoint is known to return 204.

## How to Create a New Resource

1. **Create the resource file** in `frontend/src/api/resources/`:

   ```typescript
   import type { Transport } from '@/http/types';
   import { Resource } from '@/http/resource';

   // Define response types
   export interface ThingResponse {
     readonly id: string;
     readonly name: string;
   }

   export class ThingResource extends Resource<ThingResponse> {
     constructor(transport: Transport) {
       super('/api/things', transport);
     }

     readonly list = (signal?: AbortSignal): Promise<ThingResponse[]> => {
       return this.get<ThingResponse[]>('', { signal });
     };

     readonly create = (data: Omit<ThingResponse, 'id'>): Promise<ThingResponse> => {
       return this.post<ThingResponse>('', data);
     };
   }
   ```

2. **Instantiate as a module singleton** and wire into hooks in `frontend/src/api/`:

   ```typescript
   import { useQuery, useMutation, useQueryClient } from '@tanstack/react-query';
   import { ThingResource } from './resources/thing-resource';
   import { request } from '@/http/api-client';

   export type { ThingResponse } from './resources/thing-resource';

   const thingResource = new ThingResource(request);

   export const useThingsQuery = (accessToken: string | undefined) => {
     return useQuery({
       queryKey: ['things', accessToken],
       enabled: accessToken !== undefined,
       queryFn: ({ signal }) => thingResource.list(signal),
     });
   };

   export const useCreateThingMutation = () => {
     const queryClient = useQueryClient();
     return useMutation({
       mutationFn: (data: Omit<import('./resources/thing-resource').ThingResponse, 'id'>) =>
         thingResource.create(data),
       onSuccess: () => {
         void queryClient.invalidateQueries({ queryKey: ['things'] });
       },
     });
   };
   ```

3. **Re-export types** from the hook file for backward compatibility.

## Path Appending Rules

The `request` method builds the full URL as `basePath + path`:

```typescript
// basePath = '/api/users'

this.get('')              // → /api/users
this.get('/invite')       // → /api/users/invite
this.get(`/${userId}`)    // → /api/users/{userId}
this.patch(`/${userId}/status`, { enabled })  // → /api/users/{userId}/status
```

Always start `path` with `/` (or pass `''` for the base). The `basePath` does not include a trailing slash, and the `path` should not include a leading slash duplication.

Use `encodeURIComponent()` for dynamic segments to handle special characters in IDs:

```typescript
this.get(`/${encodeURIComponent(userId)}`)
```

## 204 No Content Handling

`patch` and `del` check for HTTP 204 and return `undefined`:

```typescript
protected async patch<R = T>(path = '', data?: unknown, config?: Partial<RequestConfig>): Promise<R | undefined> {
  const res = await this.request<R>('PATCH', path, { ...config, data });
  if (res.status === 204) return undefined;
  return res.data;
}
```

When an endpoint is known to return 204, type the method as returning `Promise<void>`:

```typescript
readonly updateStatus = async (userId: string, enabled: boolean): Promise<void> => {
  await this.patch(`/${encodeURIComponent(userId)}/status`, { enabled });
};
```

`get` and `post` do not handle 204 — they always return `res.data`. If an endpoint might return 204 on GET or POST, call `request()` directly and check `res.status`.

## Wiring into TanStack Query

Resources are **framework-agnostic** — they have no React imports. The wiring happens in the hooks layer:

| Layer | File | Owns |
| ------- | ------ | ------ |
| Resource | `api/resources/*-resource.ts` | API methods, request/response types |
| Hooks | `api/*.ts` | TanStack Query `queryFn`/`mutationFn`, cache invalidation, `enabled` gates |
| Component | `features/*/components/` | `useQuery`/`useMutation` calls, UI rendering |

The hook file creates the resource as a **module-level singleton**:

```typescript
const meResource = new MeResource(request);
```

This ensures one instance per backend per module, avoiding redundant construction while keeping the resource itself stateless.

The `enabled` gate prevents queries from firing before the user is authenticated:

```typescript
export const useMeQuery = (accessToken: string | undefined) => {
  return useQuery({
    queryKey: ['me', accessToken],
    enabled: accessToken !== undefined,
    queryFn: ({ signal }) => meResource.me(signal),
  });
};
```

Mutations invalidate the relevant query cache on success:

```typescript
export const useInviteUserMutation = (_accessToken: string) => {
  const queryClient = useQueryClient();
  return useMutation({
    mutationFn: (request: InviteUserRequest) => userResource.invite(request),
    onSuccess: () => {
      void queryClient.invalidateQueries({ queryKey: ['users'] });
    },
  });
};
```

## When to Apply

- An API endpoint family shares a common base path (e.g. `/api/users`, `/api/tenants`)
- Multiple methods operate on the same entity type
- The endpoint needs typed request/response contracts
- The hook layer should be separated from the HTTP details

## When NOT to Apply

- A single one-off request — use the `request` function directly instead of creating a resource class
- The endpoint does not follow REST conventions — call `request()` or `transport()` with a custom config
- The endpoint requires a different `Content-Type` (e.g. multipart form) — override the header in the method's `config` argument

## Escape Hatch

If a resource method needs to bypass the default `Content-Type: application/json`, pass the override in the `config` argument:

```typescript
readonly uploadAvatar = (file: File): Promise<AvatarResponse> => {
  return this.post<AvatarResponse>('/avatar', file, {
    headers: { 'Content-Type': 'multipart/form-data' },
  });
};
```

For methods that need access to the full `ResponseContext` (e.g. to read a `Location` header), call `request()` directly instead of a convenience method.

## Detection

In code review, look for:

- Direct `axios` imports or `request()` calls in hook files — these should go through a Resource
- Resources that import React or TanStack Query — resources are framework-agnostic
- Missing `encodeURIComponent()` on dynamic URL segments — unescaped IDs cause routing errors
- `patch`/`del` return types that ignore the `undefined` case for 204 endpoints

## Related Patterns

- [Middleware-Authoring-Guide](Middleware-Authoring-Guide) — how middlewares intercept requests before they reach the transport
- [API-Connection-Layer](API-Connection-Layer) — full architecture overview of the pipeline

## See Also

- `frontend/src/http/resource.ts` — `Resource<T>` base class source
- `frontend/src/api/resources/me-resource.ts` — simplest concrete resource example
- `frontend/src/api/resources/user-resource.ts` — full-featured resource with GET, POST, PATCH
- `frontend/src/api/me.ts` — hook wiring for a read-only resource
- `frontend/src/api/users.ts` — hook wiring for a resource with queries and mutations
