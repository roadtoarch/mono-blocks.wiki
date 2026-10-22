---
type: Pattern
title: API Connection Layer Pattern
description: Full architecture of the Koa-style middleware pipeline, Resource pattern, mock transport, and transport resolver
last_updated: '2026-10-21'
---

# API Connection Layer Pattern

The MonoBlocks frontend uses a Koa-style middleware pipeline to handle all HTTP communication. Every request flows through a composable stack of middlewares (auth, tracing, retry, headers) before reaching a transport function that executes the actual network call. The same `Resource<T>` pattern works against both the mock database and a real backend -- swapping transports requires one function call.

This document covers the full stack from React hooks down to the wire.

> **Porting this layer elsewhere?** The [Porting the HTTP Layer to Another Project](Porting-HTTP-Layer-to-Another-Project) guide carries the canonical contract and the complete file contents for a project that authenticates with AWS Amplify v6 + Cognito. Where this page and that guide disagree, the guide wins: it states the status to error model and the `compose()` guard semantics that the tracked `frontend/` still has to catch up with. See also [ADR-004: HTTP Layer Contract for Ports](ADR-004-HTTP-Layer-Contract-for-Ports).

---

## 1. Overview

```mermaid
flowchart TD
    subgraph UI["React Layer"]
        H["Hooks<br/>useEntityList / useEntityDetail / useDashboard"]
    end

    subgraph API["API Layer"]
        F["getEntityResource(type)"]
        CR["CrudResource&lt;T&gt;<br/>list / get / create / update / remove"]
    end

    subgraph HTTP["HTTP Pipeline"]
        R["Resource&lt;T&gt;.request()"]
        MW["Middleware Stack"]
        MW1["custom middlewares"]
        MW2["auth (Bearer token)"]
        MW3["trace (B3 headers)"]
        MW4["retry (5xx / NetworkError)"]
        MW5["headers (extract response headers)"]
    end

    subgraph Transport["Transport Layer"]
        T1["Axios Transport<br/>(src/http/transport.ts)"]
        T2["Mock Transport<br/>(src/api/mock-transport.ts)"]
    end

    subgraph Backend["Backend"]
        B1["Real API Server"]
        B2["mockDb<br/>(localStorage + simulated latency)"]
    end

    H --> F --> CR
    CR --> R --> MW
    MW --> MW1 --> MW2 --> MW3 --> MW4 --> MW5

    MW5 -- "production" --> T1 --> B1
    MW5 -- "development (default)" --> T2 --> B2
```

**Layer responsibilities:**

| Layer | Directory | Knows about |
|-------|-----------|-------------|
| HTTP transport library | `src/http/` | Pipeline, middlewares, axios, `Resource<T>` base. No business knowledge. |
| Business API | `src/api/` | `CrudResource`, entity resources, mock transport, transport resolver. Uses `http/`. |
| Domain schema | `src/schema/` | Field definitions, entity types, display rules, nav paths. No HTTP. |

---

## 2. HTTP Middleware Pipeline

### Core Types

All types live in `src/http/types.ts`.

**`RequestConfig`** -- the HTTP request specification:

```ts
interface RequestConfig {
  url: string;
  method: HttpMethod;            // 'GET' | 'POST' | 'PUT' | 'PATCH' | 'DELETE' | 'HEAD' | 'OPTIONS'
  baseURL?: string;
  headers?: Record<string, string>;
  params?: Record<string, unknown>;
  data?: unknown;
  signal?: AbortSignal;
  timeout?: number;
  responseType?: 'arraybuffer' | 'blob' | 'document' | 'json' | 'text' | 'stream';
}
```

**`RequestContext`** -- wraps the config with a metadata bag for middleware-to-middleware communication:

```ts
interface RequestContext {
  config: RequestConfig;
  meta: Record<string, unknown>;   // retry count, trace IDs, etc.
}
```

**`ResponseContext<T>`** -- normalised response:

```ts
interface ResponseContext<T = unknown> {
  data: T;
  status: number;
  statusText: string;
  headers: Record<string, string>;
  meta: Record<string, unknown>;
  config: RequestConfig;
}
```

**`Middleware`** -- a function that receives the context and a `next` callback:

```ts
type Middleware = (
  ctx: RequestContext,
  next: () => Promise<ResponseContext>,
) => Promise<ResponseContext>;
```

**`Transport`** -- the terminal handler (no `next`):

```ts
type Transport = (ctx: RequestContext) => Promise<ResponseContext>;
```

### `compose()` -- Koa-style Middleware Composition

`src/http/compose.ts` exports a single function:

