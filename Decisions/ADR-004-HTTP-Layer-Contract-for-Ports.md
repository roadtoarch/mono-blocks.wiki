---
type: ADR
title: 'ADR-004: HTTP Layer Contract for Ports'
description: Canonical HTTP status-to-error model, compose() guard semantics, and the provenance rules for porting the MonoBlocks HTTP layer into another codebase
last_updated: '2026-10-21'
---

# ADR-004: HTTP Layer Contract for Ports

## Status

Accepted. Recorded on 2026-10-21 alongside the [Porting the HTTP Layer to Another Project](Porting-HTTP-Layer-to-Another-Project) guide, which implements this contract in full.

The contract applies to any project that copies the MonoBlocks HTTP layer. It does not change the tracked `frontend/` implementation, which still carries the two defects described under [Context](#context); those are recorded as known defects rather than silently corrected in place.

## Context

The MonoBlocks frontend contains two generations of the HTTP layer:

- `frontend/` — the tracked, canonical, live app.
- `frontend_old/` — a local, untracked scratch copy. `.gitignore` line 628 contains `*_old/`, and `git ls-files frontend_old` returns zero files. It is not part of the project.

The two generations disagree on two points, and the published wiki documentation mixed them.

**First disagreement: the `compose()` guard.** `frontend/src/http/compose.ts` lines 26-41 use a monotonic index guard:

```ts
if (i <= index) {
  throw new Error('next() called multiple times');
}
```

That rejects *any* second `next()` call. `frontend_old/src/http/compose.ts` lines 41-69 track in-flight levels in a `Set`, which rejects only *concurrent* duplicates and permits sequential re-entry — the retry middleware's contract. The wiki recorded the `Set` version as shipped in `patterns/log.md` on 2026-10-10, but the tracked file was last touched on 2026-09-16, before the fix was written up. The fix landed in the untracked copy and never reached the tracked one.

A runtime replica of both algorithms confirms the difference: the `Set` version plus a throwing transport produces three transport calls; the monotonic version throws `next() called multiple times` after one. The regression is invisible to the tracked test suite because `frontend/src/http/middlewares/retry.unit.test.ts` exercises retry with a mocked `next`, which never touches the composition engine. The reference copy pins the behaviour end-to-end in `frontend_old/src/http/middlewares/retry.unit.test.ts`, under `describe('retry through compose')`.

**Second disagreement: the transport and retry contract.** `frontend/src/http/transport.ts` line 114 sets `validateStatus: () => true`, so a 500 resolves instead of throwing. `frontend/src/http/middlewares/retry.ts` lines 21-29 retries only `HttpError` and `NetworkError`, so a 500 never reaches it. The non-2xx `HttpError` is thrown at `frontend/src/http/resource.ts` lines 83-85, outside the pipeline. In the tracked frontend, the retry middleware never fires for an HTTP error.

The wiki documented both halves of that contradiction at once — that all status codes resolve, and that the retry middleware checks for 5xx. That combination exists in neither generation.

A third drift sat alongside these: `patterns/Resource-Pattern-Guide.md` showed `request()` returning `Promise<ResponseContext<R>>`, which was the reference copy's signature, while the tracked code returns `Promise<R>` — the deserialised body.

## Decision

### 1. The canonical status to error model

The transport rejects every non-2xx status and maps it onto the error hierarchy.

| Status | Outcome | Error thrown | Retryable |
|--------|---------|--------------|-----------|
| 2xx | Success | none — the response resolves | n/a |
| 3xx | Redirect, or 304 Not Modified | `RedirectError` (extends `HttpError`) | no |
| 4xx | Client error | `HttpError` | 408 and 429 only |
| 5xx | Server error | `HttpError` | yes |

- **2xx** is the only success. The response resolves.
- **3xx** is not a success. The browser's XHR layer normally follows redirects transparently, so a 3xx that reaches the client means an unfollowable redirect (missing or cross-origin `Location`) or a 304 Not Modified. It surfaces as `RedirectError` and is never retried.
- **4xx** is not retried, because replaying a request the server will reject again the same way wastes a round trip. Two exceptions: **408 Request Timeout** and **429 Too Many Requests** describe transient server-side conditions and are retried with back-off.
- **5xx** is retried with exponential back-off and full jitter.
- **No response at all** is a `NetworkError` and is retried. A cancelled request is an `AbortError` and is not.

The transport must **not** set `validateStatus: () => true`. Axios rejects non-2xx responses by default, and that default is what the retry middleware depends on.

### 2. The `compose()` guard semantics

The composition engine has two halves to its contract:

- **A concurrent duplicate `next()` throws.** Calling `next()` again while the previous call is still in flight would race two responses through one chain. The engine throws `next() called multiple times`.
- **A sequential re-entry re-runs the downstream chain.** Once the previous call has settled — success or failure — calling `next()` again dispatches the chain again. This is the retry middleware's contract.

The implementation tracks in-flight levels in a `Set`: a level is marked while its middleware call runs and unmarked when that call settles. A monotonic index guard is not an acceptable substitute.

### 3. Provenance rules for a port

Where the two generations disagree, the port takes the newer, correct implementation, and the wiki states which file it came from. For this layer that means:

| Component | Ported from | Reason |
|-----------|-------------|--------|
| `compose.ts` | `frontend_old/src/http/compose.ts` lines 41-69 | The `Set` guard. The tracked file rejects any second call and breaks retry through the pipeline. |
| `transport.ts` | `frontend_old/src/http/transport.ts` lines 105-141, plus the 401 event from `frontend/src/http/transport.ts` lines 83-85 | The reference copy does not flatten every status into a resolved response. |
| `api-client.ts` | `frontend_old/src/http/api-client.ts` lines 87-157 | A stable default client. The tracked file rebuilds the whole pipeline on every request. |
| `resource.ts` | `frontend/src/http/resource.ts` (tracked) | The helpers return the deserialised body, not the `ResponseContext`. |
| Offline queue | `frontend_old/src/offline/` | The tracked offline middleware is a no-op placeholder. |

The reference copy is untracked and will not survive a clean checkout. Its contents are reproduced in full in the porting guide so that a port never depends on it.

## Rationale

### 1. One model beats two descriptions

A porter reading a wiki that describes two divergent code generations cannot act. The retry middleware either retries 5xx or it does not, and the answer depends on which file the reader happened to open. Stating one model removes the ambiguity, and recording the provenance makes the choice auditable rather than arbitrary.

### 2. The status model is load-bearing, not cosmetic

The retry middleware only sees errors that the pipeline throws. A transport that resolves every status makes the 5xx branch of the retry middleware unreachable, and the failure is silent: requests simply do not retry. Putting the classification at the transport boundary, where the status first becomes visible, means the error hierarchy, the retry policy, and the caller's `catch` block all agree on what a status means.

The 3xx case deserves its own treatment because it is the one that is easy to get wrong in both directions. Treating 3xx as success turns a broken redirect into a silent wrong answer. Treating it as retryable turns an unfollowable redirect into an infinite loop. A distinct `RedirectError` type lets a caller decide, and the retry classifier excludes it explicitly.

### 3. The guard needs both halves

The monotonic guard is the more obvious of the two implementations, and it looks correct: it stops a middleware from running the downstream chain twice. It is wrong because "twice" is not the condition that matters. What matters is whether the previous call has *settled*. A settled call has produced its response, and re-entering it is how a retry works. An unsettled call has not, and re-entering it races two responses through one chain.

The `Set` guard expresses exactly that distinction. It also keeps the error message meaningful — `next() called multiple times` fires only when the caller really did something wrong.

### 4. The reference copy's contents belong in the wiki

The corrected `compose.ts` and the offline queue exist only in an untracked directory. Anything that depends on them breaks the moment the directory is deleted, and the tracked test suite does not catch the regression. Reproducing them in the wiki turns an untracked local artefact into a durable, reviewable artefact.

## Consequences

### Positive

- A port has one unambiguous model to implement, with complete source.
- The retry middleware actually retries 5xx, 408, and 429 in a ported codebase.
- A 3xx is distinguishable from a 2xx and from a 4xx at the call site.
- The `Set` guard lets retry work through `compose`, which the monotonic guard prevents.
- The provenance of every ported file is recorded, so a future reader can tell which choice was deliberate.

### Negative

- The tracked `frontend/` still carries both defects. A port that copies from the tracked tree instead of from this wiki inherits the broken guard and the blind retry. The wiki must keep pointing at the porting guide, not at the tracked files.
- The `RedirectError` type is an addition to the error hierarchy. A port that also needs to distinguish other status classes will extend the hierarchy further.
- The status classification is split across two files: `transport.ts` owns the mapping, `retry.ts` owns the retryable subset. A change to one has to be checked against the other.

### Neutral

- The mono-blocks-specific modules stay mono-blocks-specific. The mock backend, the tenant module, the telemetry module, and the OIDC client are explicitly out of the ported set.
- The Cognito token choice stays open. The guide documents the ID-token recipe and the access-token recipe side by side, with a decision table, because the correct answer depends on the target API's authorizer rather than on the porting base.

## Related

- [Porting the HTTP Layer to Another Project](Porting-HTTP-Layer-to-Another-Project) — the implementation of this contract, with the complete file contents
- [API Connection Layer Pattern](API-Connection-Layer-Pattern) — the HTTP pipeline as it exists in the tracked codebase
- [Middleware Authoring Guide](Middleware-Authoring-Guide) — the `next()` guard contract and how to write middlewares against it
- [Resource Pattern Guide](Resource-Pattern-Guide) — typed resource classes over the transport
