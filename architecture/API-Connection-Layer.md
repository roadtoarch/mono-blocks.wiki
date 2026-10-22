---
type: Architecture
title: API Connection Layer
description: Koa-style middleware pipeline that handles every HTTP request leaving the frontend
last_updated: '2026-10-21'
---

# API Connection Layer

The API Connection Layer is a Koa-style middleware pipeline that handles every HTTP request leaving the frontend. It composes a chain of middleware functions around a single axios transport, giving each middleware a chance to inspect or modify the request before it is sent and the response after it returns. The design isolates all axios usage to one file, keeps the middleware contract framework-agnostic, and provides typed error classes that replace raw axios errors throughout the application.

## Purpose

Before this layer existed, every API call imported axios directly, handled tokens inline, and caught raw `AxiosError` objects. That spread authentication logic, retry behavior, and error mapping across dozens of files. The middleware pipeline centralizes those cross-cutting concerns into composable, testable units that run in a predictable order for every request.

## Structure

The layer lives in `frontend/src/http/` and consumes one environment variable (`VITE_API_URL`). Concrete resources and their TanStack Query hooks live in `frontend/src/api/`.

| Module | Role |
| -------- | ------ |
| `http/types.ts` | Shared type definitions: `RequestContext`, `ResponseContext`, `Middleware`, `Transport`, error hierarchy |
| `http/compose.ts` | Middleware composition engine: `compose(middlewares, transport) → Transport` |
| `http/transport.ts` | Sole axios boundary: translates `RequestContext` → axios call, maps errors |
| `http/middlewares/auth.ts` | Injects `Authorization: Bearer` header via `TokenProvider` callback |
| `http/middlewares/trace.ts` | Injects Zipkin B3 propagation headers (`X-B3-TraceId`, `X-B3-SpanId`) |
| `http/middlewares/retry.ts` | Retries 5xx and `NetworkError` with exponential back-off and jitter |
| `http/middlewares/headers.ts` | Extracts named response headers into `res.meta.headers` |
| `http/api-client.ts` | Factory: `createApiClient(config) → Transport`; exports default instance and `request` alias |
| `http/resource.ts` | `Resource<T>` base class: typed CRUD convenience methods wrapping a `Transport` |
| `api/resources/*.ts` | Concrete resources extending `Resource<T>` (e.g. `MeResource`, `UserResource`) |
| `api/*.ts` | TanStack Query hooks that instantiate resources as module singletons |

## Behaviour

### Middleware Pipeline

```mermaid
graph LR
    Caller["Caller<br/><code>request(ctx)</code>"]
    Auth["auth<br/>Bearer token"]
    Trace["trace<br/>B3 headers"]
    Retry["retry<br/>5xx / network"]
    Headers["headers<br/>extract res headers"]
    Transport["transport<br/>axios call"]

    Caller --> Auth --> Trace --> Retry --> Headers --> Transport
    Transport -.-> Headers -.-> Retry -.-> Trace -.-> Auth -.-> Caller
```

Every request enters through `createApiClient`, which composes the standard middleware stack (`auth → trace → retry → headers`) with the `transport` function as the terminal stage. On the response path, control bubbles back through the middlewares in reverse order, allowing each one to inspect or enrich the response.

### Request Lifecycle — Sequence Diagram

The following sequence shows a complete request lifecycle from a React component through the pipeline and back. Each middleware modifies the context on the request path, and each middleware may enrich the response on the way back.

```mermaid
sequenceDiagram
    participant C as Component
    participant H as useQuery hook
    participant R as UserResource
    participant AC as ApiClient (request)
    participant Auth as auth middleware
    participant Trace as trace middleware
    participant Retry as retry middleware
    participant Hdr as headers middleware
    participant T as transport (axios)
    participant S as Backend Server

    C->>H: useUsersQuery()
    H->>R: userResource.list()
    R->>AC: request(ctx)
    AC->>Auth: ctx + next()
    Auth->>Trace: ctx (with Bearer) + next()
    Trace->>Retry: ctx (with B3 headers) + next()
    Retry->>Hdr: ctx + next()
    Hdr->>T: ctx
    T->>S: HTTP GET /api/users
    S-->>T: 200 JSON
    T-->>Hdr: ResponseContext
    Hdr-->>Retry: res (with extracted headers)
    Retry-->>Trace: res
    Trace-->>Auth: res (with traceId/spanId in meta)
    Auth-->>AC: res
    AC-->>R: res.data
    R-->>H: UsersPageResponse
    H-->>C: render
```