```ts
function compose(middlewares: Middleware[], transport: Transport): Transport
```

It returns a single `Transport` that executes middlewares left-to-right, with the transport as the terminal handler. Each middleware receives `(ctx, next)` where `next()` invokes the next middleware in the chain (or the transport at the end).

**What a middleware can do:**

- Inspect or modify `ctx` before calling `next()` (request transformation)
- Inspect or modify the `ResponseContext` returned by `next()` (response transformation)
- Short-circuit by returning a `ResponseContext` without calling `next()`

**Guard:** calling `next()` again while a previous call is still in flight throws (`next() called multiple times`) — two responses must never race through one chain. A *settled* call may be re-invoked: sequential re-entry re-runs the downstream chain, which is the retry middleware's contract.

### Pipeline Order

The default pipeline assembled by `createApiClient()` (in `src/http/api-client.ts`) is:

```
custom middlewares  -->  auth  -->  trace  -->  retry  -->  headers  -->  transport
```

Custom middlewares (if any) run first, giving them the widest scope to inspect or modify both the outgoing request and the incoming response.

### Writing a Custom Middleware

A custom middleware is just a function matching the `Middleware` signature. Here is a working example that logs request duration:

```ts
import type { Middleware } from '@/http/types';

const timingMiddleware: Middleware = async (ctx, next) => {
  const start = performance.now();

  const res = await next();

  const elapsed = performance.now() - start;
  res.meta.durationMs = elapsed;

  console.log(`${ctx.config.method} ${ctx.config.url} -- ${res.status} in ${elapsed.toFixed(1)}ms`);

  return res;
};
```

To include it in the pipeline:

```ts
import { createApiClient } from '@/http/api-client';
import { setTransport } from '@/api/transport-resolver';

const apiClient = createApiClient({
  baseURL: 'http://localhost:8080',
  tokenProvider: myTokenProvider,
  middlewares: [timingMiddleware],
});

setTransport(apiClient);
```

---

## 3. Middleware Catalog

### Auth Middleware

| | |
|---|---|
| **File** | `src/http/middlewares/auth.ts` |
| **Purpose** | Inject `Authorization: Bearer <token>` into every request |
| **Factory** | `createAuthMiddleware(tokenProvider: TokenProvider): Middleware` |
| **Provider type** | `TokenProvider = () => Promise<string \| null>` |

The provider is called on every request so that expiring tokens (e.g. OIDC access tokens) are always fresh. When the provider returns `null`, the `Authorization` header is omitted entirely, allowing public endpoints to work without a token.

### Trace Middleware

| | |
|---|---|
| **File** | `src/http/middlewares/trace.ts` |
| **Purpose** | Generate Zipkin B3 propagation headers per request |
| **Factory** | `createTraceMiddleware(traceProvider?: TraceProvider): Middleware` |
| **Provider type** | `TraceProvider = () => Promise<string \| null>` |
| **Headers injected** | `X-B3-TraceId` (32 hex chars), `X-B3-SpanId` (16 hex chars) |

If a `TraceProvider` is supplied and returns a non-null string, that value is used as the trace ID; otherwise a fresh ID is generated via `randomHex()`. The `randomHex()` function uses `crypto.getRandomValues` with a `Math.random` fallback for older test environments.

Trace and span IDs are written to `res.meta.traceId` and `res.meta.spanId` so downstream code can correlate logs with the request.

### Retry Middleware

| | |
|---|---|
| **File** | `src/http/middlewares/retry.ts` |
| **Purpose** | Retry requests on server errors (5xx) and `NetworkError` |
| **Factory** | `createRetryMiddleware(): Middleware` |
| **Does not retry** | 4xx client errors, `AbortError` |
| **Default config** | `maxRetries: 3`, `retryDelayMs: 1000` |

