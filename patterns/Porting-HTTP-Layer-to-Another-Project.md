---
type: Pattern
title: Porting the HTTP Layer to Another Project
description: Self-contained, normative guide for copying the MonoBlocks HTTP/API layer into a different codebase that uses AWS Amplify v6 with Cognito
last_updated: '2026-10-21'
---

# Pattern: Porting the HTTP Layer to Another Project

> **Type:** Pattern
> **Domain:** HTTP / API Connection Layer
> **Applies to:** TypeScript, any SPA that authenticates with AWS Amplify v6 + Cognito
> **Enforced by:** Code review
> **Last updated:** 2026-10-21
> **Status:** Current

## Overview

This page is the porting base for the MonoBlocks HTTP layer. It carries one canonical model — pipeline shape, error hierarchy, status classification, `compose()` guard semantics, and the Cognito token recipes — with the complete, copy-pasteable source for every file in the manifest.

A reader with no access to the MonoBlocks source can implement the layer from this page alone.

## Purpose

Two teams hit the same wall: they need a Koa-style middleware pipeline in front of their API, and the only reference implementation they can see is a description of one. Descriptions drift. Code does not. This page replaces the description with the code.

Three things make it usable as a porting base:

- **One model, not two.** The MonoBlocks repository contains two frontend generations, and the published wiki documentation mixed them. This page states the correct combination and says which file each line came from.
- **Complete file contents.** Every file in the manifest is reproduced in full. Nothing is elided with "the rest is unchanged".
- **The auth seam is already cut.** The pipeline takes a `TokenProvider` callback and knows nothing about the identity provider. Cognito plugs in at one function.

## Scope

In scope:

- The middleware pipeline: `types.ts`, `compose.ts`, `transport.ts`, `api-client.ts`, `resource.ts`, and the four middlewares.
- The Cognito / Amplify v6 authentication seam: token provider, token selection, 401 handling, RBAC claim swap.
- The offline PWA queue, as an optional extension.

Out of scope:

- The domain layer (resources, hooks, components). The port supplies the transport; the target project supplies its own domain classes.
- The mock backend. It is a MonoBlocks demo affordance, not part of the HTTP layer. See [Do not port](#7-do-not-port).
- The tenant, theming, telemetry, and devtools modules. All MonoBlocks-specific.

## Who this is for

A team porting this layer into a codebase that uses **AWS Amplify v6** with **Cognito** for authentication. That means:

- The API is behind a Cognito user pool, either directly (a resource server validating Cognito tokens) or through API Gateway (JWT authorizer, Cognito user pools or OIDC).
- The browser app uses `aws-amplify/auth` for sign-in and token retrieval.
- The team knows the shape of a TypeScript SPA but has never seen the MonoBlocks codebase.

---

## 1. The canonical model in one page

### 1.1 Pipeline shape

Every request travels through a fixed stack of middlewares and terminates at one transport function. The transport is the only file that touches the network.

```text
[custom middlewares] → [auth] → [trace] → [retry] → [headers] → [transport]
```

On the request path each middleware may inspect or modify `ctx`. On the response path it may enrich `res.meta`. A middleware that does not call `next()` short-circuits the pipeline and returns its own `ResponseContext`.

The stack is assembled once, at client construction. The default client is a **stable instance** — it is not rebuilt per request.

### 1.2 Canonical status to error model

The transport rejects every non-2xx status and maps it onto the error hierarchy. This is the single most important rule in the layer, because it is what makes the retry middleware able to see a server error at all.

| Status | Outcome | Error thrown | Retryable |
|--------|---------|--------------|-----------|
| 2xx | Success | none — the response resolves | n/a |
| 3xx | Redirect, or 304 Not Modified | `RedirectError` (extends `HttpError`) | no |
| 4xx | Client error | `HttpError` | 408 and 429 only |
| 5xx | Server error | `HttpError` | yes |

Notes on the edges:

- **3xx is not a success.** The browser's XHR layer normally follows redirects transparently, so a 3xx that reaches the client means an unfollowable redirect (a missing or cross-origin `Location`) or a 304 Not Modified. It is surfaced as `RedirectError` so a caller never mistakes it for a 2xx, and it is never retried.
- **408 and 429 are the retryable 4xx codes.** A request timeout and a rate limit describe a transient server-side condition. Every other 4xx describes a request the server will reject again the same way, so replaying it wastes a round trip.
- **5xx is retryable** with exponential back-off and full jitter.
- **No response at all** is a `NetworkError` and is retryable. A cancelled request is an `AbortError` and is not.

The transport must **not** set `validateStatus: () => true`. Axios rejects non-2xx responses by default, and that default is what the retry middleware depends on. Flattening every status into a resolved response makes the whole 5xx branch of the retry middleware dead code.

This model is recorded in [ADR-004: HTTP Layer Contract for Ports](ADR-004-HTTP-Layer-Contract-for-Ports).

### 1.3 `compose()` guard semantics

The composition engine has exactly two halves to its contract:

- **A concurrent duplicate `next()` throws.** Calling `next()` again while the previous call is still in flight would race two responses through one chain. The engine throws `next() called multiple times`.
- **A sequential re-entry re-runs the downstream chain.** Once the previous call has settled — success or failure — calling `next()` again dispatches the chain again. This is the retry middleware's contract: a failed attempt is awaited and throws, then the next attempt re-dispatches.

The implementation tracks in-flight levels in a `Set`. A level is marked while its middleware call runs and unmarked when that call settles.

An older guard compared the requested index against a monotonic counter, which rejected *any* second call. That broke retry through `compose` entirely, and the breakage was invisible to the test suite because the retry unit tests mocked `next` in isolation. Copy the `Set` version in [3.2](#32-composets). Copy the integration tests in [8. Testing](#8-testing).

---

## 2. Canonical file manifest

Create these files in the target project. The paths assume a `src/http/` module; adjust the prefix to match your alias.

| File | Required | Purpose |
|------|----------|---------|
| `src/http/types.ts` | yes | Core types and the error hierarchy |
| `src/http/compose.ts` | yes | Middleware composition engine |
| `src/http/transport.ts` | yes | The axios boundary and the status to error mapping |
| `src/http/api-client.ts` | yes | `createApiClient()` factory, stable default client, `setDefaultTokenProvider()` |
| `src/http/resource.ts` | yes | `Resource<T>` base class |
| `src/http/config.ts` | yes | The backend base URL — the only file that knows where the API lives |
| `src/http/middlewares/auth.ts` | yes | Bearer token injection |
| `src/http/middlewares/trace.ts` | yes | B3 trace headers |
| `src/http/middlewares/retry.ts` | yes | Status-aware retry with back-off |
| `src/http/middlewares/headers.ts` | yes | Response header extraction |
| `src/http/middlewares/index.ts` | yes | Barrel for the middleware factories |
| `src/http/index.ts` | no | Public barrel for the whole module |
| `src/offline/onlineStore.ts` | optional | Connectivity store |
| `src/offline/queueStore.ts` | optional | IndexedDB-backed pending-mutation queue |
| `src/offline/replay.ts` | optional | Ordered replay on reconnect |
| `src/offline/registerServiceWorker.ts` | optional | Service worker registration |
| `src/http/middlewares/offline.ts` | optional | The offline short-circuit middleware |

Runtime dependencies: `axios`. Optional: `aws-amplify` (for the Cognito section only), and IndexedDB and the Service Worker API for the optional offline queue.

---

## 3. Canonical source

Every file below is reproduced in full. The provenance comment at the top of each block names the MonoBlocks origin and its line range, and flags any deliberate divergence.

### 3.1 `types.ts`

Provenance: MonoBlocks `frontend/src/http/types.ts` (tracked, 89 lines). The type shapes and the error hierarchy are unchanged. `RedirectError` is added by this port to satisfy the "surface a 3xx distinctly" rule in [1.2](#12-canonical-status-to-error-model).

```ts
/**
 * HTTP pipeline types.
 *
 * Core type definitions for the Koa-style middleware pipeline. Every request
 * flows through the middlewares and a single transport function, which makes
 * each concern (auth, tracing, retry) unit-testable in isolation.
 *
 * Porting provenance: mono-blocks `frontend/src/http/types.ts` (tracked).
 * The only addition is `RedirectError`, which implements the canonical
 * status to error model (ADR-004).
 */

// ─── HTTP Method ──────────────────────────────────────────────────────────────

export type HttpMethod = 'GET' | 'POST' | 'PUT' | 'PATCH' | 'DELETE' | 'HEAD' | 'OPTIONS';

// ─── Request ──────────────────────────────────────────────────────────────────

export interface RequestConfig {
  url: string;
  method: HttpMethod;
  baseURL?: string;
  headers?: Record<string, string>;
  params?: Record<string, unknown>;
  data?: unknown;
  signal?: AbortSignal;
  timeout?: number;
  responseType?: 'arraybuffer' | 'blob' | 'document' | 'json' | 'text' | 'stream';
}

export interface RequestContext {
  config: RequestConfig;
  /** Bag for middleware-to-middleware communication (retry count, trace IDs, etc.). */
  meta: Record<string, unknown>;
}

// ─── Response ─────────────────────────────────────────────────────────────────

export interface ResponseContext<T = unknown> {
  data: T;
  status: number;
  statusText: string;
  headers: Record<string, string>;
  meta: Record<string, unknown>;
  config: RequestConfig;
}

// ─── Pipeline signatures ──────────────────────────────────────────────────────

export type Middleware = (
  ctx: RequestContext,
  next: () => Promise<ResponseContext>,
) => Promise<ResponseContext>;

export type Transport = (ctx: RequestContext) => Promise<ResponseContext>;

// ─── Error hierarchy ──────────────────────────────────────────────────────────

export class ApiError extends Error {
  constructor(message: string) {
    super(message);
    this.name = 'ApiError';
  }
}

export class HttpError extends ApiError {
  readonly status: number;
  readonly statusText: string;
  readonly path: string;
  readonly body: unknown;

  constructor(status: number, statusText: string, path: string, body?: unknown) {
    super(`HTTP ${String(status)} ${statusText} — ${path}`);
    this.name = 'HttpError';
    this.status = status;
    this.statusText = statusText;
    this.path = path;
    this.body = body;
  }
}

/**
 * A 3xx status that reached the client.
 *
 * The browser normally follows redirects transparently, so a surfaced 3xx
 * means an unfollowable redirect (missing or cross-origin `Location`) or a
 * 304 Not Modified. It is not a success and it is not retryable, so it gets
 * its own type rather than being folded into `HttpError`.
 */
export class RedirectError extends HttpError {
  constructor(status: number, statusText: string, path: string, body?: unknown) {
    super(status, statusText, path, body);
    this.name = 'RedirectError';
  }
}

export class NetworkError extends ApiError {
  constructor(message = 'Network error') {
    super(message);
    this.name = 'NetworkError';
  }
}

export class AbortError extends ApiError {
  constructor(message = 'Request aborted') {
    super(message);
    this.name = 'AbortError';
  }
}
```

### 3.2 `compose.ts`

Provenance: MonoBlocks `frontend_old/src/http/compose.ts` lines 41-69. The tracked `frontend/src/http/compose.ts` lines 26-41 hold the older monotonic guard and must **not** be used — see [Provenance](#provenance).

```ts
/**
 * Middleware composition engine.
 *
 * Implements Koa-style middleware chaining: each middleware receives
 * `(ctx, next)` and `await next()` passes control to the next middleware
 * (or the transport). Responses bubble back through the stack in reverse
 * order, allowing post-processing.
 *
 * Porting provenance: mono-blocks `frontend_old/src/http/compose.ts`
 * (lines 41-69). The tracked `frontend/src/http/compose.ts` uses a monotonic
 * `i <= index` guard that rejects any second `next()` call, which breaks
 * retry through compose. See the Provenance section.
 */

import type { Middleware, RequestContext, ResponseContext, Transport } from './types';

/**
 * Composes an array of middlewares and a transport into a single
 * {@link Transport} function.
 *
 * Execution order:
 * 1. `middlewares[0]` → calls `next()` →
 * 2. `middlewares[1]` → calls `next()` →
 * 3. … → `middlewares[N-1]` → calls `next()` →
 * 4. `transport(ctx)` returns a `ResponseContext`
 * 5. Response bubbles back: `middlewares[N-1]` → … → `middlewares[0]`
 *
 * A middleware that does **not** call `next()` short-circuits the pipeline
 * and must return its own `ResponseContext` (e.g. a cache hit).
 *
 * Re-entry semantics:
 * - **Concurrent duplicate** `next()` calls (invoked again while a
 *   previous call is still in flight) are rejected — they would race
 *   two responses through the same chain.
 * - **Sequential re-entry** (await the first call, invoke `next()`
 *   again after it settles) re-runs the downstream chain. This is the
 *   retry middleware's contract: a failed attempt is awaited (and
 *   throws), then the next attempt re-dispatches downstream.
 *
 * @throws {Error} If `next()` is called again while a previous call is
 *   still in flight — this indicates a logic error that would break
 *   the chain.
 */
export const compose = (middlewares: Middleware[], transport: Transport): Transport => {
  return async (ctx: RequestContext): Promise<ResponseContext> => {
    // Levels whose downstream chain is currently executing. A level is
    // marked while its middleware call runs and unmarked when that call
    // settles, so concurrent duplicates throw while sequential
    // re-entry (retry) is allowed.
    const inFlight = new Set<number>();

    const dispatch = async (i: number): Promise<ResponseContext> => {
      if (inFlight.has(i)) {
        throw new Error('next() called multiple times');
      }
      inFlight.add(i);

      try {
        // End of middleware chain — hand off to transport.
        if (i >= middlewares.length) {
          return await transport(ctx);
        }

        const middleware = middlewares[i];
        return await middleware(ctx, () => dispatch(i + 1));
      } finally {
        inFlight.delete(i);
      }
    };

    return dispatch(0);
  };
};
```

### 3.3 `transport.ts`

Provenance: MonoBlocks `frontend_old/src/http/transport.ts` lines 105-141 (the axios call and the error mapping) and `frontend/src/http/transport.ts` lines 83-85 (the 401 `auth:unauthorized` event). The status classification and the removal of `validateStatus: () => true` are the canonical model from ADR-004.

```ts
/**
 * Transport layer — the sole file allowed to import axios.
 *
 * Translates a {@link RequestContext} into an axios call, then maps the
 * axios response (or error) back into a {@link ResponseContext} or a typed
 * pipeline error ({@link HttpError}, {@link RedirectError},
 * {@link NetworkError}, {@link AbortError}).
 *
 * Canonical status to outcome classification:
 *
 * | Status | Outcome      | Error         | Retryable |
 * |--------|--------------|---------------|-----------|
 * | 2xx    | success      | —             | n/a       |
 * | 3xx    | redirect     | RedirectError | no        |
 * | 4xx    | client error | HttpError     | 408, 429  |
 * | 5xx    | server error | HttpError     | yes       |
 *
 * On a 401 response it dispatches a global `auth:unauthorized` CustomEvent
 * so the auth layer can react without importing this module.
 *
 * Porting provenance: mono-blocks `frontend_old/src/http/transport.ts`
 * (lines 105-141) and `frontend/src/http/transport.ts` (lines 83-85).
 */

import axios from 'axios';

import { AbortError, HttpError, NetworkError, RedirectError } from './types';

import type { AxiosError, AxiosRequestConfig, AxiosResponse } from 'axios';
import type { RequestContext, ResponseContext } from './types';

// ── Status classification ────────────────────────────────────────────────────

/** How a HTTP status class maps onto a pipeline outcome. */
export type StatusOutcome = 'success' | 'redirect' | 'client-error' | 'server-error';

/**
 * Classify a HTTP status code.
 *
 * - `2xx` → success
 * - `3xx` → redirect (or 304 Not Modified). A 3xx that reaches the client
 *   was not followed by the browser's XHR layer, so it is never a success.
 * - `4xx` → client error
 * - `5xx` → server error
 */
export const classifyStatus = (status: number): StatusOutcome => {
  if (status >= 200 && status < 300) return 'success';
  if (status >= 300 && status < 400) return 'redirect';
  if (status >= 400 && status < 500) return 'client-error';
  return 'server-error';
};

/**
 * Build the typed pipeline error for a non-2xx response.
 *
 * A 3xx produces a {@link RedirectError} so callers can tell "the server
 * redirected me" apart from "the server rejected me". Everything else
 * produces an {@link HttpError} carrying the status, status text, path and
 * response body.
 */
export const toPipelineError = (
  status: number,
  statusText: string,
  path: string,
  body?: unknown,
): HttpError => {
  if (classifyStatus(status) === 'redirect') {
    return new RedirectError(status, statusText, path, body);
  }
  return new HttpError(status, statusText, path, body);
};

// ── 401 event ────────────────────────────────────────────────────────────────

/**
 * Dispatched when the backend responds with HTTP 401.
 *
 * The transport has no knowledge of the auth library, so it only announces
 * the event. A Cognito target listens for it and runs its sign-out and
 * sign-in flow.
 */
const dispatchUnauthorized = (): void => {
  globalThis.dispatchEvent(new CustomEvent('auth:unauthorized'));
};

// ── Header normalisation ─────────────────────────────────────────────────────

/**
 * Normalise an axios response header record to `Record<string, string>`.
 *
 * Axios may return headers as a `Headers` object or a plain record. This
 * helper always produces a flat `Record<string, string>` for the pipeline.
 */
const normalizeHeaders = (headers: unknown): Record<string, string> => {
  if (headers instanceof Headers) {
    const out: Record<string, string> = {};
    headers.forEach((value, key) => {
      out[key] = value;
    });
    return out;
  }

  if (typeof headers === 'object' && headers !== null) {
    return Object.fromEntries(
      Object.entries(headers as Record<string, unknown>).map(([key, val]) => [key, String(val)]),
    );
  }

  return {};
};

// ── Error mapping ────────────────────────────────────────────────────────────

/**
 * Maps an {@link AxiosError} to the pipeline's typed error hierarchy.
 *
 * - `ERR_CANCELED` or `ECONNABORTED` with an abort cause → {@link AbortError}
 * - `error.response` present (the server replied with a non-2xx) →
 *   {@link HttpError} or {@link RedirectError}
 * - no response at all → {@link NetworkError}
 */
const mapAxiosError = (error: AxiosError): never => {
  // Aborted via AbortSignal or an axios timeout.
  if (
    error.code === 'ERR_CANCELED' ||
    (error.code === 'ECONNABORTED' && error.config?.signal?.aborted)
  ) {
    throw new AbortError(error.message);
  }

  // The server replied with a non-2xx status.
  if (error.response) {
    const { status, statusText, data } = error.response;
    const path = error.config?.url ?? 'unknown';

    // Announce a 401 to the auth layer.
    if (status === 401) {
      dispatchUnauthorized();
    }

    throw toPipelineError(status, statusText, path, data);
  }

  // Network-level failure (no response received).
  throw new NetworkError(error.message);
};

// ── Transport function ───────────────────────────────────────────────────────

/**
 * Performs the actual HTTP request via axios.
 *
 * This is the only function in the codebase that calls axios directly. All
 * other modules go through the middleware pipeline, which eventually invokes
 * this transport.
 */
export const transport = async (ctx: RequestContext): Promise<ResponseContext> => {
  const { config } = ctx;

  const axiosConfig: AxiosRequestConfig = {
    url: config.url,
    method: config.method,
    baseURL: config.baseURL,
    headers: config.headers,
    params: config.params,
    data: config.data,
    signal: config.signal,
    timeout: config.timeout,
    responseType: config.responseType,
    // No `validateStatus: () => true` here. Axios rejects every non-2xx
    // response, and `mapAxiosError` turns the rejection into the typed error
    // hierarchy. Flattening every status into a resolved response here would
    // make the retry middleware blind to 5xx.
  };

  let response: AxiosResponse;

  try {
    response = await axios(axiosConfig);
  } catch (error: unknown) {
    if (axios.isAxiosError(error)) {
      mapAxiosError(error);
    }

    // Non-axios error (should not happen in normal operation).
    throw new NetworkError(error instanceof Error ? error.message : 'Unknown error');
  }

  return {
    data: response.data,
    status: response.status,
    statusText: response.statusText,
    headers: normalizeHeaders(response.headers),
    meta: { ...ctx.meta },
    config,
  };
};
```

### 3.4 `middlewares/auth.ts`

Provenance: MonoBlocks `frontend/src/http/middlewares/auth.ts` (tracked, 30 lines). Unchanged.

```ts
/**
 * Auth middleware.
 *
 * Injects an `Authorization: Bearer <token>` header into every request.
 * When the token provider returns `null` the header is omitted, allowing
 * public (unauthenticated) endpoints to work without a token.
 *
 * Porting provenance: mono-blocks `frontend/src/http/middlewares/auth.ts`
 * (tracked). Unchanged.
 */

import type { Middleware } from '../types';

/**
 * Resolves the current bearer token, or `null` when the request should go
 * out unauthenticated.
 */
export type TokenProvider = () => Promise<string | null>;

/**
 * Create an auth middleware that injects a Bearer token from `tokenProvider`.
 *
 * The provider is called on **every** request so that expiring tokens
 * (Cognito access tokens, OIDC access tokens) are always fresh.
 */
export const createAuthMiddleware = (tokenProvider: TokenProvider): Middleware => {
  return async (ctx, next) => {
    const token = await tokenProvider();
    if (token) {
      ctx.config.headers = {
        ...ctx.config.headers,
        Authorization: `Bearer ${token}`,
      };
    }
    return next();
  };
};
```

### 3.5 `middlewares/trace.ts`

Provenance: MonoBlocks `frontend/src/http/middlewares/trace.ts` (tracked, 62 lines). Unchanged. Drop this file if your backend does not consume B3 headers.

```ts
/**
 * B3 trace middleware.
 *
 * Generates Zipkin B3 propagation headers (`X-B3-TraceId`, `X-B3-SpanId`)
 * per request. If a `TraceProvider` is supplied its trace ID is used;
 * otherwise a fresh 32-hex trace ID is generated per request.
 *
 * Trace and span IDs are written to `res.meta` so downstream code can
 * correlate logs with the request.
 *
 * Porting provenance: mono-blocks `frontend/src/http/middlewares/trace.ts`
 * (tracked). Unchanged.
 */

import type { Middleware } from '../types';

export type TraceProvider = () => Promise<string | null>;

/**
 * Generate `length` hex characters using `crypto.getRandomValues`.
 * Falls back to `Math.random` when the Web Crypto API is unavailable
 * (e.g. older test environments).
 */
export const randomHex = (length: number): string => {
  const bytes = Math.ceil(length / 2);
  try {
    const buffer = new Uint8Array(bytes);
    crypto.getRandomValues(buffer);
    return Array.from(buffer)
      .map((b) => b.toString(16).padStart(2, '0'))
      .join('')
      .slice(0, length);
  } catch {
    // Fallback for environments without crypto.getRandomValues.
    let hex = '';
    for (let i = 0; i < length; i++) {
      hex += Math.floor(Math.random() * 16).toString(16);
    }
    return hex;
  }
};

/**
 * Create a B3 trace middleware.
 *
 * @param traceProvider Optional provider for a trace ID. When it returns
 *   a non-null string that value is used as the trace ID; otherwise a new
 *   one is generated.
 */
export const createTraceMiddleware = (traceProvider?: TraceProvider): Middleware => {
  return async (ctx, next) => {
    const providerTraceId = traceProvider ? await traceProvider() : null;
    const traceId = providerTraceId ?? randomHex(32);
    const spanId = randomHex(16);
    ctx.config.headers = {
      ...ctx.config.headers,
      'X-B3-TraceId': traceId,
      'X-B3-SpanId': spanId,
    };
    const res = await next();
    res.meta.traceId = traceId;
    res.meta.spanId = spanId;
    return res;
  };
};
```

### 3.6 `middlewares/retry.ts`

Provenance: MonoBlocks `frontend_old/src/http/middlewares/retry.ts` lines 46-113 (the back-off and the loop). The retryable classification is extended to the canonical model: 408 and 429 retryable, 3xx not.

```ts
/**
 * Retry middleware — retries requests on transient failures.
 *
 * Retries on:
 * - **5xx** server errors (`HttpError` with status >= 500)
 * - **408 Request Timeout** and **429 Too Many Requests** — the two 4xx
 *   codes that describe a transient server-side condition
 * - **NetworkError** (no response received: DNS failure, connection reset,
 *   timeout without a response)
 *
 * Does **not** retry on:
 * - every other 4xx (including 401, 403, 404, 409, 422) — the request is
 *   wrong, replaying it changes nothing
 * - 3xx (`RedirectError`) — not a success, and replaying it would just
 *   follow the same redirect again
 * - `AbortError` (user-initiated cancellation)
 * - any non-`ApiError` throw
 *
 * Uses exponential back-off with full jitter to avoid a thundering herd
 * across concurrent clients:
 *   sleep = random(0, baseDelay × 2^attempt)
 *
 * Configuration is read from `ctx.meta` so callers can override the
 * defaults per request:
 * - `ctx.meta.maxRetries`  — maximum retry attempts (default: 3)
 * - `ctx.meta.retryDelayMs` — base delay in ms (default: 1000)
 *
 * After all retries are exhausted the last error is re-thrown. On success,
 * `res.meta.retryCount` reports how many retries were used.
 *
 * Porting provenance: mono-blocks `frontend_old/src/http/middlewares/retry.ts`
 * (lines 46-113). The retryable classification follows ADR-004.
 */

import { HttpError, NetworkError, RedirectError } from '../types';

import type { Middleware } from '../types';

/** Default maximum retry attempts. */
const DEFAULT_MAX_RETRIES = 3;

/** Default base delay between retries (ms). */
const DEFAULT_RETRY_DELAY_MS = 1000;

/**
 * Computes the delay for a given retry attempt using exponential back-off
 * with full jitter.
 *
 * Formula: `random(0, baseDelay × 2^attempt)`
 */
const backoffDelay = (attempt: number, baseDelay: number): number => {
  const ceiling = baseDelay * Math.pow(2, attempt);
  return Math.floor(Math.random() * ceiling);
};

/**
 * Sleep for the given number of milliseconds.
 */
const sleep = (ms: number): Promise<void> => new Promise((r) => setTimeout(r, ms));

/**
 * Type guard that checks whether an error is retryable.
 *
 * Retryable: an `HttpError` with status >= 500, status 408 or status 429;
 * or a `NetworkError`. A `RedirectError` is never retryable.
 */
const isRetryable = (error: unknown): error is HttpError | NetworkError => {
  if (error instanceof RedirectError) return false;
  if (error instanceof HttpError) {
    return error.status >= 500 || error.status === 408 || error.status === 429;
  }
  return error instanceof NetworkError;
};

/**
 * Creates a retry middleware with configurable defaults.
 *
 * @returns A {@link Middleware} that retries 5xx, 408, 429 and network
 *   errors with exponential back-off and full jitter.
 */
export const createRetryMiddleware = (): Middleware => {
  const retry: Middleware = async (ctx, next) => {
    const maxRetries: number = (ctx.meta.maxRetries as number | undefined) ?? DEFAULT_MAX_RETRIES;
    const baseDelay: number =
      (ctx.meta.retryDelayMs as number | undefined) ?? DEFAULT_RETRY_DELAY_MS;

    let lastError: unknown;
    let attempt = 0;

    while (attempt <= maxRetries) {
      try {
        const res = await next();
        res.meta.retryCount = attempt > 0 ? attempt : undefined;
        return res;
      } catch (error) {
        lastError = error;

        if (!isRetryable(error) || attempt >= maxRetries) {
          throw error;
        }

        const delay = backoffDelay(attempt, baseDelay);
        await sleep(delay);
        attempt++;
      }
    }

    // Should be unreachable, but TypeScript needs it.
    throw lastError;
  };

  return retry;
};
```

### 3.7 `middlewares/headers.ts`

Provenance: MonoBlocks `frontend/src/http/middlewares/headers.ts` (tracked, 31 lines). Unchanged.

```ts
/**
 * Headers middleware.
 *
 * Extracts named response headers into `res.meta.headers` so downstream
 * code can read them without depending on the transport layer.
 *
 * Header names are matched case-insensitively and stored lowercased.
 *
 * Porting provenance: mono-blocks `frontend/src/http/middlewares/headers.ts`
 * (tracked). Unchanged.
 */

import type { Middleware } from '../types';

/**
 * Create a middleware that extracts the specified response headers
 * into `res.meta.headers`.
 *
 * @param headerNames Header names to extract (case-insensitive).
 */
export const createHeadersMiddleware = (headerNames: readonly string[]): Middleware => {
  const lowerNames = headerNames.map((n) => n.toLowerCase());
  return async (_ctx, next) => {
    const res = await next();
    const extracted: Record<string, string> = {};
    for (const name of lowerNames) {
      if (Object.hasOwn(res.headers, name)) {
        extracted[name] = res.headers[name];
      }
    }
    res.meta.headers = extracted;
    return res;
  };
};
```

### 3.8 `middlewares/index.ts`

Provenance: MonoBlocks `frontend/src/http/middlewares/index.ts` (tracked, 12 lines), minus the `offline` and `cache` exports. The `cache` middleware is a no-op placeholder in MonoBlocks — do not port an empty stub. Add the `offline` export if you take the optional queue in [5.](#5-optional-offline-pwa-queue).

```ts
/**
 * Middlewares barrel.
 *
 * Re-exports the middleware factory functions and provider types.
 *
 * Porting provenance: mono-blocks `frontend/src/http/middlewares/index.ts`
 * (tracked), minus the placeholder `offline` and `cache` exports.
 */

export { createAuthMiddleware, type TokenProvider } from './auth';
export { createTraceMiddleware, type TraceProvider, randomHex } from './trace';
export { createRetryMiddleware } from './retry';
export { createHeadersMiddleware } from './headers';
```

### 3.9 `api-client.ts`

Provenance: MonoBlocks `frontend_old/src/http/api-client.ts` lines 87-157 (the stable default instance and the `setDefaultTokenProvider` seam). The tracked `frontend/src/http/api-client.ts` line 92 rebuilds the whole pipeline on every request and is not the pattern to copy.

```ts
/**
 * ApiClient — configured middleware pipeline for one backend.
 *
 * `createApiClient(config)` composes the standard middleware stack
 * (auth → trace → retry → headers → transport) and returns a `request()`
 * function that is the single entry point for all HTTP calls to that
 * backend.
 *
 * A default instance is exported for the primary backend. A second backend
 * gets its own `createApiClient()` call with a different `baseURL`.
 *
 * Porting provenance: mono-blocks `frontend_old/src/http/api-client.ts`
 * (lines 87-157). The tracked `frontend/src/http/api-client.ts` recreates
 * the pipeline on every call — that is not the pattern to copy.
 */

import { compose } from './compose';
import { createAuthMiddleware } from './middlewares/auth';
import { createHeadersMiddleware } from './middlewares/headers';
import { createRetryMiddleware } from './middlewares/retry';
import { createTraceMiddleware } from './middlewares/trace';
import { transport } from './transport';

import type { TokenProvider } from './middlewares/auth';
import type { TraceProvider } from './middlewares/trace';
import type { Middleware, RequestContext, ResponseContext, Transport } from './types';

import { API_BASE_URL } from './config';

// ── Configuration ────────────────────────────────────────────────────────────

/**
 * Configuration for creating an ApiClient instance.
 */
export interface ApiClientConfig {
  /** Base URL for the API backend (e.g. `http://localhost:8080`). */
  baseURL: string;
  /** Callback that resolves the current bearer token. */
  tokenProvider: TokenProvider;
  /** Optional callback that provides an existing trace ID. */
  traceProvider?: TraceProvider;
  /** Response header names to extract into `res.meta.headers`. */
  extractHeaders?: readonly string[];
  /** Additional middlewares inserted **before** the standard stack. */
  middlewares?: readonly Middleware[];
}

// ── Factory ──────────────────────────────────────────────────────────────────

/**
 * Creates an ApiClient for a specific backend.
 *
 * Builds the standard middleware stack in execution order:
 * 1. `auth`   — injects the `Authorization: Bearer` header
 * 2. `trace`  — injects `X-B3-TraceId` / `X-B3-SpanId` headers
 * 3. `retry`  — retries 5xx, 408, 429 and network errors with back-off
 * 4. `headers` — extracts named response headers into `res.meta.headers`
 * 5. `transport` — performs the actual HTTP request via axios
 *
 * Additional middlewares from `config.middlewares` are prepended before the
 * auth middleware, so they run first on the request path and last on the
 * response path.
 *
 * @param config - Client configuration.
 * @returns A typed `request()` function.
 */
export const createApiClient = (config: ApiClientConfig): Transport => {
  const auth = createAuthMiddleware(config.tokenProvider);
  const trace = createTraceMiddleware(config.traceProvider);
  const retry = createRetryMiddleware();
  const parseHeaders = createHeadersMiddleware(config.extractHeaders ?? []);

  const standardStack: Middleware[] = [auth, trace, retry, parseHeaders];

  const allMiddlewares = [...(config.middlewares ?? []), ...standardStack];

  const pipeline = compose(allMiddlewares, transport);

  // Wrap to inject baseURL from config into every request context.
  const client: Transport = async (ctx: RequestContext): Promise<ResponseContext> => {
    const ctxWithBase: RequestContext = {
      ...ctx,
      config: {
        ...ctx.config,
        baseURL: ctx.config.baseURL ?? config.baseURL,
      },
    };

    return pipeline(ctxWithBase);
  };

  return client;
};

// ── Default instance ─────────────────────────────────────────────────────────

/**
 * Placeholder token provider used before auth is initialised.
 *
 * Returns `null` (unauthenticated) — the real provider is set through
 * `setDefaultTokenProvider()` once the auth library is ready.
 */
let defaultTokenProvider: TokenProvider = () => Promise.resolve(null);

/**
 * Replaces the default instance's token provider.
 *
 * Call this once during app initialisation, after the auth library has been
 * configured. For a Cognito target that means after `Amplify.configure()`.
 */
export const setDefaultTokenProvider = (provider: TokenProvider): void => {
  defaultTokenProvider = provider;
};

/**
 * Default ApiClient for the primary backend.
 *
 * The token provider is read through a closure, so the provider that
 * `setDefaultTokenProvider()` installs later is the one that runs. The
 * pipeline itself is built once and reused for the app's lifetime.
 */
export const defaultClient: Transport = createApiClient({
  baseURL: API_BASE_URL,
  tokenProvider: () => defaultTokenProvider(),
  extractHeaders: ['X-RateLimit-Limit', 'X-RateLimit-Remaining'],
});

/**
 * Convenience: sends a request through the default ApiClient.
 */
export const request = defaultClient;
```

### 3.10 `resource.ts`

Provenance: MonoBlocks `frontend/src/http/resource.ts` (tracked, 88 lines) — the helper shape and the data-returning contract. Two deliberate divergences: the non-2xx handling follows ADR-004 instead of relying on a resolved error response, and the header merge no longer drops the `Content-Type` default.

```ts
/**
 * Resource — typed CRUD wrapper around a Transport.
 *
 * Generic base for API resources. Each resource owns a `basePath` (e.g.
 * `/api/customers`) and a `transport` function. Subclasses add domain methods
 * that call the protected `get`, `post`, `patch`, `del` helpers.
 *
 * The helpers return the DESERIALISED BODY, not the whole ResponseContext.
 * A 204 No-Content response resolves to `undefined` for `patch` / `del`.
 *
 * Porting provenance: mono-blocks `frontend/src/http/resource.ts` (tracked).
 * Divergences: the non-2xx path no longer depends on the transport
 * resolving an error status, and the `Content-Type` default survives a
 * caller-supplied `config.headers`.
 */

import { classifyStatus, toPipelineError } from './transport';

import type { RequestConfig, RequestContext, Transport } from './types';

export class Resource<T = unknown> {
  readonly basePath: string;
  readonly transport: Transport;

  constructor(basePath: string, transport: Transport) {
    this.basePath = basePath;
    this.transport = transport;
  }

  // ─── Helpers ──────────────────────────────────────────────────────────────

  /** Fetch a representation. Public so resources can expose a typed `get(id)`. */
  async get<R = T>(path = '', config?: Partial<RequestConfig>): Promise<R> {
    return this.request<R>('GET', path, config);
  }

  protected async post<R = T>(
    path = '',
    data?: unknown,
    config?: Partial<RequestConfig>,
  ): Promise<R> {
    return this.request<R>('POST', path, { ...config, data });
  }

  protected async patch<R = T>(
    path = '',
    data?: unknown,
    config?: Partial<RequestConfig>,
  ): Promise<R | undefined> {
    const res = await this.request<R>('PATCH', path, { ...config, data });
    // 204 No Content → undefined.
    if ((res as unknown) === undefined || (res as unknown) === null) return undefined;
    return res;
  }

  protected async del<R = T>(path = '', config?: Partial<RequestConfig>): Promise<R | undefined> {
    const res = await this.request<R>('DELETE', path, config);
    if ((res as unknown) === undefined || (res as unknown) === null) return undefined;
    return res;
  }

  // ─── Core request ─────────────────────────────────────────────────────────

  protected async request<R = T>(
    method: RequestConfig['method'],
    path: string,
    config?: Partial<RequestConfig>,
  ): Promise<R> {
    const url = path ? `${this.basePath}/${path}` : this.basePath;

    const fullConfig: RequestConfig = {
      ...config,
      url,
      method,
      headers: {
        'Content-Type': 'application/json',
        ...config?.headers,
      },
    };

    const ctx: RequestContext = {
      config: fullConfig,
      meta: {},
    };

    // The canonical transport REJECTS every non-2xx status, so a resolved
    // response is a 2xx by construction. A custom transport (a mock, a
    // non-axios adapter) may still resolve a non-2xx; convert it to the
    // same typed error so callers never branch on transport type.
    const res = await this.transport(ctx);
    if (classifyStatus(res.status) !== 'success') {
      throw toPipelineError(res.status, res.statusText, fullConfig.url, res.data);
    }
    return res.data as R;
  }
}
```

### 3.11 `config.ts`

Provenance: MonoBlocks reads `VITE_API_URL` from `src/env.ts`, a Zod-validated environment schema. The port keeps the single value and drops the schema.

```ts
/**
 * HTTP layer configuration.
 *
 * This is the only file in the port that knows where the backend lives.
 * Replace the body of `API_BASE_URL` with the target project's own
 * configuration source, or delete this file and import from an existing
 * config module instead.
 */

/**
 * Base URL of the primary backend.
 *
 * Vite build-time env:
 *   export const API_BASE_URL = import.meta.env.VITE_API_URL ?? '';
 *
 * Runtime config object served next to the app:
 *   export const API_BASE_URL = window.config?.VITE_API_URL ?? '';
 */
export const API_BASE_URL: string = 'http://localhost:8080';
```

### 3.12 `index.ts` (optional)

Provenance: MonoBlocks `frontend/src/http/index.ts` (tracked). The `offline` and `cache` exports are omitted — add `offline` back if you take the optional queue.

```ts
/**
 * HTTP pipeline barrel.
 *
 * Re-exports the public API of the HTTP middleware pipeline.
 */

// Core types and error hierarchy.
export type {
  HttpMethod,
  RequestConfig,
  RequestContext,
  ResponseContext,
  Middleware,
  Transport,
} from './types';
export { ApiError, HttpError, RedirectError, NetworkError, AbortError } from './types';

// Compose.
export { compose } from './compose';

// Transport (axios boundary).
export { transport, classifyStatus, toPipelineError } from './transport';

// API client.
export {
  createApiClient,
  defaultClient,
  request,
  setDefaultTokenProvider,
  type ApiClientConfig,
} from './api-client';

// Middlewares.
export {
  createAuthMiddleware,
  type TokenProvider,
  createTraceMiddleware,
  type TraceProvider,
  randomHex,
  createRetryMiddleware,
  createHeadersMiddleware,
} from './middlewares';
```

---

## 4. Cognito and Amplify v6 authentication

This is the part of the port with no MonoBlocks equivalent, because the tracked MonoBlocks frontend has no auth wiring at all — the token provider stays unset because the backend is fully open. The seam is the same in both MonoBlocks generations, and it is deliberately narrow: one callback, one type.

### 4.1 The `TokenProvider` contract

```ts
export type TokenProvider = () => Promise<string | null>;
```

Three rules:

- **The provider is awaited on every request.** The `auth` middleware calls it before `next()`, so an expiring token is always fresh. There is no cached-token path to get wrong.
- **A non-empty string becomes `Authorization: Bearer <string>`.**
- **`null` (or an empty string) omits the header entirely.** The request goes out unauthenticated. This is what lets the same client call public endpoints.

The pipeline never inspects the token. It does not decode it, does not check its expiry, and does not know which identity provider minted it. Cognito, Keycloak, a cookie session, and a static dev token all fit the same seam.

### 4.2 Where the provider plugs in

Two entry points.

**A dedicated client** — use this when the app talks to one backend:

```ts
import { createApiClient } from '@/http/api-client';
import { cognitoAccessTokenProvider } from '@/auth/cognito-token-provider';
import { API_BASE_URL } from '@/http/config';

export const apiClient = createApiClient({
  baseURL: API_BASE_URL,
  tokenProvider: cognitoAccessTokenProvider,
});
```

**The default client** — use this when the app relies on the shared `request` export:

```ts
import { setDefaultTokenProvider } from '@/http/api-client';
import { cognitoAccessTokenProvider } from '@/auth/cognito-token-provider';

setDefaultTokenProvider(cognitoAccessTokenProvider);
```

Call `setDefaultTokenProvider()` **after** `Amplify.configure()` has run. Before configuration, `fetchAuthSession()` resolves with an empty session, so the provider returns `null` and every request goes out unauthenticated.

### 4.3 Recipe A — ID token

Use the ID token when the API validates the token's `token_use: 'id'` claim: a Cognito user pool acting as an OIDC provider (`OPENID_CONNECT` authorization type), or a resource server that expects the user pool as the audience.

```ts
// src/auth/cognito-token-provider.ts
import { fetchAuthSession } from 'aws-amplify/auth';

import type { TokenProvider } from '@/http/middlewares/auth';

/**
 * ID-token provider.
 *
 * Use this when the API is fronted by a Cognito user pool configured as an
 * OIDC provider (`OPENID_CONNECT`), or when the backend validates the
 * token's `token_use: 'id'` claim.
 *
 * The ID token's audience is the **user pool id** (`us-east-1_xxxxxxxxx`).
 */
export const cognitoIdTokenProvider: TokenProvider = async (): Promise<string | null> => {
  try {
    const session = await fetchAuthSession();
    // `idToken` is optional in the Amplify type, and `fetchAuthSession()`
    // resolves with an empty session before `Amplify.configure()` has run.
    return session.tokens?.idToken?.toString() ?? null;
  } catch {
    // No signed-in user, or the refresh failed. The pipeline treats `null`
    // as "send the request unauthenticated".
    return null;
  }
};
```

### 4.4 Recipe B — access token

Use the access token when the API is behind an API Gateway JWT authorizer backed by a Cognito user pool (the default `COGNITO_USER_POOLS` type), or when a resource server validates the token's `token_use: 'access'` claim.

```ts
// src/auth/cognito-token-provider.ts
import { fetchAuthSession } from 'aws-amplify/auth';

import type { TokenProvider } from '@/http/middlewares/auth';

/**
 * Access-token provider.
 *
 * The default choice for API Gateway JWT authorizers backed by a Cognito
 * user pool. The access token's audience is the **app client id**.
 */
export const cognitoAccessTokenProvider: TokenProvider = async (): Promise<string | null> => {
  try {
    const session = await fetchAuthSession();
    return session.tokens?.accessToken?.toString() ?? null;
  } catch {
    return null;
  }
};
```

**On `.toString()`.** Amplify's `JWT` interface exposes a decoded `payload` and a `toString()` method that returns the raw `header.payload.signature` string. Use `toString()` and nothing else. Do not `JSON.stringify()` the token — that produces the decoded payload, not the credential — and do not concatenate `token.payload` by hand.

### 4.5 Which token does my API want?

| Your API's authorizer or validator | Send | Provider to use |
|--------------------------------------|------|-----------------|
| API Gateway HTTP/REST, JWT authorizer, Cognito user pool (`COGNITO_USER_POOLS`, the default) | access token | `cognitoAccessTokenProvider` |
| API Gateway, Cognito user pool treated as an OIDC provider (`OPENID_CONNECT`) | id token | `cognitoIdTokenProvider` |
| API Gateway, IAM / SigV4 authorization | no bearer token — the request must be SigV4-signed | do not use this pipeline; use Amplify's API category |
| Resource server validating `token_use: 'access'` with `aud` = app client id | access token | `cognitoAccessTokenProvider` |
| Resource server validating `token_use: 'id'` with `aud` = user pool id | id token | `cognitoIdTokenProvider` |
| A first-party backend with its own session, no Cognito | n/a | supply your own `TokenProvider` |
| A backend that accepts either token (issuer-only validation) | either | try the access token first |

### 4.6 How to verify which token your backend expects

Do this once, in the browser console, before wiring the provider.

**1. Decode both payloads and read the claims.**

```ts
const decodeJwt = (jwt: string): Record<string, unknown> => {
  const base64 = jwt.split('.')[1].replace(/-/g, '+').replace(/_/g, '/');
  const padded = base64.padEnd(base64.length + ((4 - (base64.length % 4)) % 4), '=');
  return JSON.parse(atob(padded)) as Record<string, unknown>;
};

const session = await fetchAuthSession();
console.log('id    ', decodeJwt(session.tokens?.idToken?.toString() ?? ''));
console.log('access', decodeJwt(session.tokens?.accessToken?.toString() ?? ''));
```

**2. Compare `token_use` and `aud`.**

| Claim | ID token | Access token |
|-------|----------|--------------|
| `token_use` | `id` | `access` |
| `aud` | the user pool id (`us-east-1_xxxxxxxxx`) | the app client id (26-character alphanumeric) |
| `cognito:groups` | present | present |

**3. Read the API's configuration.** A Cognito user pool authorizer on an API Gateway route is `COGNITO_USER_POOLS` by default, which means the access token. The OIDC option is `OPENID_CONNECT`, which means the ID token.

**4. Probe the API.** Send the access token. A 401 means the API wanted the ID token, or wanted a different audience — send the other one and try again. A 403 with a valid token usually means the token type was right and the caller's groups or scopes were not.

**5. Check the backend's audience validation.** A resource server that validates only the issuer accepts either token. One that also validates the audience accepts only the token whose `aud` matches, and the two tokens have different audiences.

### 4.7 Handling a 401

The transport announces a 401 with a `globalThis.dispatchEvent(new CustomEvent('auth:unauthorized'))` — in a browser that is `window` — and throws an `HttpError`. It does not know what a Cognito session is.

```ts
// src/auth/unauthorized-handler.ts
import { signInWithRedirect, signOut } from 'aws-amplify/auth';

/**
 * React to a 401 from the API.
 *
 * Cognito renews an expired ACCESS token silently: `fetchAuthSession()`
 * refreshes the session whenever the tokens have expired and a valid
 * refresh token is present. A 401 therefore means the token was rejected
 * for a reason a refresh cannot fix — the wrong token type, the wrong
 * audience, a revoked user — not a plain expiry.
 *
 * The ID token rides the same session, so a refresh renews it too. It is
 * still the token that most often needs a real re-sign-in: the backend
 * that validates it usually cares about claims (email, groups, `auth_time`)
 * that a refresh does not restore, and an ID token minted for the wrong
 * audience stays wrong after a refresh.
 *
 * Sign out first. A stale Cognito session keeps the refresh token alive,
 * and the next `fetchAuthSession()` would hand the same rejected token
 * straight back to the API.
 */
export const handleUnauthorized = async (): Promise<void> => {
  await signOut();
  await signInWithRedirect();
};
```

Wire it next to the Amplify configuration:

```ts
// src/main.tsx (or your app bootstrap)
import { Amplify } from 'aws-amplify';
import { Hub } from 'aws-amplify/utils';

import { setDefaultTokenProvider } from '@/http/api-client';
import { cognitoAccessTokenProvider } from '@/auth/cognito-token-provider';
import { handleUnauthorized } from '@/auth/unauthorized-handler';

Amplify.configure({
  Auth: {
    Cognito: {
      userPoolId: 'us-east-1_xxxxxxxxx',
      userPoolClientId: 'xxxxxxxxxxxxxxxxxxxxxxxxxx',
      loginWith: { email: true },
    },
  },
});

setDefaultTokenProvider(cognitoAccessTokenProvider);

// The transport announces a 401; the auth layer owns the reaction.
globalThis.addEventListener('auth:unauthorized', () => {
  void handleUnauthorized();
});

// Keep the app in step with sign-ins and sign-outs that happen elsewhere
// (an <Authenticator> component, a sign-out button).
Hub.listen('auth', ({ payload }) => {
  if (payload.event === 'signedIn' || payload.event === 'signedOut') {
    // Clear your caches, reset your router, and so on.
  }
});
```

Two variations on the same shape:

- **Hosted UI.** `signInWithRedirect()` sends the user to the Cognito hosted domain and back. Use it when the user pool client has a `domain` and `oauth.redirectSignIn` configured.
- **Amplify UI.** If the app renders the `<Authenticator>` component from `@aws-amplify/ui-react`, do not redirect on a 401. Set a React state flag that swaps the tree for the `<Authenticator>`, and let the component own the sign-in UI.

If a 401 turns out to be a plain expiry on a backend that only accepts the access token, `fetchAuthSession()` already refreshed the token before the request went out, so the request carried a fresh one. Reaching the API with an expired token is a sign of a different problem.

### 4.8 Do not attach the Authorization header twice

Amplify's own API helpers — `get`, `post`, `put`, `del` from `aws-amplify/api` — attach the `Authorization` header themselves. If you also run those calls through this pipeline's `auth` middleware, the request carries two `Authorization` headers, or one header with `Bearer Bearer <token>`, and the API rejects it with a 401 or a 403 that looks like a bad token.

The rule is simple: **the `auth` middleware is the only place in the port that sets `Authorization`.**

- If the backend is a Cognito-protected REST API behind API Gateway, use this pipeline with axios and let the middleware own the header. Do not call Amplify's API category for that backend.
- If the backend needs SigV4-signed requests (an IAM authorizer, S3, DynamoDB), do not use this pipeline. Use Amplify's API category, which signs the request for you.
- Do not install Amplify's legacy axios interceptor, or any `addAuthListener` that mutates your own axios instance, alongside this pipeline.

### 4.9 RBAC claim swap

MonoBlocks reads application roles from Keycloak. Cognito puts the equivalent claim in a different place, under a different name. The seam stays the same: one function normalises the claim, and nothing else in the app touches the raw token.

| | MonoBlocks (Keycloak) | Cognito (Amplify v6) |
|---|---|---|
| Claim path | `profile.realm_access.roles` | `token.payload['cognito:groups']` |
| Where it lives | the decoded OIDC profile | the JWT payload — present in **both** the access token and the ID token |
| Normaliser | `extractRoles(profile)` | `extractGroups()` below |

```ts
// src/auth/groups.ts
import { fetchAuthSession } from 'aws-amplify/auth';

/** Application groups defined in the Cognito user pool. */
export const GROUPS = ['ADMIN', 'VIEWER', 'AUDITOR', 'SUBMITTER'] as const;

/** A single application group. */
export type AppGroup = (typeof GROUPS)[number];

const GROUP_SET: ReadonlySet<string> = new Set(GROUPS);

/** Narrows a string to a known {@link AppGroup}. */
const isAppGroup = (value: unknown): value is AppGroup =>
  typeof value === 'string' && GROUP_SET.has(value);

/**
 * Extract the application groups from the current session.
 *
 * Cognito puts `cognito:groups` in both the access token and the ID token.
 * This reads the access token; switch to `idToken` if the pool issues
 * groups only in the ID token.
 *
 * This is the single seam between the identity provider's token shape and
 * the rest of the application: route guards, navigation, and UI all consume
 * the normalised group list and never touch the raw claim.
 */
export const extractGroups = async (): Promise<readonly AppGroup[]> => {
  try {
    const session = await fetchAuthSession();
    const raw = session.tokens?.accessToken?.payload?.['cognito:groups'];
    if (!Array.isArray(raw)) return [];
    return raw.filter(isAppGroup);
  } catch {
    return [];
  }
};

/**
 * Checks whether a group list contains at least one of the required groups.
 *
 * @param groups - The user's groups.
 * @param required - One or more groups; any match grants access.
 */
export const hasGroup = (
  groups: readonly AppGroup[],
  required: readonly [AppGroup, ...AppGroup[]],
): boolean => required.some((group) => groups.includes(group));
```

The MonoBlocks equivalent is `frontend_old/src/auth/roles.ts`. Its header comment already says a Cognito deployment swaps the claim path without changing any caller. The swap is confined to `extractGroups()`.

---

## 5. Optional: offline PWA queue

**This section is optional.** Port it only if the target app must accept mutations while the device is offline. The HTTP layer works without it.

### 5.1 File list

| File | Role |
|------|------|
| `src/offline/onlineStore.ts` | Connectivity flag, driven by `navigator.onLine` and the window `online`/`offline` events |
| `src/offline/queueStore.ts` | The pending-mutation queue — IndexedDB with an in-memory mirror, plus an in-memory store for tests |
| `src/offline/replay.ts` | Ordered drain of the queue when connectivity returns |
| `src/offline/registerServiceWorker.ts` | One-line service worker registration for the app shell |
| `src/http/middlewares/offline.ts` | The short-circuit middleware that captures mutating requests |

### 5.2 The contract

- **The middleware sits at the front of the stack**, before `auth`. A request that cannot leave the tab should not spend a token fetch on it.
- **Online → pure pass-through.** Zero overhead.
- **Offline + a mutating method** (`POST`, `PUT`, `PATCH`, `DELETE`) → the request is captured into the queue and the pipeline short-circuits with a synthetic `202 Accepted` and a body of `{ queued: true, id }`. The caller sees a success, the Outbox UI shows the item, and the replay sender delivers it on reconnect.
- **Offline + a safe method** (`GET`, `HEAD`, `OPTIONS`) → passed through. A read has no meaningful offline answer, so the normal error path should surface it.
- **The `Authorization` header is deliberately not captured.** The token is re-minted at replay time from the live token provider, so a queued request never carries a stale — or any — credential in IndexedDB.
- **Replay uses plain `fetch`, not the pipeline.** Replaying through the offline middleware on a still-dead network would re-enqueue the same request forever.
- **Replay drains in capture order and stops at the first failure.** Later items may depend on earlier ones, and the next reconnect retries them.
- **The queue is auth-agnostic.** It takes a `TokenProvider`, so it works with Cognito, Keycloak, a cookie session, or no auth at all.

### 5.3 Source

```ts
// src/offline/queueStore.ts
import type { HttpMethod } from '../http/types';

/**
 * A mutating request captured while offline. The fields mirror the
 * {@link RequestConfig} subset the replay sender needs — never headers
 * (the Authorization header is re-minted at replay time from the live
 * token provider).
 */
export interface QueueItem {
  readonly id: string;
  readonly url: string;
  readonly baseURL?: string;
  readonly method: HttpMethod;
  readonly params?: Record<string, unknown>;
  readonly data?: unknown;
  /** `Date.now()` at capture time — display only. */
  readonly queuedAt: number;
}

export interface QueueSnapshot {
  readonly items: readonly QueueItem[];
}

/**
 * External-store surface consumed by the middleware, the replay, and the
 * Outbox UI. Members are declared as function-typed properties (not method
 * shorthands) so consumers can pass `store.subscribe` / `store.getSnapshot`
 * detached without a `this`-binding hazard.
 */
export interface QueueStore {
  getSnapshot: () => QueueSnapshot;
  subscribe: (listener: () => void) => () => void;
  add: (item: QueueItem) => Promise<void>;
  remove: (id: string) => Promise<void>;
}

/**
 * In-memory core shared by both stores: a mutable list, a cached snapshot
 * (stable identity between changes — required by `useSyncExternalStore`),
 * and listener fan-out.
 */
const createMemoryCore = () => {
  let items: QueueItem[] = [];
  let snapshot: QueueSnapshot = { items };
  const listeners = new Set<() => void>();

  const emit = (): void => {
    snapshot = { items: [...items] };
    for (const listener of listeners) listener();
  };

  return {
    getSnapshot: (): QueueSnapshot => snapshot,
    subscribe: (listener: () => void): (() => void) => {
      listeners.add(listener);
      return () => {
        listeners.delete(listener);
      };
    },
    addSync: (item: QueueItem): void => {
      items.push(item);
      emit();
    },
    removeSync: (id: string): void => {
      items = items.filter((item) => item.id !== id);
      emit();
    },
    replaceSync: (next: readonly QueueItem[]): void => {
      items = [...next];
      emit();
    },
  };
};

type MemoryCore = ReturnType<typeof createMemoryCore>;

/** In-memory store — used by tests and as the fallback when IndexedDB is absent. */
export const createMemoryQueueStore = (): QueueStore => {
  const core = createMemoryCore();
  return {
    getSnapshot: core.getSnapshot,
    subscribe: core.subscribe,
    add: (item) => {
      core.addSync(item);
      return Promise.resolve();
    },
    remove: (id) => {
      core.removeSync(id);
      return Promise.resolve();
    },
  };
};

const DB_NAME = 'your-app-offline';
const STORE_NAME = 'pending-requests';

const openDb = (dbName: string): Promise<IDBDatabase> =>
  new Promise((resolve, reject) => {
    const request = indexedDB.open(dbName, 1);
    request.onupgradeneeded = () => {
      if (!request.result.objectStoreNames.contains(STORE_NAME)) {
        request.result.createObjectStore(STORE_NAME, { keyPath: 'id' });
      }
    };
    request.onsuccess = () => {
      resolve(request.result);
    };
    request.onerror = () => {
      reject(request.error ?? new Error(`IndexedDB open failed for ${dbName}`));
    };
  });

const idbRequest = <T>(
  db: IDBDatabase,
  mode: IDBTransactionMode,
  run: (store: IDBObjectStore) => IDBRequest<T>,
): Promise<T> =>
  new Promise((resolve, reject) => {
    const tx = db.transaction(STORE_NAME, mode);
    const request = run(tx.objectStore(STORE_NAME));
    request.onsuccess = () => {
      resolve(request.result);
    };
    request.onerror = () => {
      reject(request.error ?? new Error(`IndexedDB ${mode} request failed`));
    };
  });

/**
 * IndexedDB-backed store with a live in-memory mirror: hydrates on open,
 * write-throughs on add/remove. If the database is unavailable the mirror
 * still works — offline capture never fails because persistence failed.
 */
export const createIdbQueueStore = (dbName = DB_NAME): QueueStore => {
  const core: MemoryCore = createMemoryCore();
  let dbPromise: Promise<IDBDatabase> | undefined;
  /* Any local mutation before hydration wins: replaceSync would clobber it,
     so hydrate is skipped once the mirror has diverged from empty. */
  let mutatedBeforeHydrate = false;
  const db = (): Promise<IDBDatabase> => {
    dbPromise ??= openDb(dbName);
    return dbPromise;
  };

  void db()
    .then((handle) =>
      idbRequest<QueueItem[]>(
        handle,
        'readonly',
        (store) => store.getAll() as IDBRequest<QueueItem[]>,
      ),
    )
    .then((items) => {
      if (!mutatedBeforeHydrate) core.replaceSync(items);
    })
    .catch(() => undefined);

  return {
    getSnapshot: core.getSnapshot,
    subscribe: core.subscribe,
    add: async (item) => {
      mutatedBeforeHydrate = true;
      core.addSync(item);
      try {
        await idbRequest(await db(), 'readwrite', (store) => store.put(item));
      } catch {
        /* Mirror stays authoritative for this tab; persistence retried on
           the next write. Capture must never reject. */
      }
    },
    remove: async (id) => {
      mutatedBeforeHydrate = true;
      core.removeSync(id);
      try {
        await idbRequest(await db(), 'readwrite', (store) => store.delete(id));
      } catch {
        /* same contract as add */
      }
    },
  };
};

/** The app's queue store: IndexedDB where available, memory otherwise (tests/jsdom). */
export const defaultQueueStore: QueueStore =
  typeof indexedDB !== 'undefined' ? createIdbQueueStore() : createMemoryQueueStore();
```

```ts
// src/offline/onlineStore.ts
import { useSyncExternalStore } from 'react';

type Listener = () => void;

let isOnline: boolean = navigator.onLine;

const listeners = new Set<Listener>();

const setOnline = (value: boolean): void => {
  if (isOnline === value) return;
  isOnline = value;
  for (const listener of listeners) listener();
};

window.addEventListener('online', () => {
  setOnline(true);
});
window.addEventListener('offline', () => {
  setOnline(false);
});

/** Vanilla store surface: enough for `getState()` reads and React binding. */
export const onlineStore = {
  getState: (): { isOnline: boolean } => ({ isOnline }),
  getSnapshot: (): boolean => isOnline,
  subscribe: (listener: Listener): (() => void) => {
    listeners.add(listener);
    return () => {
      listeners.delete(listener);
    };
  },
};

/**
 * Reactive connectivity flag — re-renders the consumer on every
 * `online`/`offline` event.
 */
export const useOnlineMode = (): boolean =>
  useSyncExternalStore(onlineStore.subscribe, onlineStore.getSnapshot);
```

```ts
// src/offline/replay.ts
import { onlineStore } from './onlineStore';

import type { QueueItem, QueueStore } from './queueStore';

/** Delivers one queued item; a rejection STOPS the replay (order-preserving). */
export type QueuedSender = (item: QueueItem) => Promise<void>;

/** Rebuilds the request URL the transport would have produced. */
const buildUrl = (item: QueueItem): string => {
  const base = item.baseURL ?? '';
  const query =
    item.params === undefined
      ? ''
      : Object.entries(item.params)
          .filter(([, value]) => value !== undefined)
          .map(([key, value]) => `${encodeURIComponent(key)}=${encodeURIComponent(String(value))}`)
          .join('&');
  return query === '' ? `${base}${item.url}` : `${base}${item.url}?${query}`;
};

/**
 * Default sender: plain `fetch` with a freshly minted bearer token —
 * deliberately NOT the api-client pipeline, because replaying through
 * the offline middleware on a still-dead network would re-enqueue the
 * same request forever.
 */
export const createFetchSender = (tokenProvider: () => Promise<string | null>): QueuedSender => {
  return async (item) => {
    const token = await tokenProvider();
    const response = await fetch(buildUrl(item), {
      method: item.method,
      headers: {
        'Content-Type': 'application/json',
        ...(token !== null && token !== '' ? { Authorization: `Bearer ${token}` } : {}),
      },
      body: item.data === undefined ? undefined : JSON.stringify(item.data),
    });
    if (!response.ok) {
      throw new Error(
        `Queued ${item.method} ${item.url} failed with status ${String(response.status)}`,
      );
    }
  };
};

/**
 * Delivers every queued item in capture order, removing each on success.
 * The first failure STOPS the drain — the remaining items (captured
 * later) depend on ordering, and the next reconnect retries them.
 */
export const replayPending = async (store: QueueStore, send: QueuedSender): Promise<void> => {
  for (const item of store.getSnapshot().items) {
    try {
      await send(item);
      await store.remove(item.id);
    } catch {
      return;
    }
  }
};

/**
 * Replays on each OFFLINE → ONLINE transition (the initial online state
 * is not a transition — boot calls {@link replayPending} itself).
 *
 * @returns teardown detaching the connectivity listener.
 */
export const startReplayOnReconnect = (store: QueueStore, send: QueuedSender): (() => void) => {
  let wasOnline = onlineStore.getState().isOnline;
  return onlineStore.subscribe(() => {
    const nowOnline = onlineStore.getState().isOnline;
    if (!wasOnline && nowOnline) void replayPending(store, send);
    wasOnline = nowOnline;
  });
};
```

```ts
// src/http/middlewares/offline.ts
import { onlineStore } from '../../offline/onlineStore';
import { defaultQueueStore } from '../../offline/queueStore';

import type { QueueItem, QueueStore } from '../../offline/queueStore';
import type { HttpMethod, Middleware } from '../types';

/** Methods that change server state — the ones worth queueing for replay. */
const MUTATING: readonly HttpMethod[] = ['POST', 'PUT', 'PATCH', 'DELETE'];

/**
 * Offline middleware — Koa-style short-circuit at the FRONT of the
 * standard stack (before auth/trace/retry spend a token fetch on a
 * request that cannot leave the tab).
 *
 * Behaviour by state:
 * - online → pure pass-through (`next()`), zero overhead;
 * - offline + mutating method → the request is captured into the
 *   {@link QueueStore} (IndexedDB-backed) and a synthetic `202 Accepted`
 *   short-circuits the pipeline — callers see a success, the Outbox
 *   shows the item, and the replay sender delivers it on reconnect;
 * - offline + safe method (GET/HEAD/OPTIONS) → passed through: reads
 *   have no meaningful offline answer, and the normal error path (route
 *   error components, query retry-off) should surface that.
 *
 * Headers are deliberately NOT captured — the Authorization header is
 * re-minted at replay time from the live token provider, so a queued
 * request never carries a stale (or any) credential in the database.
 *
 * @param store - Queue destination; defaults to the app's store, tests
 *   inject a memory one.
 */
export const createOfflineMiddleware = (store: QueueStore = defaultQueueStore): Middleware => {
  const offline: Middleware = async (ctx, next) => {
    if (onlineStore.getState().isOnline) return next();
    if (!MUTATING.includes(ctx.config.method)) return next();

    const item: QueueItem = {
      id: crypto.randomUUID(),
      url: ctx.config.url,
      baseURL: ctx.config.baseURL,
      method: ctx.config.method,
      params: ctx.config.params,
      data: ctx.config.data,
      queuedAt: Date.now(),
    };
    await store.add(item);

    return {
      data: { queued: true, id: item.id },
      status: 202,
      statusText: 'Accepted',
      headers: {},
      meta: { offlineQueued: true },
      config: ctx.config,
    };
  };
  return offline;
};
```

Bootstrap the queue at app start:

```ts
// src/main.tsx
import { defaultQueueStore } from '@/offline/queueStore';
import { registerServiceWorker } from '@/offline/registerServiceWorker';
import { createFetchSender, replayPending, startReplayOnReconnect } from '@/offline/replay';
import { setDefaultTokenProvider } from '@/http/api-client';
import { cognitoAccessTokenProvider } from '@/auth/cognito-token-provider';

setDefaultTokenProvider(cognitoAccessTokenProvider);

void registerServiceWorker();
const replaySender = createFetchSender(cognitoAccessTokenProvider);
void replayPending(defaultQueueStore, replaySender);
startReplayOnReconnect(defaultQueueStore, replaySender);
```

The offline middleware goes at the FRONT of the stack, ahead of `auth`:

```ts
const standardStack: Middleware[] = [offline, auth, trace, retry, parseHeaders];
```

---

## 6. Migration checklist

Copy and wire:

- [ ] Copy `src/http/types.ts`, `compose.ts`, `transport.ts`, `api-client.ts`, `resource.ts`, `config.ts`, and `middlewares/*` from [3.](#3-canonical-source).
- [ ] Install `axios`.
- [ ] Point `config.ts` at your API base URL.
- [ ] If you keep the trace middleware, confirm your backend or gateway logs `X-B3-TraceId` and `X-B3-SpanId`. Otherwise delete `trace.ts` and its export.
- [ ] Decide the token type using the table in [4.5](#45-which-token-does-my-api-want) and verify it with [4.6](#46-how-to-verify-which-token-your-backend-expects).
- [ ] Write the `TokenProvider` ([4.3](#43-recipe-a--id-token) or [4.4](#44-recipe-b--access-token)) and wire it with `setDefaultTokenProvider` **after** `Amplify.configure()`.
- [ ] Confirm exactly one place sets the `Authorization` header ([4.8](#48-do-not-attach-the-authorization-header-twice)).
- [ ] Add the 401 handler ([4.7](#47-handling-a-401)).
- [ ] Swap the RBAC claim path to `cognito:groups` ([4.9](#49-rbac-claim-swap)).
- [ ] Copy the `compose` and `retry` integration tests ([8. Testing](#8-testing)) and confirm they pass.
- [ ] Point your resource classes at the new transport. `Resource<T>` helpers return the deserialised body.
- [ ] Optional: add the offline queue ([5.](#5-optional-offline-pwa-queue)).
- [ ] Optional: keep the mock backend. It is MonoBlocks-specific and not part of the HTTP layer.

---

## 7. Do not port

| Module | Why not |
|--------|---------|
| `frontend_old/src/auth/createOidcConfig.ts` | Keycloak/OIDC client wiring. Cognito replaces it with `Amplify.configure()` plus `fetchAuthSession()`. |
| `frontend_old/src/auth/oidcConfig.ts` | Same. |
| `frontend_old/src/auth/roles.ts` | Reads Keycloak's `realm_access.roles`. Port the seam, swap the claim path — see [4.9](#49-rbac-claim-swap). |
| `frontend_old/src/auth/useRoles.ts` | Bound to the Keycloak profile. |
| `frontend_old/src/tenant/` | MonoBlocks multi-tenancy: subdomain resolution, per-tenant theme, feature flags. Not part of the HTTP layer. |
| `frontend_old/src/telemetry/` | MonoBlocks route telemetry. Not part of the HTTP layer. |
| `frontend_old/src/DevTools.tsx` | MonoBlocks devtools panel. |
| `frontend/src/api/mockDb.ts` and `frontend/src/api/mock-transport.ts` | The mock backend is a MonoBlocks demo affordance (localStorage, seeded data, simulated latency). Port it only if you want the same demo backend. |
| `frontend/src/api/transport-resolver.ts` | Only needed to switch between a mock and a live transport. A port that talks to one backend wires the client directly. |
| `frontend/src/http/middlewares/cache.ts` | A no-op placeholder. Delete it rather than porting an empty stub. |
| `frontend/src/http/middlewares/offline.ts` | The tracked version is a no-op placeholder. Use the implemented one in [5.3](#53-source) if you want the queue. |

---

## 8. Testing

The tracked MonoBlocks test suite does not catch the `compose()` regression, because `frontend/src/http/middlewares/retry.unit.test.ts` exercises retry with a **mocked** `next`. A mocked `next` never touches the composition engine, so the guard is never exercised.

**Copy the end-to-end tests.** The reference copy has them in `frontend_old/src/http/middlewares/retry.unit.test.ts` under the `describe('retry through compose')` block, alongside the matching `frontend_old/src/http/compose.unit.test.ts`.

The minimum set to port:

| Test | What it pins |
|------|--------------|
| Retry re-enters the downstream chain per attempt instead of throwing | The sequential re-entry half of the guard contract. A transport that fails twice and then succeeds must be called three times, and the pipeline must resolve with `res.meta.retryCount === 2`. |
| Upstream middlewares run once, downstream middlewares run per attempt | The stack ordering around the retry middleware. |
| A concurrent duplicate `next()` throws | The other half of the guard contract. Two un-awaited `next()` calls must reject with `next() called multiple times`. |
| A 500 is retried | The status to error model. A transport that rejects with `new HttpError(500, 'Internal Server Error', '/api/x')` must be retried; a 400 must not be. |
| A 429 is retried, a 404 is not | The retryable 4xx carve-out. |
| A 3xx is not retried and is not a success | The `RedirectError` rule. |

Two more tests worth writing for the Cognito port:

| Test | What it pins |
|------|--------------|
| The auth middleware omits the header when the provider returns `null` | The unauthenticated-request path. |
| The auth middleware sets `Authorization: Bearer <token>` when the provider returns a token | The happy path, and that the provider is called on every request. |

Mocking the transport in tests: if you mock the transport module, also stub `classifyStatus` and `toPipelineError`, because `resource.ts` imports them from it. The simpler alternative is to keep the real module and mock `axios` instead.

---

## Provenance

The canonical `compose.ts` and the whole offline queue come from `frontend_old/` — an **untracked** local scratch copy of the MonoBlocks frontend. `.gitignore` line 628 contains `*_old/`, and `git ls-files frontend_old` returns zero files. `frontend_old/` is not part of the project; it is a local working copy that happens to be newer than the tracked `frontend/` in exactly two areas.

The tracked `frontend/` versions were not used, for two concrete reasons.

**The `compose()` guard.** `frontend/src/http/compose.ts` lines 26-41 use a monotonic guard — `if (i <= index) throw new Error('next() called multiple times')` — which rejects *any* second `next()` call. The `inFlight` version in `frontend_old/src/http/compose.ts` lines 41-69 rejects only *concurrent* duplicates and permits sequential re-entry, which is the retry middleware's contract. The tracked file was last touched on 2026-09-16, before the fix was written up in `patterns/log.md` on 2026-10-10. A runtime replica of both algorithms confirms the difference: the `inFlight` version plus a throwing transport produces three transport calls, while the monotonic version throws `next() called multiple times` after one.

**The transport and retry contract.** `frontend/src/http/transport.ts` line 114 sets `validateStatus: () => true`, so a 500 resolves instead of throwing. `frontend/src/http/middlewares/retry.ts` lines 21-29 retries only `HttpError` and `NetworkError`, so a 500 is invisible to it. The non-2xx `HttpError` is thrown at `frontend/src/http/resource.ts` lines 83-85, outside the pipeline. The net effect in the tracked frontend: the retry middleware never fires for an HTTP error.

The `frontend_old/` copy already has both fixes. This port takes them, plus the status classification from ADR-004, and states one model.

---

## Related patterns

- [API Connection Layer Pattern](API-Connection-Layer-Pattern) — the MonoBlocks HTTP pipeline as it exists in the tracked codebase
- [Middleware-Authoring-Guide](Middleware-Authoring-Guide) — writing and testing custom middlewares
- [Resource-Pattern-Guide](Resource-Pattern-Guide) — typed resource classes over the transport

## See Also

- [ADR-004: HTTP Layer Contract for Ports](ADR-004-HTTP-Layer-Contract-for-Ports) — the status to error model and the guard semantics this page implements
- `frontend/src/http/` — the tracked MonoBlocks HTTP module
- `frontend_old/src/http/` — the untracked reference copy that holds the corrected `compose.ts`
- `frontend_old/src/offline/` — the untracked reference copy of the offline queue