### Context Data Flow

Context objects are the only data passed between pipeline stages. The `RequestContext` is built once by the Resource and mutated by each middleware on the way out; the `ResponseContext` is built by the transport and enriched by each middleware on the way back.

```mermaid
graph TD
    subgraph Request Path
        RC["RequestContext<br/>config: url, method, headers, params, data<br/>meta: maxRetries, ..."]
        RC -->|"auth adds<br/>Authorization"| RC1["config.headers.Authorization"]
        RC1 -->|"trace adds<br/>X-B3-*"| RC2["config.headers.X-B3-*"]
        RC2 -->|"transport<br/>sends"| SERVER["Backend"]
    end
    subgraph Response Path
        SERVER -->|"200 JSON"| RES["ResponseContext<br/>data, status, headers, meta"]
        RES -->|"headers extracts<br/>X-RateLimit-*"| RES1["res.meta.headers"]
        RES1 -->|"trace writes<br/>traceId, spanId"| RES2["res.meta.traceId, spanId"]
        RES2 -->|"retry writes<br/>retryCount"| RES3["res.meta.retryCount"]
    end
```

### Request and Response Contexts

The pipeline passes two mutable context objects:

**`RequestContext`** — travels forward through middlewares to transport:

```typescript
interface RequestContext {
  config: RequestConfig;   // url, method, headers, params, data, signal, timeout, etc.
  meta: Record<string, unknown>; // pipeline-only instructions (e.g. maxRetries, retryDelayMs)
}
```

**`ResponseContext`** — travels backward through middlewares to the caller:

```typescript
interface ResponseContext<T = unknown> {
  data: T;
  status: number;
  statusText: string;
  headers: Record<string, string>;
  meta: Record<string, unknown>; // pipeline-derived metadata (e.g. traceId, spanId, retryCount)
  config: RequestConfig;
}
```

Middlewares mutate `ctx.config` before calling `next()` to affect what the transport sends, and mutate `res.meta` after `await next()` to pass data to upstream consumers.

### Middleware Signature

```typescript
type Middleware = (
  ctx: RequestContext,
  next: () => Promise<ResponseContext>,
) => Promise<ResponseContext>;
```

Calling `next()` delegates to the next middleware (or transport, if this is the last middleware). Calling `next()` again while a previous call is still in flight throws — the composition engine tracks in-flight levels and rejects concurrent duplicates, so two responses never race through one chain. A *settled* `next()` may be re-invoked: sequential re-entry re-runs the downstream chain, which is the retry middleware's contract.

### Transport

```typescript
type Transport = (ctx: RequestContext) => Promise<ResponseContext>;
```

The transport is the terminal function. `http/transport.ts` is the only file that imports axios. It translates a `RequestContext` into an `AxiosRequestConfig`, calls `axios()`, and maps the result (or error) back into the pipeline's types.

### Error Hierarchy

```mermaid
graph TD
    ApiError["ApiError<br/><code>name: 'ApiError'</code>"]
    HttpError["HttpError<br/><code>status, statusText, path, body</code>"]
    NetworkError["NetworkError<br/><code>message</code>"]
    AbortError["AbortError<br/><code>message</code>"]

    HttpError --> ApiError
    NetworkError --> ApiError
    AbortError --> ApiError
```

| Error | When thrown | Key fields |
| ------- | ------------- | ------------ |
| `HttpError` | Server responded with non-2xx | `status`, `statusText`, `path`, `body` |
| `NetworkError` | No response received (DNS, timeout, CORS, offline) | `message` |
| `AbortError` | Request cancelled via `AbortSignal` | `message` |

All three extend `ApiError`, so callers can distinguish pipeline errors from unrelated exceptions with a single `instanceof ApiError` check.

### 401 Unauthorized Event

