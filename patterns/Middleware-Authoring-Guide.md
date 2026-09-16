---
type: Pattern
title: Middleware Authoring Guide
description: How to write, register, and test custom middlewares for the API Connection Layer pipeline
last_updated: '2026-09-15'
---

# Pattern: Middleware Authoring Guide

> **Type:** Pattern
> **Domain:** HTTP / API Connection Layer
> **Applies to:** TypeScript, `frontend/src/http/`
> **Enforced by:** Code review
> **Last updated:** 2026-09-15
> **Status:** Current

## Overview

Middlewares are composable functions that intercept HTTP requests and responses in the Koa-style pipeline. Each middleware receives a mutable request context and a `next` function, and returns a response context.

## Purpose

Cross-cutting concerns (authentication, tracing, retry logic, header parsing) need a single place to run for every request, in a predictable order, without scattering across individual API calls. The middleware signature makes each concern an isolated, testable unit that can be composed into different client configurations.

Without this pattern, every call site would import axios directly, handle its own tokens, catch raw `AxiosError` objects, and implement its own retry logic — a maintenance burden that grows with each new endpoint.

## Structure

A middleware is a function matching this signature:

```typescript
type Middleware = (
  ctx: RequestContext,
  next: () => Promise<ResponseContext>,
) => Promise<ResponseContext>;
```

- `ctx` is **mutable** — modify `ctx.config.headers`, `ctx.config.params`, or `ctx.meta` before calling `next()` to affect what the transport sends.
- `res` (returned from `await next()`) is **mutable** — modify `res.meta` to pass data to upstream consumers.
- `next()` calls the next middleware (or the transport, if this is the last middleware). **Calling `next()` more than once throws an error.**

## Canonical Example

### Timing Middleware

Source: `frontend/src/http/middlewares/trace.ts` (pattern adapted for timing)

```typescript
import type { Middleware, RequestContext, ResponseContext } from '@/http/types';

const timingMiddleware: Middleware = async (ctx, next) => {
  const start = performance.now();

  const res = await next();

  const duration = performance.now() - start;
  res.meta.requestDurationMs = Math.round(duration);

  return res;
};
```

This middleware:

1. Captures the start time before calling `next()`
2. Awaits the full downstream pipeline (including transport)
3. Writes the elapsed time into `res.meta` for logging or display

### Request-ID Injection Middleware

```typescript
import type { Middleware } from '@/http/types';

const randomHex = (length: number): string => {
  const bytes = crypto.getRandomValues(new Uint8Array(length / 2));
  return Array.from(bytes)
    .map((b) => b.toString(16).padStart(2, '0'))
    .join('');
};

const requestIdMiddleware: Middleware = async (ctx, next) => {
  const requestId = randomHex(16);

  ctx.config.headers = {
    ...ctx.config.headers,
    'X-Request-Id': requestId,
  };

  const res = await next();

  res.meta.requestId = requestId;

  return res;
};
```

This middleware:

1. Generates a unique request ID before calling `next()`
2. Injects it as a request header (so the backend can log it)
3. Writes it into `res.meta` (so the caller can surface it in error reports)

## Anti-Pattern (What to Avoid)

```typescript
const badMiddleware: Middleware = async (ctx, next) => {
  const res1 = await next();
  const res2 = await next(); // ← throws: "next() called multiple times"
  return res1;
};
```

**Why this is wrong:** The composition engine tracks dispatch order. Calling `next()` twice in one middleware invocation corrupts the chain and throws immediately. A middleware gets exactly one pass through the downstream pipeline.

Another anti-pattern — mutating the response body:

```typescript
const riskyMiddleware: Middleware = async (ctx, next) => {
  const res = await next();
  res.data = { ...res.data, injectedField: true }; // ← mutates typed response
  return res;
};
```

**Why this is risky:** Downstream consumers (and TypeScript) expect `res.data` to match the type the caller requested. Injecting fields breaks that contract silently. Use `res.meta` for pipeline-derived data instead.

## How to Register

Pass your middleware to `createApiClient` via the `middlewares` option:

```typescript
import { createApiClient } from '@/http/api-client';
import { timingMiddleware } from './middlewares/timing';

const transport = createApiClient({
  baseURL: env.VITE_API_URL,
  tokenProvider: oidcTokenProvider,
  middlewares: [timingMiddleware, requestIdMiddleware],
});

// Then set it as the app's transport
import { setTransport } from '@/api/transport-resolver';
setTransport(transport);
```

