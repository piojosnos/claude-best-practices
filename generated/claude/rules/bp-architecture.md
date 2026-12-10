<!-- GENERATED from rules/bp-architecture.md; edit that file and regenerate -->

# Architecture

Language-agnostic design rules for services and multi-module systems.

## YAGNI

- Build what is needed now. Cross-cutting features (authentication and authorization, metrics, scheduling) come when a requirement asks for them.
- Prefer the straightforward solution to a clever abstraction. Optimize for speed of iteration and ease of understanding, not ceremony.
- Record a suggestion; do not build it. When research or planning surfaces an optional mechanism, helper or extra test, write it down as a todo with its tradeoff and one line on whether it adds value now. Review those todos at the start of each phase or iteration; only what is judged valuable goes on the roadmap.

## A shared module for shared behavior

- When several implementations share behavior (orchestration, retry, logging, utilities), extract it into a dedicated module. Adding an implementation then means writing only its own logic.
- Create the shared module when the second implementation needs it, or when the first grows complex enough to benefit from the split; not before.
- Shared contracts live in their own modules: queue message records in one, the table models of a shared database (entities and repositories) in another. A service depends on them and never keeps its own copy.

## Idempotent operations

- A load, import or other repeatable operation can be rerun after a fix with the same result and no duplicates.
- Enforce it where the data lands (an upsert keyed on a natural identifier), not by trusting callers never to repeat.

## Retry at the transport layer

- Retry transient failures (5xx, 429 Too Many Requests, timeouts) with exponential backoff and a cap on attempts. Fail any other 4xx at once; it will not succeed on a retry.
- Wire retry into the transport (an HTTP client interceptor, for example), so callers never deal with it.

## Typed API contracts

- Every endpoint takes and returns typed request and response objects with explicit fields. Use an untyped map or dictionary only when the shape is genuinely dynamic.

## Data ownership

- Each service owns its database: its own instance or schema, user and credentials. Other services reach that data through the owner's API.
- Accepted exception: two tightly paired parts may share a few tables to coordinate, for example a control plane and its data plane, or the synchronous and the asynchronous side of one system. Say which case justifies it. The cleaner form, an API call to the side that owns the data, stays the ideal.
- Antipattern: many services or workers sharing one database, or a workflow of several steps that each hold business logic and coordinate through shared tables.
- When tables are shared, their models live in one shared module (see "A shared module for shared behavior").

## One deployable, one role

- A deployable is exactly one of: an HTTP service, a background consumer (queue listener, worker) or a one-shot job. Never an HTTP service that also consumes a queue or runs background work.
- An HTTP service may publish a message while it handles a request; that is an outbound call, not background work.
- A consumer exposes only its health endpoints, for the platform's probes.

Why: serving requests and doing background work in one process couples their scaling, their failure modes and their deploys.

## Containers

- Package each service as a container image. How the containers run together (Docker Compose, Kubernetes or another platform) is a design decision for each project; agree on it with the user.

## Logging levels

- ERROR: a failure. WARN: something skipped or degraded. INFO: progress. DEBUG: detail.
- Log through the language's standard facility (SLF4J in Java, `logging` in Python), with enough context in the message to find the record or file involved.

## Test data isolation

- When tests write to shared, real infrastructure, keep their data apart (for example a dedicated namespace or a prefix such as `integ-test-`) and clean it up after the run.
- Use with care: a namespace scheme reaches into the data model. Discuss it with the user before introducing one.
