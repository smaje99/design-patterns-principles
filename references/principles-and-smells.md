# Principles And Smells

## Contents

- Core diagnostic questions
- Principle-to-smell mapping
- Validation and boundary heuristics
- Review heuristics
- Simplicity override rules

## Core Diagnostic Questions

Use these before naming patterns:

- What changes most often here: behavior, rules, workflow steps, data shape, infrastructure, integrations, deployment topology?
- What must remain consistent: invariants, ordering, side effects, transactions, retries, security boundaries?
- Where is coupling actually harmful: compile time, runtime, team ownership, release cadence, test setup, failure propagation?
- What cost dominates: complexity, duplication of knowledge, latency, correctness, operability, onboarding, or change risk?

## Principle-To-Smell Mapping

### SOLID

- `SRP`: large units with unrelated reasons to change, orchestration mixed with policy, domain rules mixed with I/O.
- `OCP`: repeated conditional branching for stable variation points, feature additions requiring edits across many callers.
- `LSP`: subtype-specific caveats, methods that throw "unsupported", callers checking concrete subtype before use.
- `ISP`: broad interfaces that force no-op methods or infrastructure-only concerns into domain-facing abstractions.
- `DIP`: policies directly bound to frameworks, transport, persistence, or vendor SDK details.

### DRY

- Duplicate domain rules across services, UI, jobs, and persistence layers.
- Repeated mapping logic or workflow decisions that drift over time.
- Treat repeated boilerplate carefully; boilerplate alone is not enough to justify abstraction.

### KISS

- Deep inheritance trees, speculative abstraction layers, indirection with one implementation, heavy orchestration for a simple flow.
- Configuration systems introduced before real variation exists.

### YAGNI

- Extension points for futures that have not appeared.
- Distributed components created for organizational fashion rather than concrete scaling, autonomy, or failure requirements.

### GRASP

- `Information Expert`: place behavior near the data and invariants it depends on.
- `Creator`: let the component with lifecycle knowledge create dependent objects where possible.
- `Controller`: keep request orchestration separate from domain rules.
- `Low Coupling` and `High Cohesion`: prefer narrow dependencies and focused modules.
- `Polymorphism`: use when behavior truly varies by stable type or role.

### Clean Code

- Unclear names, mixed abstraction levels, hidden side effects, long methods, temporal coupling, difficult-to-explain control flow.
- Treat readability as a design concern, not just a style concern.

## Validation And Boundary Heuristics

Treat validation as layered responsibility, not one monolithic step.

- Boundary validation: parse untrusted input, check schema and format, reject malformed payloads early, and normalize obvious representation noise before deeper processing.
- Application validation: enforce use-case preconditions, authorization, cross-object checks, and workflow eligibility that depend on context or actor.
- Domain validation: enforce invariants that must always hold for entities, aggregates, and especially value objects.

Common smells:

- The same email, phone, money, or identifier rules are reimplemented in UI, handlers, services, and persistence mappings.
- Sanitization happens after business logic has already consumed the raw value.
- Authorization is buried inside repositories, entities, or unrelated utility code.
- Boundary DTOs or transport payloads leak raw strings and nullable fields deep into domain code.
- Validation failures, authorization failures, and transient infrastructure failures are handled as if they were the same category.
- Business-rule logic is scattered across controllers, repositories, jobs, and mapping code instead of being named and centralized.
- Policy decisions depend directly on transport details, persistence records, or framework globals.

Security-boundary heuristics:

- Make trust boundaries explicit at process, adapter, and service seams.
- Prefer fail-safe defaults when authorization or claims are missing or ambiguous.
- Apply least privilege at use-case and integration boundaries, not as an afterthought.
- Avoid hidden security coupling where a business rule silently depends on transport or framework identity state.

Outcome-modeling heuristics:

- Separate expected domain or application outcomes from exceptional infrastructure failures.
- Prefer explicit result types when callers are expected to handle business rejection, validation failure, or absence as normal flow.
- Avoid boolean-plus-null return conventions when they hide failure reasons that matter to callers.
- Avoid exception-for-everything APIs when `Result` or `Either` would make the failure contract clearer.

## Review Heuristics

- Prefer extracted functions or modules before introducing classes or frameworks.
- Prefer explicit composition before factories when creation logic is trivial.
- Prefer immutable values for rules and messages that should not drift after creation.
- Prefer value objects for domain-meaningful data that benefits from canonicalization and invariant enforcement.
- Prefer a domain model only when invariants are meaningful and central.
- Prefer procedural flows when the work is mostly linear data transformation with weak invariants.

## Simplicity Override Rules

Use the simpler option when most of these are true:

- One implementation is likely to remain one implementation.
- Variation is shallow and localized.
- The workflow is linear and easy to name.
- Failure handling is straightforward.
- The domain model does not protect strong invariants.
- The abstraction cost is higher than the expected change savings.