Custom middlewares are **prepended before the standard stack** (`auth → trace → retry → headers → transport`), so they run first on the request path and last on the response path.

Execution order with custom middlewares:

```text
[timing] → [requestId] → [auth] → [trace] → [retry] → [headers] → [transport]
```

Note: The default transport used by the app is set via `setTransport()` in `transport-resolver.ts`. To use a custom pipeline with additional middlewares, create it with `createApiClient()` and set it before the app renders.

## Error Handling in Middlewares

Middlewares can catch, transform, or propagate errors from downstream:

```typescript
const errorLoggingMiddleware: Middleware = async (ctx, next) => {
  try {
    return await next();
  } catch (error) {
    if (error instanceof HttpError) {
      console.error(`HTTP ${error.status} on ${error.path}`, error.body);
    }
    throw error; // re-throw to let the caller handle it
  }
};
```

Key points:

- Always re-throw unless the middleware deliberately recovers (e.g. retry middleware catches and re-tries, then either returns success or throws the last error).
- `catch` blocks receive pipeline-typed errors (`HttpError`, `NetworkError`, `AbortError`), not raw `AxiosError`.
- A middleware that does **not** call `next()` short-circuits the pipeline and must return its own `ResponseContext` (e.g. a cache hit).

## The `next()` Guard

The composition engine in `compose.ts` enforces single-invocation:

```typescript
export const compose = (middlewares: Middleware[], transport: Transport): Transport => {
  return async (ctx: RequestContext): Promise<ResponseContext> => {
    let index = -1;

    const dispatch = async (i: number): Promise<ResponseContext> => {
      if (i <= index) {
        throw new Error('next() called multiple times');
      }
      index = i;

      if (i >= middlewares.length) {
        return transport(ctx);
      }

      const middleware = middlewares[i];
      return middleware(ctx, () => dispatch(i + 1));
    };

    return dispatch(0);
  };
};
```

If `i <= index`, `next()` has already been called once — a second call is a logic error.

## Testing Pattern

Mock `next` as a resolved promise:

```typescript
import { describe, it, expect, vi } from 'vitest';
import type { RequestContext, ResponseContext } from '@/http/types';

const baseResponse: ResponseContext = {
  data: {},
  status: 200,
  statusText: 'OK',
  headers: {},
  meta: {},
  config: {} as any,
};

describe('timingMiddleware', () => {
  it('records request duration in res.meta', async () => {
    const next = vi.fn().mockResolvedValue(baseResponse);
    const ctx: RequestContext = {
      config: { url: '/test', method: 'GET', headers: {} },
      meta: {},
    };

    const res = await timingMiddleware(ctx, next);

    expect(next).toHaveBeenCalledOnce();
    expect(res.meta.requestDurationMs).toBeTypeOf('number');
  });
});
```

The `next` mock returns a `ResponseContext` without touching the network. This tests the middleware in isolation, verifying it calls `next()` exactly once and writes the expected metadata.

## When to Apply

- A cross-cutting concern must run for every request (or every request to a specific backend)
- The concern operates on request headers, response metadata, or error handling
- The concern needs to run in a specific order relative to other middlewares
- The concern should be testable without real HTTP calls

## When NOT to Apply

- The logic is specific to a single endpoint — put it in the resource method or query hook instead
- The concern needs to modify the response body type — middlewares should use `res.meta`, not `res.data`
- The concern requires state that persists across requests (e.g. a request queue) — use a service outside the pipeline

## Escape Hatch

If a middleware must short-circuit (e.g. cache hit, mock during development), it returns a `ResponseContext` without calling `next()`. This is a supported use case, but document it clearly in the middleware's JSDoc so callers know the pipeline may not reach the transport.

## Detection

In code review, look for:

- Direct `axios` imports outside `http/transport.ts` — these bypass the pipeline
- `catch` blocks that swallow errors without re-throwing — these hide failures from callers
- Multiple `next()` calls in a single middleware — the composition engine will catch this at runtime, but catching it in review is better

## Related Patterns

- [Resource-Pattern-Guide](Resource-Pattern-Guide) — how typed resource classes consume the pipeline
- [API-Connection-Layer](API-Connection-Layer) — full architecture overview of the middleware pipeline

## See Also

- `frontend/src/http/compose.ts` — composition engine source
- `frontend/src/http/types.ts` — `Middleware`, `RequestContext`, `ResponseContext` type definitions
- `frontend/src/http/middlewares/` — existing middleware implementations as reference
