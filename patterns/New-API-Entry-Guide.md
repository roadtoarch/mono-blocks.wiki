---
type: Pattern
title: New API Entry Guide
description: Step-by-step guide for wiring new backend entities into the frontend
last_updated: '2026-09-11'
---

# Pattern: New API Entry Guide

> **Type:** Pattern
> **Domain:** HTTP / API Connection Layer
> **Applies to:** TypeScript, React, `frontend/src/api/`
> **Enforced by:** Code review
> **Last updated:** 2026-09-11
> **Status:** Current

## Overview

A step-by-step procedure for wiring a new backend entity into the frontend, from type definitions through Resource class to TanStack Query hooks and React components.

## Purpose

Every new backend endpoint added to the frontend follows the same wiring path: define types, create a Resource class, create hooks, re-export types, consume in components. Without a standard sequence, developers forget steps (re-exports, cache invalidation, `enabled` guards) or skip the Resource layer entirely and call the pipeline raw, losing type safety and consistency.

This guide makes the wiring repeatable and verifiable. Follow the five steps, then run the checklist at the end.

## Structure

The wiring has five steps, each producing one file or one section of a file:

```
Step 1  ──→  Step 2  ──→  Step 3  ──→  Step 4  ──→  Step 5
Types         Resource       Hooks          Re-exports     Component
(resource)    (resource)     (api/)         (api/)         (features/)
```

| Step | Layer | File | What you do |
|------|-------|------|-------------|
| 1 | Types | `src/api/resources/<entity>-resource.ts` | Define response and request interfaces |
| 2 | Resource | `src/api/resources/<entity>-resource.ts` | Extend `Resource<T>`, set `basePath`, add typed methods |
| 3 | Hooks | `src/api/<entity>.ts` | Module singleton, `useQuery` with `enabled` guard, `useMutation` with cache invalidation |
| 4 | Re-exports | `src/api/<entity>.ts` | Re-export types from the resource file for backward compatibility |
| 5 | Component | `src/features/*/components/` | Import hooks, render data, handle loading/error states |

## Step-by-Step Procedure

### Step 1 — Define Types in the Resource File

Define the response and request interfaces that describe the backend contract. Place them in the resource file alongside the class — they are co-located because the resource methods are the only consumers that need the raw types.

```typescript
// frontend/src/api/resources/tenant-resource.ts

/**
 * Single tenant record returned by GET /api/tenants.
 */
export interface TenantSummary {
  readonly id: string;
  readonly name: string;
  readonly slug: string;
  readonly active: boolean;
}

/**
 * Spring PageImpl envelope wrapping a page of tenant records.
 */
export interface TenantsPageResponse {
  readonly content: readonly TenantSummary[];
  readonly totalElements: number;
  readonly totalPages: number;
  readonly number: number;
  readonly size: number;
}
```

**Rules:**

- Use `readonly` on all fields — response types represent server data that the frontend should not mutate
- Name list responses `<Entity>PageResponse` to match the Spring `PageImpl` envelope convention
- Name single records `<Entity>Summary` (matching the backend DTO name) or `<Entity>Response` for non-list endpoints
- Put request body types in the same file (e.g. `CreateTenantRequest`)

### Step 2 — Create the Resource Class

Extend `Resource<T>`, set `basePath`, and add typed methods that call the protected convenience methods (`get`, `post`, `patch`, `del`).

```typescript
// frontend/src/api/resources/tenant-resource.ts (continued)

import type { Transport } from '@/http/types';
import { Resource } from '@/http/resource';

export class TenantResource extends Resource<TenantSummary> {
  constructor(transport: Transport) {
    super('/api/tenants', transport);
  }

  /**
   * Fetches a page of tenants.
   */
  readonly list = (
    page: number,
    size: number,
    signal?: AbortSignal,
  ): Promise<TenantsPageResponse> => {
    return this.get<TenantsPageResponse>('', {
      params: { page, size },
      signal,
    });
  };

  /**
   * Fetches a single tenant by ID.
   */
  readonly getOne = (tenantId: string, signal?: AbortSignal): Promise<TenantSummary> => {
    return this.get<TenantSummary>(`/${encodeURIComponent(tenantId)}`, { signal });
  };
}
```

**Rules:**

- The generic parameter `T` on `Resource<T>` matches the single-entity type (`TenantSummary`)
- `basePath` matches the backend controller prefix (e.g. `/api/tenants`)
- Use `this.get<R>()` when the response type differs from `T`
- Use `encodeURIComponent()` on all dynamic URL segments
- Pass `signal` from the hook layer so TanStack Query can cancel requests
- Use `readonly` arrow-function properties for method declarations (matching the existing `UserResource` and `MeResource` patterns)
- For `PATCH`/`DELETE` that return 204, type the method as `Promise<void>` and `await` without returning

### Step 3 — Create the Hooks File

Create `src/api/<entity>.ts` with a module-level resource singleton, query hooks with `enabled` guards, and mutation hooks with cache invalidation.