> **Known defect in the tracked `frontend/`.** The retry policy above never fires for an HTTP error, because the tracked transport resolves every status (`validateStatus: () => true`) and the non-2xx `HttpError` is thrown *outside* the pipeline, in `src/http/resource.ts`. Only `NetworkError` reaches the retry middleware. The canonical model in [Canonical Status to Error Model](#canonical-status-to-error-model) fixes this.

Configuration is read from `ctx.meta` (set before calling the transport or via upstream middleware):

```ts
ctx.meta.maxRetries = 5;       // override max retries
ctx.meta.retryDelayMs = 2000;  // override base delay
```

Backoff uses exponential delay with full jitter:

```
sleep = random(0, baseDelay * 2^attempt)
```

The final `res.meta.retryCount` reflects how many retries occurred (0 = success on first attempt).

### Headers Middleware

| | |
|---|---|
| **File** | `src/http/middlewares/headers.ts` |
| **Purpose** | Extract named response headers into `res.meta.headers` |
| **Factory** | `createHeadersMiddleware(headerNames: readonly string[]): Middleware` |

Header names are matched case-insensitively and stored lowercased. Downstream code reads `res.meta.headers['x-request-id']` without depending on the transport layer.

### Offline Middleware

| | |
|---|---|
| **File** | `src/http/middlewares/offline.ts` |
| **Purpose** | Typed placeholder for future offline detection and request queuing |
| **Factory** | `createOfflineMiddleware(): Middleware` |
| **Status** | **Typed placeholder -- not yet implemented.** Passes through to `next()` without modification. |

Planned behaviour: detect `navigator.onLine === false`, queue mutating requests to IndexedDB, and replay them when connectivity is restored.

### Cache Middleware

| | |
|---|---|
| **File** | `src/http/middlewares/cache.ts` |
| **Purpose** | Typed placeholder for future response caching |
| **Factory** | `createCacheMiddleware(): Middleware` |
| **Status** | **Typed placeholder -- not yet implemented.** Passes through to `next()` without modification. |

Planned behaviour: cache GET responses with configurable TTL, serve stale-while-revalidate, and invalidate by cache key or tag.

---

## 4. Transport Layer

### Axios Transport

`src/http/transport.ts` is the **only file that imports axios**. It exports two things:

- `normalizeHeaders(headers)` -- converts `Headers` objects, plain records, or `undefined` into a flat `Record<string, string>`.
- `transport(ctx: RequestContext): Promise<ResponseContext>` -- the terminal handler in the middleware pipeline.

The transport does **not** set `validateStatus: () => true`. Axios therefore rejects every non-2xx response, and `mapAxiosError()` maps the rejection onto the MonoBlocks error hierarchy. That is what lets the retry middleware see a 5xx at all: a status that resolves never reaches the retry policy.

> **Known defect in the tracked `frontend/`.** `src/http/transport.ts` line 114 *does* set `validateStatus: () => true`, so a 500 resolves instead of throwing, and the non-2xx `HttpError` is thrown later at `src/http/resource.ts` lines 83-85 — outside the pipeline. The retry middleware therefore never fires for an HTTP error in the tracked app. The canonical model below is the contract to implement. See [ADR-004: HTTP Layer Contract for Ports](ADR-004-HTTP-Layer-Contract-for-Ports) and the [porting guide](Porting-HTTP-Layer-to-Another-Project).

### Error Mapping

When axios throws (network failure, abort, or unexpected error), `mapAxiosError()` maps it to the MonoBlocks error hierarchy:

| Axios condition | MonoBlocks error | Description |
|---|---|---|
| `err.code === 'ERR_CANCELED'` or abort signal | `AbortError` | Request was cancelled via `AbortSignal` or timeout |
| `err.response` exists (non-2xx response) | `HttpError` | Server responded with a status code. Carries `status`, `statusText`, `path`, `body`. |
| No response at all | `NetworkError` | Network-level failure (DNS, refused connection, timeout) |

Error hierarchy:

```
ApiError
  +-- HttpError      (status, statusText, path, body)
  +-- NetworkError
  +-- AbortError
```

### Canonical Status to Error Model

The contract every implementation of this layer must satisfy. It is recorded in [ADR-004: HTTP Layer Contract for Ports](ADR-004-HTTP-Layer-Contract-for-Ports) and implemented in full by the [porting guide](Porting-HTTP-Layer-to-Another-Project).

| Status | Outcome | Error thrown | Retryable |
|--------|---------|--------------|-----------|
| 2xx | Success | none — the response resolves | n/a |
| 3xx | Redirect, or 304 Not Modified | `RedirectError` (extends `HttpError`) | no |
| 4xx | Client error | `HttpError` | 408 and 429 only |
| 5xx | Server error | `HttpError` | yes |

The edges:

- **3xx is not a success.** The browser's XHR layer normally follows redirects transparently, so a 3xx that reaches the client means an unfollowable redirect (missing or cross-origin `Location`) or a 304 Not Modified. It surfaces distinctly so a caller never mistakes it for a 2xx, and it is never retried.
- **408 and 429 are the retryable 4xx codes.** A request timeout and a rate limit describe a transient server-side condition. Every other 4xx describes a request the server will reject again the same way.
- **5xx is retried** with exponential back-off and full jitter.
- **No response at all** is a `NetworkError` and is retryable; a cancelled request is an `AbortError` and is not.

`RedirectError` is an addition to the hierarchy in the canonical model; the tracked `frontend/` does not yet have it.

### 401 Unauthorized Event

When the transport receives a 401 response, it dispatches a DOM `CustomEvent`:

```ts
globalThis.dispatchEvent(new CustomEvent('auth:unauthorized'));
```

This decouples the transport from the auth layer. Any part of the app can listen:

```ts
window.addEventListener('auth:unauthorized', () => {
  // redirect to login, refresh token, show session-expired modal, etc.
});
```

---

## 5. API Client

### `createApiClient()` Factory

`src/http/api-client.ts` provides the primary way to assemble a production transport:

```ts
interface ApiClientConfig {
  baseURL: string;                              // e.g. 'http://localhost:8080'
  tokenProvider: TokenProvider;                 // async () => string | null
  traceProvider?: TraceProvider;                // optional
  extractHeaders?: readonly string[];           // optional response header names
  middlewares?: Middleware[];                   // custom middlewares before auth
}

function createApiClient(config: ApiClientConfig): Transport
```

The returned transport injects `baseURL` into every request's `config.baseURL` before passing it through the pipeline.

### Default Client and `setDefaultTokenProvider()`

A lazily-created default API client is available for convenience:

```ts
import { request, setDefaultTokenProvider } from '@/http/api-client';
```

- `request: Transport` -- calls `createApiClient()` on each invocation using `env.VITE_API_URL` as the base URL and the currently registered token provider.
- `setDefaultTokenProvider(provider: TokenProvider)` -- sets the token provider used by the default client. Call this once after auth is initialised (e.g. from OIDC).

The default token provider returns `null` (no authentication) until `setDefaultTokenProvider()` is called.

### How `baseURL` Is Injected

The `createApiClient()` function wraps the composed pipeline in a closure that sets `ctx.config.baseURL = config.baseURL` before invoking the pipeline. This means every request through that transport automatically gets the configured base URL, and the `RequestConfig.baseURL` field set by calling code is overwritten.

---

## 6. Resource Pattern

### `Resource<T>` Base Class

`src/http/resource.ts` defines the base class that all API resources extend:

```ts
class Resource<T = unknown> {
  readonly basePath: string;
  readonly transport: Transport;

  constructor(basePath: string, transport: Transport);

  protected get<R = T>(path?, config?): Promise<R>;
  protected post<R = T>(path?, data?, config?): Promise<R>;
  protected patch<R = T>(path?, data?, config?): Promise<R | undefined>;
  protected del<R = T>(path?, config?): Promise<R | undefined>;
  protected request<R = T>(method, path, config?): Promise<R>;
}
```

Key behaviours:

- `basePath` is prepended to the path argument to form the full URL: `${basePath}/${path}` (or just `basePath` if path is empty).
- `Content-Type: application/json` is set as a default header on every request, overridable via `config.headers`.
- `patch()` and `del()` return `undefined` when the response body is `undefined` or `null` (204 No Content handling).
- The `request()` method constructs a `RequestContext` with `meta: {}` and sends it through `this.transport`.

### `CrudResource<T>` -- REST Mapping

`src/api/resources/crud-resource.ts` extends `Resource<T>` with standard CRUD operations. Since commit `798958f` every entity type shares the single `/api/entities` collection and is discriminated by its `entityType`, which the resource sends as the `entity_type` query parameter or request-body field. There is no per-type collection path.

```ts
class CrudResource<T extends EntityRecord = EntityRecord> extends Resource<T> {
  /** Discriminator sent as `entity_type` on every request. */
  readonly entityType: EntityType;

  constructor(entityType: EntityType, transport: Transport) {
    super('/api/entities', transport);
    this.entityType = entityType;
  }
}
```

| Method | HTTP Verb | URL Pattern | Notes |
|--------|-----------|-------------|-------|
| `list(query?)` | `GET` | `/api/entities` | Query params: `entity_type` (always), `page`, `size`, `search`, `status`, `tag`, `geo.*`, `bbox.*`, `sort` |
| `create(values)` | `POST` | `/api/entities` | Body is `Record<string, unknown>` with `entity_type` injected |
| `update(id, values)` | `PATCH` | `/api/entities/{id}` | Body is `Record<string, unknown>` |
| `remove(id)` | `DELETE` | `/api/entities/{id}` | 204 No Content, no body |
| `listTypes()` | `GET` | `/api/entities/types` | Distinct entity types present |
| `related(id)` | `GET` | `/api/entities/{id}` + `/relationships` + `/events` | Composes entity, relationship edges, and event history. Returns `RelatedResult` |
| `checkUnique(key, value, excludeId?)` | `GET` | `/api/entities/check-unique` | Query params: `entity_type`, `key`, `value`, `excludeId`. Returns `boolean` |

### Entity Resource Classes

Five entity-specific resource classes extend `CrudResource`. Each one passes its entity type to `super(...)`; the base path is the same for all of them.

| Class | Entity type | Collection path |
|-------|-------------|-----------------|
| `CustomerResource` | `customer` | `/api/entities` |
| `SiteResource` | `site` | `/api/entities` |
| `EquipmentResource` | `equipment` | `/api/entities` |
| `TechnicianResource` | `technician` | `/api/entities` |
| `WorkOrderResource` | `work_order` | `/api/entities` |

All are defined in `src/api/resources/entity-resources.ts`.

### Entity Resource Factory

`src/api/resources/entity-resource-factory.ts` provides a cached factory:

```ts
function getEntityResource(type: EntityType, transport?: Transport): CrudResource;
function clearResourceCache(): void;
```

- `getEntityResource(type)` creates a `CrudResource` for that entity type against the current transport from `getTransport()`. There is no base-path map to register: the entity type travels with the request, not in the URL.
- Resources are cached by `EntityType`. If a cached resource exists and no explicit transport is passed, the cached instance is returned.
- Call `clearResourceCache()` when the transport changes (e.g. switching from mock to real API) to flush cached resources that still hold a reference to the old transport.

---

## 7. Mock Backend

### mockDb API Surface

`src/api/mockDb.ts` simulates a backend with artificial 300--700ms latency and localStorage persistence. All functions are async.

| Function | Signature | Returns | Description |
|----------|-----------|---------|-------------|
| `list` | `(type: EntityType, opts?: ListOptions) => Promise<EntityRecord[]>` | Filtered, sorted records | Supports `q` (search), `filters`, `sort` |
| `getRecord` | `(type: EntityType, id: string) => Promise<EntityRecord>` | Single record | Throws `NotFoundError` if missing |
| `create` | `(type: EntityType, values: Record<string, unknown>) => Promise<EntityRecord>` | Created record with generated ID | ID format: `{prefix}-{NNN}` |
| `update` | `(type: EntityType, id: string, values: Record<string, unknown>) => Promise<EntityRecord>` | Updated record | Logs events for work_order status/technician/notes changes |
| `remove` | `(type: EntityType, id: string) => Promise<{ deleted: true; id: string }>` | Deletion confirmation | Also removes associated events |
| `related` | `(type: EntityType, id: string) => Promise<RelatedResult>` | Record + outbound/inbound relations + events | Scans schema relations and reverse relations |
| `checkUnique` | `(type: EntityType, key: string, value: unknown, excludeId?: string) => Promise<boolean>` | `true` if value is unique | Case-insensitive comparison |
| `reset` | `() => Promise<{ reset: true }>` | Confirmation | Restores seeded dataset, clears `failNext` |
| `setFailNext` | `(value: boolean) => void` | -- | One-shot: next request rejects with `NetworkError` |
| `peek` | `(type: EntityType) => EntityRecord[]` | Synchronous read | No latency, no `failNext` check. For dashboard KPIs. |
| `peekEvents` | `() => EntityEvent[]` | Synchronous read | All events, no latency |

Storage key: `mb-data-v1` in localStorage. The store is seeded on first load and mirrored to localStorage on every mutation.

### Mock Transport URL Routing

`src/api/mock-transport.ts` adapts mockDb to the `Transport` interface. It parses incoming request URLs and routes them to the correct mockDb function. The mock mirrors the live protocol: a single `/api/entities` collection discriminated by `entity_type`, Spring `Page<T>` envelopes on list, and 204/no-body deletes.

> **Scope.** The mock backend is a MonoBlocks demo affordance, not part of the HTTP layer. A project that ports the HTTP layer into a different codebase can skip it entirely, or keep it to get the same seeded demo data. See the [porting guide](Porting-HTTP-Layer-to-Another-Project) for the "do not port" list.

**URL parsing convention:**

```
/api/entities/{id}/{action}
```

| Segment | Meaning | Example |
|---------|---------|---------|
| `entities` | The single collection. Any other resource name is rejected | `entities` |
| `id` | Record identifier, or the reserved `types` / `check-unique` | `cust-001` |
| `action` | Sub-resource | `relationships`, `events` |

**Routing table:**

| Method | URL | mockDb call |
|--------|-----|-------------|
| `GET` | `/api/entities` | `list(type, { q, filters, sort })`, paged |
| `GET` | `/api/entities/types` | distinct entity types present |
| `GET` | `/api/entities/check-unique` | `checkUnique(type, key, value, excludeId)` |
| `GET` | `/api/entities/{id}` | `getRecord(type, id)` — the type is resolved from the id prefix |
| `GET` | `/api/entities/{id}/relationships` | empty page (the mock has no edges) |
| `GET` | `/api/entities/{id}/events` | empty page |
| `POST` | `/api/entities` | `create(type, data)` — returns 201 |
| `PATCH` | `/api/entities/{id}` | `update(type, id, data)` |
| `DELETE` | `/api/entities/{id}` | `remove(type, id)` — returns 204, no body |

POST requests return status `201`; `DELETE` returns `204`; all others return `200`.

### Transport Resolver

`src/api/transport-resolver.ts` is the single source of truth for which transport the app uses:

```ts
function getTransport(): Transport;          // returns the current transport (defaults to mockTransport)
function setTransport(transport: Transport): void;  // switch to a different transport
function resetTransport(): void;             // revert to mockTransport
```

Hooks and Resource classes should call `getTransport()` -- never import mockDb or the HTTP pipeline directly.

---

## 8. How To: Add a New Backend Route

This guide covers adding a new entity type end-to-end, from schema to working API calls.

### Step 1: Define the Schema Entity Type

In `src/schema/types.ts`, add the new type to `ENTITY_TYPES`:

```ts
export const ENTITY_TYPES = ['customer', 'site', 'equipment', 'technician', 'work_order', 'contract'] as const;
```

Then add the entity config to `SCHEMA` in `src/schema/config.tsx` with fields, relations, display rules, and nav paths.

### Step 2: Create a Resource Class

If the entity follows the standard CRUD pattern, extend `CrudResource`:

```ts
// src/api/resources/entity-resources.ts
import { CrudResource } from './crud-resource';
import type { EntityRecord } from '@/schema/types';
import type { Transport } from '@/http/types';

export class ContractResource extends CrudResource<EntityRecord> {
  constructor(transport: Transport) {
    super('contract', transport);   // entity type → entity_type on every request
  }
}
```

For non-CRUD endpoints, extend `Resource` directly and add custom methods using the protected `get`, `post`, `patch`, `del`, `request` helpers.

### Step 3: Register the Entity Type

There is no base path to register. Since commit `798958f` every entity type shares the single `/api/entities` collection, and the entity type travels with the request as the `entity_type` query parameter or body field. `src/api/resources/entity-resource-factory.ts` holds no path map — it caches one `CrudResource` per `EntityType`.

Register the new type in the schema instead:

```ts
// src/schema/types.ts
export const ENTITY_TYPES = [
  'customer',
  'site',
  'equipment',
  'technician',
  'work_order',
  'contract',       // add this line
] as const;
```

And add its schema config (fields, relations, display rules, nav paths) to `SCHEMA` in `src/schema/config.tsx`.

### Step 4: Add the Mock Storage Key

If using the mock backend, the per-type key is a mock-storage concern, not a URL path. Add it to `STORE_KEYS` in `src/schema/config.tsx`:

```ts
export const STORE_KEYS: Record<EntityType, CollectionKey> = {
  customer: 'customers',
  site: 'sites',
  equipment: 'equipment',
  technician: 'technicians',
  work_order: 'work_orders',
  contract: 'contracts',       // add this line
};
```

Also add the collection key to the `DataStore` interface in `src/schema/types.ts`, and provide seed data in `src/api/seed.ts`. The mock transport needs no change: it already routes the single `entities` collection and reads the type from `entity_type`.

### Step 5: Create TanStack Query Hooks

```ts
// src/hooks/useContractList.ts
import { useQuery } from '@tanstack/react-query';
import { getEntityResource } from '@/api/resources/entity-resource-factory';
import type { ListOptions } from '@/schema/types';

export function useContractList(opts?: ListOptions) {
  return useQuery({
    queryKey: ['list', 'contract', opts],
    queryFn: () => getEntityResource('contract').list(opts),
  });
}
```

### Step 6: Switch to Real Backend

When a real backend is available, call `setTransport()` before the app renders:

```ts
import { createApiClient } from '@/http/api-client';
import { setTransport } from '@/api/transport-resolver';
import { clearResourceCache } from '@/api/resources/entity-resource-factory';

const apiClient = createApiClient({
  baseURL: env.VITE_API_URL,
  tokenProvider: myTokenProvider,
});

setTransport(apiClient);
clearResourceCache();
```

After this, all `getEntityResource()` calls use the real API transport. The mock code remains importable for tests.

---

## 9. How To: Replace Mock with Real Backend

### Step 1: Set Up Environment Variables

The app reads `VITE_API_URL` from either Vite build-time env (`import.meta.env`) or a runtime config object (`window.config`). Runtime values override build-time values.

In `.env`:

```
VITE_API_URL=http://localhost:8080
VITE_KEYCLOAK_URL=http://localhost:8081
```

Or in `public/data/config.js`:

```js
window.config = {
  VITE_API_URL: 'https://api.example.com',
  VITE_KEYCLOAK_URL: 'https://auth.example.com',
};
```

See `src/env.ts` for the full Zod-validated schema.

### Step 2: Create the API Client and Set the Transport

```ts
import { createApiClient, setDefaultTokenProvider } from '@/http/api-client';
import { setTransport } from '@/api/transport-resolver';
import { clearResourceCache } from '@/api/resources/entity-resource-factory';

// 1. Set up the token provider (e.g. from Keycloak)
setDefaultTokenProvider(async () => {
  const token = await keycloak.token;
  return token ?? null;
});

// 2. Create the API client
const apiClient = createApiClient({
  baseURL: env.VITE_API_URL,
  tokenProvider: async () => (await keycloak.token) ?? null,
  traceProvider: async () => null,   // optional
  extractHeaders: ['x-request-id'],  // optional
});

// 3. Replace the transport
setTransport(apiClient);

// 4. Flush cached resources that hold the old mock transport
clearResourceCache();
```

### Step 3: Verify

Open the browser DevTools Network tab. Requests should now hit the real server:

- URLs resolve to `VITE_API_URL/api/{collection}/{id}`
- `Authorization: Bearer ...` header is present (if authenticated)
- `X-B3-TraceId` and `X-B3-SpanId` headers are present (if trace middleware is active)

If the real backend returns 401, the `auth:unauthorized` CustomEvent fires on `window`.

---

## 10. Error Handling Patterns

### Error Hierarchy Reference

All errors extend `ApiError`, which extends `Error`:

| Error | Key properties | When thrown |
|-------|---------------|-------------|
| `ApiError` | `message` | Base class, not thrown directly |
| `HttpError` | `status`, `statusText`, `path`, `body` | Server responded with a non-2xx status |
| `NetworkError` | `message` (default: `'Network error'`) | No response received (DNS failure, connection refused, timeout) |
| `AbortError` | `message` (default: `'Request aborted'`) | Request cancelled via `AbortSignal` |

All four are exported from `src/http/types.ts`:

```ts
import { ApiError, HttpError, NetworkError, AbortError } from '@/http/types';
```

### Catching Errors in UI Code

**In TanStack Query mutations** -- use the `onError` callback or check the mutation's `error` property:

```ts
const mutation = useMutation({
  mutationFn: (values) => getEntityResource('customer').create(values),
  onError: (error) => {
    if (error instanceof HttpError) {
      showToast(`Server error: ${error.status} ${error.statusText}`);
    } else if (error instanceof NetworkError) {
      showToast('Unable to reach the server. Check your connection.');
    }
  },
});
```

**In TanStack Query queries** -- the `error` property on the query result is set when the query function throws:

```ts
const { data, error, isError } = useEntityList('customer');

if (isError && error instanceof HttpError && error.status === 404) {
  // handle not found
}
```

**Error boundaries** -- for uncaught errors in React components, use an error boundary that can inspect `ApiError` subtypes and display appropriate messages.

### The `auth:unauthorized` Event

The axios transport dispatches `auth:unauthorized` when it receives a 401. Any code can listen:

```ts
// In your auth module or app root:
window.addEventListener('auth:unauthorized', () => {
  // Option 1: Redirect to login
  window.location.href = '/login';

  // Option 2: Attempt silent token refresh
  keycloak.login();

  // Option 3: Show a session-expired notification
  showToast('Your session has expired. Please log in again.');
});
```

This event is **not** dispatched by the mock transport. It only fires when the real axios transport receives a 401 response.

---

## 11. Testing Patterns

### Testing a Custom Middleware

Mock `next` and inspect `ctx` before and after:

```ts
import type { RequestContext, ResponseContext } from '@/http/types';

test('timingMiddleware records duration in meta', async () => {
  const mockResponse: ResponseContext = {
    data: { id: '1' },
    status: 200,
    statusText: 'OK',
    headers: {},
    meta: {},
    config: {} as any,
  };

  const next = vi.fn().mockResolvedValue(mockResponse);

  const ctx: RequestContext = {
    config: { url: '/api/test', method: 'GET' },
    meta: {},
  };

  const result = await timingMiddleware(ctx, next);

  expect(next).toHaveBeenCalledOnce();
  expect(result.meta.durationMs).toBeTypeOf('number');
  expect(result.meta.durationMs).toBeGreaterThanOrEqual(0);
});
```

### Using `mockDb.setFailNext()` for Error-State Tests

The one-shot `failNext` flag causes the next request to reject with a simulated `NetworkError`:

```ts
import * as mockDb from '@/api/mockDb';
import { getEntityResource } from '@/api/resources/entity-resource-factory';

test('handles network error gracefully', async () => {
  mockDb.setFailNext(true);

  const resource = getEntityResource('customer');
  await expect(resource.list({})).rejects.toThrow();

  // failNext resets after one request, so subsequent calls succeed
  const result = await resource.list({});
  expect(Array.isArray(result)).toBe(true);
});
```

### Mocking the Transport Module in API Client Tests

To test `createApiClient()` without making real HTTP calls, mock the `transport` module:

```ts
vi.mock('@/http/transport', () => ({
  transport: vi.fn().mockImplementation(async (ctx: RequestContext) => ({
    data: { mocked: true },
    status: 200,
    statusText: 'OK',
    headers: {},
    meta: { ...ctx.meta },
    config: ctx.config,
  })),
}));

import { createApiClient } from '@/http/api-client';

test('createApiClient injects baseURL', async () => {
  const client = createApiClient({
    baseURL: 'http://test.local',
    tokenProvider: async () => null,
  });

  const ctx: RequestContext = {
    config: { url: '/api/test', method: 'GET' },
    meta: {},
  };

  await client(ctx);
  expect(ctx.config.baseURL).toBe('http://test.local');
});
```

---

## Appendix: File Index

| File | Lines | Role |
|------|-------|------|
| `src/http/types.ts` | 90 | Core types, error hierarchy |
| `src/http/compose.ts` | 46 | Koa-style middleware composer |
| `src/http/transport.ts` | 109 | Axios transport, error mapping, 401 event |
| `src/http/api-client.ts` | 95 | Pipeline factory, default client |
| `src/http/resource.ts` | 76 | `Resource<T>` base class |
| `src/http/middlewares/auth.ts` | 32 | Bearer token injection |
| `src/http/middlewares/trace.ts` | 67 | B3 trace headers |
| `src/http/middlewares/retry.ts` | 66 | 5xx/NetworkError retry with backoff |
| `src/http/middlewares/headers.ts` | 36 | Response header extraction |
| `src/http/middlewares/offline.ts` | 23 | Placeholder -- not yet implemented |
| `src/http/middlewares/cache.ts` | 23 | Placeholder -- not yet implemented |
| `src/http/middlewares/index.ts` | 12 | Barrel re-exports |
| `src/api/resources/crud-resource.ts` | 133 | `CrudResource<T>` over the single `/api/entities` collection |
| `src/api/resources/entity-resources.ts` | 52 | 5 entity resource classes, one per entity type |
| `src/api/resources/entity-resource-factory.ts` | 52 | Cached factory, one `CrudResource` per `EntityType` |
| `src/api/mock-transport.ts` | 149 | URL routing to mockDb |
| `src/api/transport-resolver.ts` | 41 | Transport singleton with swap support |
| `src/api/mockDb.ts` | 394 | Mock backend with latency + localStorage |
| `src/env.ts` | 91 | Zod-validated environment config |
| `src/schema/types.ts` | 125 | Domain types, `EntityType`, `EntityRecord` |

---

## See Also

- [API Connection Layer](API-Connection-Layer) — the system-level architecture page for the same layer: module map, public interface, dependencies, and known constraints
- [Porting the HTTP Layer to Another Project](Porting-HTTP-Layer-to-Another-Project) — the canonical HTTP layer to copy into a different codebase, with the complete file contents
- [ADR-004: HTTP Layer Contract for Ports](ADR-004-HTTP-Layer-Contract-for-Ports) — the status-to-error model, the guard semantics, and the provenance rules
- [Middleware Authoring Guide](Middleware-Authoring-Guide) — how to write, register, and test custom middlewares
- [Resource Pattern Guide](Resource-Pattern-Guide) — how to create and wire typed resource classes
- [New API Entry Guide](New-API-Entry-Guide) — how to wire a new backend entity end to end
