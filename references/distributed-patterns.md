# Distributed Patterns

## Contents

- Consistency and messaging
- Resilience patterns
- Concurrency patterns
- Microservice boundary patterns

## Consistency And Messaging

### Saga

- Use when a business workflow spans multiple transactional boundaries and compensations are acceptable.
- State whether choreography or orchestration is preferred and why.
- Avoid if a single transactional boundary or simpler process manager can solve the problem.

### Transactional Outbox

- Use when database updates and message publication must stay consistent without two-phase commit.
- Pair with idempotent consumers and explicit replay handling.

### Event Bus

- Use when multiple services must react to events asynchronously.
- Specify contract versioning, delivery semantics, ownership, and observability.

### Process Manager

- Use when long-running workflows need explicit coordination, timeouts, and decision state.
- Prefer over implicit event chains when reasoning has become opaque.

### Inbox Or Deduplication Store

- Use on receivers that must tolerate duplicate delivery or reordered retries.

## Resilience Patterns

### Retry With Backoff

- Use for transient failures only.
- Require bounded retries, jitter, and idempotency awareness.

### Circuit Breaker

- Use when repeated downstream failure would otherwise cascade latency and resource exhaustion.
- Avoid if errors are rare and cheap.

### Bulkhead

- Use to isolate resources so one failing dependency or workload does not starve the whole system.

### Timeout And Deadline Propagation

- Use when distributed calls must fail fast and honor upstream latency budgets.

### Fallback

- Use only when degraded behavior is safe and explicit.
- Avoid silent data corruption disguised as resilience.

## Concurrency Patterns

### Producer-Consumer

- Use when work generation and processing rates differ and buffering is acceptable.

### Work Queue

- Use to distribute independent units of work among workers.
- State ordering, retry, poison-message, and idempotency expectations.

### Actor

- Use when isolated state plus message passing reduces contention or coordination complexity.
- Avoid if it only adds framework coupling without a real concurrency problem.

### Read-Write Separation

- Use when read concurrency and write serialization pressures differ materially.

## Microservice Boundary Patterns

### Strangler Fig

- Use to replace legacy systems incrementally behind routing or adapter seams.

### API Gateway

- Use when clients need a stable entry point across multiple backend capabilities.
- Avoid centralizing business logic that belongs in services or modules.

### Sidecar

- Use for cross-cutting runtime concerns that benefit from colocation, such as proxying or telemetry.
- Avoid when a library or platform primitive is simpler.

### Service Discovery

- Use when service locations are dynamic and infrastructure does not provide a simpler routing primitive.

## Service Boundary Security Guidance

- Propagate identity or claims explicitly when downstream authorization depends on caller context.
- Make trust assumptions between services explicit; do not assume an internal network automatically means trusted input.
- Use trusted or signed message contracts when message origin or tamper evidence materially affects correctness.
- Keep idempotency and replay-awareness in message handlers when retries or duplicate delivery are plausible.
- Classify failures clearly:
  - validation failures for malformed or semantically invalid input
  - authorization failures for insufficient rights or claims
  - transient failures for retryable transport or dependency issues
- Avoid retry loops for authorization or validation failures; those are usually policy or data problems, not transient faults.

## Selection Heuristics

- Prefer `Transactional Outbox` before distributed transactions.
- Prefer `Saga` only when cross-service business steps cannot be collapsed.
- Prefer modular monolith boundaries over microservices when team size, scale, and autonomy pressures are modest.
- Prefer explicit claims propagation and trust-boundary handling when a service decision depends on who requested the action.
- Prefer classifying invalid, unauthorized, and transient failures separately so retries, alerts, and compensation logic stay correct.
- Keep `Retry With Backoff` for transient failures only; pair it with explicit `Result`/error classification instead of retrying everything.
- Do not treat validation, authorization, or business-policy rejection as retry patterns.
- Prefer resilience patterns that make failure explicit and observable, not hidden.
- If the main issue is deployment independence rather than domain separation, challenge the boundary.