```typescript
// frontend/src/api/tenants.ts

import { useQuery } from '@tanstack/react-query';
import { TenantResource } from './resources/tenant-resource';
import { request } from '@/http/api-client';

// Step 4 happens here too (see below).

const tenantResource = new TenantResource(request);

/**
 * React Query hook for fetching the tenant list.
 *
 * Stays disabled until an access token is available.
 */
export const useTenantsQuery = (accessToken: string | undefined, page: number, size: number) => {
  return useQuery({
    queryKey: ['tenants', accessToken, page, size],
    enabled: accessToken !== undefined,
    queryFn: ({ signal }) => tenantResource.list(page, size, signal),
  });
};
```

**Rules:**

- Instantiate the resource as a **module-level singleton**: `const tenantResource = new TenantResource(request)`
- Always use the `request` export from `@/http/api-client` — never create a second `createApiClient` instance
- Query keys follow the pattern `['<entity>', ...distinguishingValues]` — include `accessToken` so TanStack Query refetches on identity change
- Set `enabled: accessToken !== undefined` on every query hook — this prevents requests before the user is authenticated
- Pass `signal` from the query function context to the resource method so TanStack Query can abort stale requests
- For mutations, invalidate the entity's query cache on success:

```typescript
import { useMutation, useQueryClient } from '@tanstack/react-query';

export const useCreateTenantMutation = (_accessToken: string) => {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: (name: string) => tenantResource.create(name),
    onSuccess: () => {
      void queryClient.invalidateQueries({ queryKey: ['tenants'] });
    },
  });
};
```

- The `_accessToken` parameter follows the convention from `useInviteUserMutation` and `useUpdateUserStatusMutation` — it is not used inside the mutation but keeps the hook signature consistent with query hooks

### Step 4 — Re-export Types

Re-export the resource file's types from the hooks file. This preserves backward compatibility: components that imported types from `api/users` before the resource split continue to work.

```typescript
// frontend/src/api/tenants.ts (add alongside imports)

// Re-export types for backward compatibility.
export type { TenantSummary, TenantsPageResponse } from './resources/tenant-resource';
```

**Rules:**

- Use `export type` (type-only re-export) to avoid bundling the resource class into component bundles
- Re-export every public type defined in the resource file
- Place the re-export line near the top of the file, after the `import` statements

### Step 5 — Use the Hooks in React Components

Import hooks in the component and handle loading, error, and success states.

```tsx
// frontend/src/features/tenants/components/TenantsListPage.tsx

import { useTenantsQuery } from '@/api/tenants';
import { useAuth } from '@/auth';

export function TenantsListPage() {
  const { user } = useAuth();
  const { data, isLoading, error } = useTenantsQuery(
    user?.access_token,
    0,
    20,
  );

  if (isLoading) return <div>Loading tenants...</div>;
  if (error) return <div>Failed to load tenants</div>;

  return (
    <ul>
      {data?.content.map((tenant) => (
        <li key={tenant.id}>{tenant.name}</li>
      ))}
    </ul>
  );
}
```

**Rules:**

- Never call resource methods directly in components — always go through hooks
- Handle all three states: `isLoading`, `error`, and the data-present case
- Pass `user?.access_token` from the auth context to the hook (it handles the `undefined` case via `enabled`)

## Worked Example: Complete Files

This example adds a `TenantsResource` for a hypothetical `GET /api/tenants` endpoint.

### File: `frontend/src/api/resources/tenant-resource.ts`

```typescript
/**
 * TenantResource — typed API resource for /api/tenants endpoints.
 *
 * @module api/resources/tenant-resource
 */

import type { Transport } from '@/http/types';
import { Resource } from '@/http/resource';

// ── Response types ────────────────────────────────────────────────

/** Single tenant record returned by GET /api/tenants. */
export interface TenantSummary {
  readonly id: string;
  readonly name: string;
  readonly slug: string;
  readonly active: boolean;
}

/** Spring PageImpl envelope for paginated tenant results. */
export interface TenantsPageResponse {
  readonly content: readonly TenantSummary[];
  readonly totalElements: number;
  readonly totalPages: number;
  readonly number: number;
  readonly size: number;
}

// ── Resource class ────────────────────────────────────────────────

/**
 * API resource for the /api/tenants endpoint family.
 */
export class TenantResource extends Resource<TenantSummary> {
  constructor(transport: Transport) {
    super('/api/tenants', transport);
  }

  readonly list = (
    page: number,
    size: number,
    signal?: AbortSignal,
  ): Promise<TenantsPageResponse> => {
    return this.get<TenantsPageResponse>('', {
      params: { page, size },
      signal,
    });
  };

  readonly getOne = (tenantId: string, signal?: AbortSignal): Promise<TenantSummary> => {
    return this.get<TenantSummary>(`/${encodeURIComponent(tenantId)}`, { signal });
  };
}
```

### File: `frontend/src/api/tenants.ts`