When the transport receives a 401 response, it dispatches a `auth:unauthorized` `CustomEvent` on `window` before throwing `HttpError`. This preserves backward compatibility with the existing auth event system that triggers re-authentication flows:

```typescript
window.dispatchEvent(new CustomEvent('auth:unauthorized'));
```

### Default Middleware Stack

| Order | Middleware | What it does |
| ------- | ----------- | -------------- |
| 1 | `auth` | Reads token from `TokenProvider`, sets `Authorization: Bearer <token>` header. Skips header if provider returns `null`. |
| 2 | `trace` | Generates `X-B3-TraceId` (32-hex) and `X-B3-SpanId` (16-hex), sets request headers, writes both into `res.meta`. |
| 3 | `retry` | Retries on 5xx `HttpError` or `NetworkError`. Uses exponential back-off with full jitter. Reads `ctx.meta.maxRetries` (default 3) and `ctx.meta.retryDelayMs` (default 1000). Writes `res.meta.retryCount` on success. |
| 4 | `headers` | Extracts configured response header names into `res.meta.headers` (lowercase keys). |
| 5 | `transport` | Performs the actual HTTP request via axios. Maps errors. Dispatches `auth:unauthorized` on 401. |

Additional middlewares from `ApiClientConfig.middlewares` are prepended before `auth`, so they run first on the request path and last on the response path.

### ApiClient Factory

```typescript
const request = createApiClient({
  baseURL: env.VITE_API_URL,
  tokenProvider: oidcTokenProvider,
  extractHeaders: ['X-RateLimit-Limit', 'X-RateLimit-Remaining'],
});
```

`createApiClient` returns a `Transport` function. The default instance uses `VITE_API_URL` and starts with a `null` token provider (no auth). Call `setDefaultTokenProvider(provider)` once during app bootstrap after the OIDC UserManager is ready.

### Resource Base Class

`Resource<T>` wraps a `Transport` with typed convenience methods:

| Method | HTTP | Returns |
| -------- | ------ | --------- |
| `get<R>(path?, config?)` | GET | `Promise<R>` |
| `post<R>(path?, data?, config?)` | POST | `Promise<R>` |
| `patch<R>(path?, data?, config?)` | PATCH | `Promise<R \| undefined>` (204 → `undefined`) |
| `del<R>(path?, config?)` | DELETE | `Promise<R \| undefined>` (204 → `undefined`) |

Each method calls the internal `request<R>(method, path, config)` which builds a full `RequestContext` with `Content-Type: application/json` and passes it through the transport. Concrete resources extend `Resource<T>`, set a `basePath`, and add typed methods.

### Module Dependency Graph

```mermaid
graph TD
    Types["types.ts"]
    Compose["compose.ts"]
    Transport["transport.ts"]
    AuthMW["middlewares/auth.ts"]
    TraceMW["middlewares/trace.ts"]
    RetryMW["middlewares/retry.ts"]
    HeadersMW["middlewares/headers.ts"]
    ApiClient["api-client.ts"]
    Resource["resource.ts"]
    Resources["api/resources/*"]
    Hooks["api/*.ts"]

    Types --> Compose
    Types --> Transport
    Types --> AuthMW
    Types --> TraceMW
    Types --> RetryMW
    Types --> HeadersMW
    Types --> ApiClient
    Types --> Resource
    Compose --> ApiClient
    AuthMW --> ApiClient
    TraceMW --> ApiClient
    RetryMW --> ApiClient
    HeadersMW --> ApiClient
    Transport --> ApiClient
    ApiClient --> Hooks
    Resource --> Resources
    ApiClient --> Resources
    Resources --> Hooks
```

`types.ts` is the shared foundation — every other module imports from it. `compose.ts` and the middleware factories are consumed only by `api-client.ts`. `resource.ts` depends on `types.ts` and a `Transport` instance. Concrete resources and hooks form the top layer.

## Public Interface

