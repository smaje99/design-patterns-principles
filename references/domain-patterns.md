# Domain Patterns

## Contents

- Strategic DDD
- Tactical DDD
- Domain decision heuristics

## Strategic DDD

### Bounded Context

- Use when the same terms mean different things across workflows, teams, or policies.
- Define boundaries around consistency rules and language, not just service count.

### Context Map

- Use to make integration relationships explicit: partnership, customer-supplier, conformist, anti-corruption, open host, shared kernel.
- Prefer when multiple teams or legacy systems shape the model.

### Anti-Corruption Layer

- Use when an upstream model would contaminate your language, invariants, or lifecycle.
- Prefer at legacy or vendor boundaries where translation preserves your model.

### Shared Kernel

- Use sparingly when two contexts truly share a stable, jointly-governed core.
- Avoid when shared ownership is weak or release cadence diverges.

## Tactical DDD

### Entity

- Use when identity and lifecycle matter beyond attribute equality.

### Value Object

- Use when meaning is defined by attributes and immutability improves clarity and safety.
- Prefer when a value has a canonical form, validation rules, or invariants that should not be reimplemented across handlers, services, and persistence code.
- Use construction as a boundary where a raw representation becomes a domain-meaningful value, such as normalized email, validated money, or canonical phone number.
- Keep the value object focused on domain-safe values; it should reject impossible states instead of allowing them to leak inward.

### Value Object Versus DTO

- Use `DTO` for transport shape, serialization, and boundary parsing.
- Use `Value Object` for domain meaning, canonicalization, and invariant protection.
- A DTO may carry raw strings, optional fields, or external naming conventions; a value object should carry a validated, domain-meaningful representation.
- Do not promote every DTO field into a value object unless it has real domain semantics or invariant pressure.

### Policy

- Use to encapsulate business decisions that vary by role, context, product line, market, or operational mode.
- Prefer when the core question is "which rule applies here?" rather than "is this state always valid?"
- Keep policy focused on contextual decisions, such as discount eligibility, approval thresholds, or channel-specific behavior.
- Avoid turning simple, stable invariants into separate policy objects when a value object or aggregate can express them directly.

### Boundary Validation Versus Domain Invariants

- Validate syntax, schema, and untrusted input shape at the boundary before attempting domain construction.
- Enforce invariant-bearing rules in value objects, entities, and aggregates so valid domain state stays protected after the boundary is crossed.
- Use canonicalization before or during value object creation when multiple external representations should collapse into one domain representation.
- Do not rely on boundary validation alone for rules that must always hold inside the domain.

### Aggregate

- Use to protect invariants that must hold within a transactional consistency boundary.
- Keep aggregates small enough for coherent locking and loading.
- Avoid using aggregates as object graphs for convenience.

### Aggregate Root

- Use one root as the consistency gate and reference target for external callers.

### Repository

- Use to abstract aggregate retrieval and persistence in terms meaningful to the domain.
- Avoid generic repositories that expose storage mechanics without domain value.

### Domain Service

- Use when a meaningful domain operation does not naturally belong to one entity or value object.
- Avoid using it as a dumping ground for application orchestration.

### Application Service

- Use to coordinate use cases, transactions, authorization, and I/O around domain behavior.
- Keep domain decisions out unless they truly belong there.

### Domain Event

- Use to represent something important that already happened in the domain.
- Prefer when downstream reactions should be decoupled from the original transaction boundary.

### Specification

- Use to name and compose domain rules for validation, selection, or authorization.
- Prefer when a predicate must be reusable, combinable, and understandable as a domain concept.

### Rule Object

- Use when a business rule needs explicit identity, lifecycle, configuration, ordering, or orchestration beyond a simple predicate.
- Prefer when rules are numerous enough that naming, registration, or selective execution matters.
- Avoid wrapping every tiny predicate in a rule object when a specification or local function would stay clearer.

## Domain Decision Heuristics

- Choose DDD tactical patterns when the cost of broken invariants is high.
- Prefer `Value Object` when repeated validation and sanitization indicates that a value has real domain meaning and should stop being a raw primitive.
- Prefer `DTO` plus boundary parsing when the data is still untrusted transport input and not yet a valid domain concept.
- Prefer `Policy` for contextual business decisions and `Value Object` for invariant-bearing domain values.
- Prefer `Specification` for composable predicates and `Rule Object` when rules need naming, orchestration, or separate lifecycle.
- Prefer invariants in domain objects and contextual decisions in policies; do not collapse both concerns into one abstraction by default.
- Prefer a simpler transactional or service-oriented design when the workflow is mostly CRUD with thin rules.
- Prefer an anti-corruption layer when reuse of an external model would distort your language.
- Prefer one bounded context per cohesive model, not per team slogan or deployment target.
- If a domain event is suggested, state whether it is synchronous in-process, persisted for later delivery, or translated into integration events.
