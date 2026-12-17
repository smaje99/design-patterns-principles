# Enterprise Patterns

## Contents

- Application architecture patterns
- Data access patterns
- Integration patterns
- Selection heuristics

## Application Architecture Patterns

### Layered Architecture

- Use when responsibilities can be cleanly separated into presentation, application, domain, and infrastructure concerns.
- Avoid over-layering when the application is small and flow is straightforward.

### Vertical Slice Architecture

- Use when change is organized around features or use cases more than shared technical layers.
- Prefer when cross-layer change scattering is the main pain, feature ownership should be clearer, or incremental modularization is needed.
- Organize by slice so each feature can contain its own presentation, application, domain, and infrastructure concerns as needed.
- Avoid when the application is tiny, strong shared invariants need a more centralized domain model, or the team would create uncontrolled duplication of business knowledge.

### Hexagonal Or Ports-And-Adapters

- Use when business rules must remain independent from transport, persistence, and vendor tooling.
- Prefer for testability and boundary clarity.
- Avoid creating ports for dependencies with no meaningful substitution pressure.

### Transaction Script

- Use when workflows are linear, rules are modest, and the cost of a full domain model is not justified.
- Often the right answer for CRUD-heavy enterprise behavior.

### Domain Model

- Use when behavior and invariants justify rich domain objects instead of orchestration-heavy scripts.

### Service Layer

- Use to expose use cases consistently and isolate application workflows from interfaces.

### CQRS

- Use when read and write models have materially different scaling, latency, or complexity pressures.
- Avoid when separate models add more operational and cognitive cost than they save.

### Dependency Injection

- Use to separate dependency wiring from business behavior so policies, use cases, and domain services depend on capabilities rather than concrete construction details.
- Prefer when testability, boundary clarity, or substitution pressure is real.
- Keep the mechanism simple when possible: constructor parameters, module wiring, or explicit factories are often enough.

### Dependency Injector Or Container

- Use as an implementation tool when object graph construction is large or environment-specific enough that manual wiring becomes noisy.
- Distinguish the container from dependency injection itself; DI is the design choice, the container is only one way to implement it.
- Avoid container-heavy designs that hide dependencies, obscure control flow, or create framework lock-in for simple code paths.

## Validation And Security Boundaries

- Put parsing, schema checks, and untrusted input handling in boundaries or adapters where external data first enters the system.
- Put authorization, workflow preconditions, and cross-object checks in the application or use-case layer where actor, operation, and context are visible together.
- Put invariant enforcement in the domain through entities, aggregates, and especially value objects.
- Use DTOs as transport shapes for requests, responses, and messages; do not let raw DTO fields become long-lived domain state without translation.
- In layered systems, prevent controllers and repositories from becoming the permanent home of business validation.
- In vertical slices, keep each feature responsible for its own boundary parsing and use-case authorization while still centralizing genuinely shared domain invariants in the domain model.
- In hexagonal systems, keep adapters responsible for external representations and let inward-facing ports and domain types speak in validated domain concepts.
- Treat sanitization as intentional canonicalization, not blanket mutation; normalize only what the domain actually wants to preserve.
- Treat dependency wiring as a boundary concern; do not bury business policies inside service locators or container callbacks.

## Data Access Patterns

### Data Transfer Object

- Use to move data across process, layer, or boundary seams without leaking rich domain objects or persistence concerns.
- Prefer when the consumer needs a stable contract, partial projection, or serialization-friendly shape.
- Avoid turning DTOs into behavior-heavy domain surrogates.

### Data Access Object

- Use to encapsulate persistence operations behind a storage-oriented interface when direct storage concerns should not leak outward.
- Prefer in simpler applications, legacy systems, or infrastructure-facing modules where a full repository abstraction is unnecessary.
- Avoid generic DAOs that become thin pass-through wrappers with no boundary value.

### Data Mapper

- Use when the domain model should remain independent from storage shape.

### Active Record

- Use when records align closely with persistence and domain behavior is shallow.
- Avoid for rich domains with strong invariants.

### Unit Of Work

- Use when multiple object changes must be tracked and committed consistently.

### Identity Map

- Use when repeated loads within a unit of work must preserve object identity and reduce duplicate reads.

### Lazy Load

- Use when object graphs are expensive and not always needed.
- Avoid when it hides N+1 or remote-latency hazards.

## Integration Patterns

### Message Bus

- Use to decouple senders and receivers across process or service boundaries.
- Specify ownership of schema, ordering, delivery guarantees, and error handling.

### Request-Reply

- Use when the caller needs a direct answer and latency is acceptable.

### Publish-Subscribe

- Use when multiple independent consumers react to the same business fact.
- Avoid when only one consumer exists and direct collaboration would be clearer.

### Message Router

- Use when routing decisions belong to infrastructure or integration policy instead of business code.

### Idempotent Receiver

- Use whenever retries or at-least-once delivery exist.

### Event-Carried State Transfer

- Use when consumers need enough state in the event to avoid chatty callbacks.
- Balance convenience against stale or oversized contracts.

## Selection Heuristics

- Prefer `Transaction Script` before `Domain Model` when invariants are weak.
- Prefer `DTO` at process or API boundaries, and prefer domain objects internally when behavior and invariants matter.
- Prefer `DAO` for storage-centric access patterns and `Repository` for domain-centric aggregate access.
- Prefer `Layered Architecture` when flows are straightforward and the cognitive cost of per-feature structure would not pay back.
- Prefer `Vertical Slice` when one feature change repeatedly touches controllers, services, repositories, and mappings across separate folders or packages.
- Prefer `Hexagonal` when dependency direction and isolation from external systems are the main design forces.
- Combine `Vertical Slice` with `Hexagonal` when feature ownership and boundary isolation are both important; slices can own local ports and adapters where the indirection is justified.
- Prefer DTOs at boundaries and value objects inward when raw transport data must become a trusted domain concept.
- Prefer authorization and contextual validation in use-case flows, not deep in persistence or low-level utility code.
- Prefer explicit dependency injection when it clarifies boundaries and tests; reach for a dependency injector/container only when wiring complexity justifies it.
- Prefer `Lazy Load` only when deferred access pays for itself more than the hidden latency or query complexity it introduces.
- Prefer `Hexagonal` when external dependency churn is real; otherwise a lighter modular boundary can be enough.
- Prefer `Message Bus` or `Publish-Subscribe` only when temporal decoupling or multiple consumers matter.
- Prefer `Idempotent Receiver` anywhere duplicates are plausible.
- Treat `CQRS` as an optimization or model-separation choice, not a default architecture.