```typescript
import { useQuery } from '@tanstack/react-query';

import { TenantResource } from './resources/tenant-resource';

import { request } from '@/http/api-client';

// Re-export types for backward compatibility.
export type { TenantSummary, TenantsPageResponse } from './resources/tenant-resource';

const tenantResource = new TenantResource(request);

/**
 * React Query hook for fetching the tenant list.
 * Stays disabled until an access token is available.
 */
export const useTenantsQuery = (accessToken: string | undefined, page: number, size: number) => {
  return useQuery({
    queryKey: ['tenants', accessToken, page, size],
    enabled: accessToken !== undefined,
    queryFn: ({ signal }) => tenantResource.list(page, size, signal),
  });
};
```

## Checklist

After adding a new API entry, verify each item:

- [ ] Types defined in the resource file with `readonly` fields
- [ ] Resource class extends `Resource<T>` and sets correct `basePath`
- [ ] Resource methods use `encodeURIComponent()` on dynamic URL segments
- [ ] Resource methods pass `signal` through to support request cancellation
- [ ] Resource instantiated as module singleton (`const xResource = new XResource(request)`)
- [ ] Query hook uses `enabled: accessToken !== undefined` guard
- [ ] Query key follows `['<entity>', ...]` convention and includes `accessToken`
- [ ] Mutation hooks invalidate the entity's query cache on `onSuccess`
- [ ] Types re-exported with `export type` from the hooks file
- [ ] Components import hooks, not resource methods directly
- [ ] `yarn lint` passes
- [ ] `yarn build` passes (typecheck + build)
- [ ] No direct `axios` imports added outside `http/transport.ts`

## Anti-Pattern (What to Avoid)

### Skipping the Resource layer

```typescript
// ❌ Calls the pipeline raw, losing type safety and basePath convention
import { request } from '@/http/api-client';

const fetchTenants = async (page: number) => {
  const res = await request({
    config: { url: '/api/tenants', method: 'GET', headers: {} },
    meta: {},
  });
  return res.data;
};
```

**Why this is wrong:** This bypasses the `Resource` base class, losing automatic `Content-Type` header injection, `basePath` convention, 204 handling, and the typed method pattern that makes resources discoverable and consistent.

### Forgetting the `enabled` guard

```typescript
// ❌ Fires before authentication, causing 401 errors
export const useTenantsQuery = (accessToken: string | undefined, page: number, size: number) => {
  return useQuery({
    queryKey: ['tenants', page, size],
    queryFn: ({ signal }) => tenantResource.list(page, size, signal),
  });
};
```

**Why this is wrong:** Without `enabled: accessToken !== undefined`, TanStack Query fires the request immediately. The auth middleware has no token and the request hits the backend unauthenticated, producing 401 errors and triggering the `auth:unauthorized` event.

### Missing cache invalidation in mutations

```typescript
// ❌ After creating a tenant, the list still shows stale data
export const useCreateTenantMutation = () => {
  return useMutation({
    mutationFn: (name: string) => tenantResource.create(name),
    // no onSuccess → stale query cache
  });
};
```

**Why this is wrong:** Without `queryClient.invalidateQueries({ queryKey: ['tenants'] })`, the list query keeps serving the cached response. The new tenant does not appear until the cache expires or a manual refetch.

## When to Apply

- A new backend entity (users, tenants, invites, etc.) needs frontend API access
- An existing entity gains new endpoints that need new resource methods or hooks
- A one-off endpoint that will have multiple operations sharing a base path

## When NOT to Apply

- A single one-off request with no shared base path — call `request()` directly
- An endpoint that returns a non-JSON response (e.g. file download) — call `request()` and handle the `ResponseContext` directly
- An endpoint requiring a different `Content-Type` — override the header in the resource method's `config` argument rather than abandoning the Resource class

## Escape Hatch

If a resource method needs to bypass `Content-Type: application/json`, pass the override in the `config` argument:

```typescript
readonly uploadLogo = (tenantId: string, file: File): Promise<void> => {
  return this.post<void>(`/${encodeURIComponent(tenantId)}/logo`, file, {
    headers: { 'Content-Type': 'multipart/form-data' },
  });
};
```

For methods that need access to the full `ResponseContext` (e.g. to read a `Location` header), call `request()` directly instead of a convenience method.

## Detection

In code review, look for:

- Direct `request()` or `axios` calls in hook files or components — these should go through a Resource
- Resources that import React or TanStack Query — resources are framework-agnostic
- Query hooks missing the `enabled: accessToken !== undefined` guard
- Mutation hooks missing `onSuccess` cache invalidation
- Missing `encodeURIComponent()` on dynamic URL segments
- Missing `signal` passthrough on resource methods used by query hooks

## Related Patterns

- [Resource-Pattern-Guide](Resource-Pattern-Guide) — how to create and wire typed Resource classes
- [Middleware-Authoring-Guide](Middleware-Authoring-Guide) — how middlewares intercept requests before they reach the transport

## See Also

- [API-Connection-Layer](API-Connection-Layer) — full architecture overview of the middleware pipeline
- `frontend/src/api/resources/user-resource.ts` — full-featured resource with GET, POST, PATCH
- `frontend/src/api/resources/me-resource.ts` — simplest concrete resource example
- `frontend/src/api/users.ts` — hook wiring for a resource with queries and mutations
- `frontend/src/api/me.ts` — hook wiring for a read-only resource
