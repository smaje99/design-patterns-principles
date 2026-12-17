# GoF Patterns

## Contents

- Creational patterns
- Structural patterns
- Behavioral patterns
- Selection heuristics

## Creational Patterns

### Factory Method

- Use when subclasses or collaborators choose a product type and that choice is stable enough to encapsulate.
- Prefer over scattered `if` or `switch` creation logic when object creation affects behavior meaningfully.
- Avoid when a simple function can create the object without lifecycle complexity.

### Abstract Factory

- Use when families of related products must stay compatible together.
- Prefer only when multiple product axes vary as a set.
- Avoid for one product type or speculative plugin systems.

### Builder

- Use for stepwise construction with optional parts, validation, or ordering constraints.
- Prefer when telescoping constructors or ambiguous parameter groups hurt readability.
- Avoid when a named parameter object or plain data literal is enough.

### Prototype

- Use when cloning configured objects is cheaper or clearer than reconstructing them.
- Avoid if copying semantics are subtle or dangerous.

### Singleton

- Treat as a last resort. Prefer explicit dependency injection or module-level lifecycle management.

## Structural Patterns

### Adapter

- Use to isolate incompatible interfaces, especially third-party or legacy boundaries.
- Prefer at system edges, anti-corruption boundaries, and migration seams.

### Facade

- Use to present a simpler workflow over a noisy subsystem.
- Good for application services, SDK wrappers, and legacy simplification.

### Decorator

- Use when behavior must be layered orthogonally without subclass explosion.
- Prefer for logging, caching, retries, instrumentation, and policy wrappers.

### Bridge

- Use when abstraction and implementation should vary independently.
- Prefer when inheritance would create a combinatorial class explosion across two axes of change.
- Avoid when the two axes are not genuinely independent.

### Composite

- Use when clients must treat a tree of parts and wholes uniformly.
- Avoid if the structure is not truly recursive.

### Flyweight

- Use when many fine-grained objects share most of their state and memory or allocation pressure matters.
- Separate intrinsic shared state from extrinsic caller-supplied state.
- Avoid when the shared-state split makes the code harder to reason about than the memory savings justify.

### Proxy

- Use for lazy access, remote access, access control, or memoized delegation.
- Avoid if it only hides trivial indirection.

## Behavioral Patterns

### Strategy

- Use when one stable task has multiple algorithms or policies selected by context.
- Prefer over conditionals when the variation is likely to grow or needs isolated testing.
- Avoid when there are only one or two tiny branches with low change pressure.

### Template Method

- Use when an algorithm skeleton is fixed and a few steps vary.
- Prefer only if inheritance is already acceptable; otherwise consider higher-order functions or composition.

### Observer

- Use for decoupled notifications where publishers should not know concrete subscribers.
- Avoid when synchronous call order, transactional behavior, or error handling must stay explicit.

### Command

- Use when actions need queuing, retries, history, undo, or transport independence.
- Useful for jobs, workflows, and user-intent recording.

### Iterator

- Use when traversal should be decoupled from the underlying collection or graph structure.
- Prefer when multiple traversal strategies or lazy iteration matter.
- Avoid if the host language already gives an obvious iteration abstraction and no extra behavior is needed.

### Memento

- Use when object state snapshots must be captured and restored without exposing internal representation broadly.
- Prefer for undo, checkpoints, or temporary rollback inside a bounded scope.
- Avoid when snapshot size or lifecycle management becomes more complex than explicit reconstruction.

### Interpreter

- Use when a small domain-specific language or expression grammar must be represented and evaluated explicitly.
- Prefer when the grammar is stable and small enough that direct composition remains understandable.
- Avoid when a parser library, table-driven rules, or plain data mapping would be simpler.

### State

- Use when behavior changes by lifecycle state and transitions must be explicit.
- Prefer over sprawling state conditionals with repeated guard logic.

### Chain Of Responsibility

- Use for ordered processing pipelines where handlers may accept, transform, or reject work.
- Good for middleware, validators, and message filters.

### Mediator

- Use when many peers chat through a central coordinator and direct dependencies are becoming tangled.
- Avoid if it merely creates a god object.

### Visitor

- Use when operations over a stable object structure vary more than the structure itself.
- Prefer when adding new operations should not require editing every node repeatedly.
- Avoid when the data structure changes often, because visitor maintenance cost rises quickly.

### Specification

- This is adjacent, not one of the original GoF patterns.
- Use when business predicates must be named, composed, and reused.
- Works in OO or functional styles; implement as objects, predicates, or composable query fragments.

## Selection Heuristics

- Prefer `Adapter` for mismatch, `Facade` for simplification, `Decorator` for orthogonal layering, `Bridge` for two independent variation axes, and `Proxy` for controlled access.
- Prefer `Strategy` for algorithm variation, `State` for lifecycle variation, `Command` for durable or transportable actions, and `Visitor` when operations vary more than the object structure.
- Prefer `Builder` when construction itself has business meaning or validation order.
- Prefer `Iterator` when traversal policy matters and `Flyweight` only when shared-state optimization clearly pays for itself.
- If a pattern would introduce more types than the number of real variations, step back and simplify.