| Export | Module | Purpose |
| -------- | -------- | --------- |
| `createApiClient` | `http/api-client` | Factory for configured pipeline instances |
| `request` | `http/api-client` | Default instance for the primary backend |
| `setDefaultTokenProvider` | `http/api-client` | Replaces the default instance's token provider |
| `Resource` | `http/resource` | Base class for typed CRUD wrappers |
| `ApiError`, `HttpError`, `NetworkError`, `AbortError` | `http/types` | Typed error classes |
| `Middleware`, `Transport`, `RequestContext`, `ResponseContext` | `http/types` | Core type aliases and interfaces |

## Dependencies

| Dependency              | Version | Used by                              |
|-------------------------|---------|--------------------------------------|
| `axios`              | latest  | `http/transport.ts` (sole import)    |
| `@tanstack/react-query` | latest  | `api/*.ts` (hooks layer only)    |

The middleware pipeline itself has no runtime dependencies beyond `axios`. TanStack Query is used only in the hooks layer, not in the `http/` modules.

## Known Constraints

- **Single axios boundary.** Any feature requiring a different HTTP library must either replace `transport.ts` or be implemented as a middleware that never calls `next()`.
- **Canonical status to error model.** The transport rejects every non-2xx status and maps it onto the error hierarchy: 2xx is the only success; 3xx surfaces distinctly as a `RedirectError` (not a success, not retryable); 4xx is not retried except 408 and 429; 5xx is retried with back-off; no response at all is a retryable `NetworkError`; a cancelled request is a non-retryable `AbortError`. The transport must not set `validateStatus: () => true` — that would make every 4xx and 5xx invisible to the retry middleware. See [ADR-004: HTTP Layer Contract for Ports](ADR-004-HTTP-Layer-Contract-for-Ports).
- **`compose()` guard contract.** A concurrent duplicate `next()` throws `next() called multiple times` — two responses must never race through one chain. A *settled* `next()` may be re-invoked: sequential re-entry re-runs the downstream chain, which is the retry middleware's contract. The tracked `frontend/src/http/compose.ts` lines 26-41 still hold the older monotonic guard that rejects any second call and breaks retry through the pipeline; the corrected `inFlight` implementation is in the untracked reference copy `frontend_old/src/http/compose.ts` lines 41-69 and in the [porting guide](Porting-HTTP-Layer-to-Another-Project).
- **`meta` is untyped.** `ctx.meta` and `res.meta` are `Record<string, unknown>` — middleware contracts are implicit. Callers must know which keys a middleware reads or writes.
- **Retry does not distinguish idempotence.** The retry middleware retries all 5xx and network errors regardless of whether the request is idempotent (e.g. it will retry a failed POST).
- **401 event is a global side effect.** The `auth:unauthorized` CustomEvent fires on `window` and cannot be scoped to a single request or client instance.

## Change Impact

Changes to this page may require updates to [Middleware-Authoring-Guide](Middleware-Authoring-Guide), [Resource-Pattern-Guide](Resource-Pattern-Guide), and any component documentation that references the API layer.

The canonical status to error model and the `compose()` guard contract also live in [ADR-004: HTTP Layer Contract for Ports](ADR-004-HTTP-Layer-Contract-for-Ports) and in the [Porting the HTTP Layer to Another Project](Porting-HTTP-Layer-to-Another-Project) guide, which carries the complete file contents a porting project copies. A change to either rule must be applied in all three places.

## See Also

- [API Connection Layer Pattern](API-Connection-Layer-Pattern) — the pattern deep-dive for the same layer: the middleware catalogue, the `Resource` pattern, the mock transport, and the tracked-codebase defects
- [Middleware-Authoring-Guide](Middleware-Authoring-Guide) — how to write, register, and test custom middlewares
- [Resource-Pattern-Guide](Resource-Pattern-Guide) — how to create and wire typed resource classes
- [Porting-HTTP-Layer-to-Another-Project](Porting-HTTP-Layer-to-Another-Project) — the canonical HTTP layer to copy into a different codebase, with the complete file contents
- [ADR-004: HTTP Layer Contract for Ports](ADR-004-HTTP-Layer-Contract-for-Ports) — the status to error model, the guard semantics, and the provenance rules
- [Frontend Architecture](Frontend-Architecture) — overall frontend structure
- [Identity and Auth](Identity-And-Auth) — Keycloak, OIDC, and the auth flow
