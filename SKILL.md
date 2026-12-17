---
name: design-patterns-principles
description: Cross-language design and architecture review guidance for choosing, comparing, and applying software design patterns and engineering principles without cargo culting. Use when Codex needs to review code structure or architecture, choose a design pattern, plan a refactor, evaluate SOLID/DRY/KISS/YAGNI/GRASP/Clean Code adherence, compare domain, enterprise, integration, concurrency, resilience, distributed, or microservice design alternatives, or explain why a simpler design is preferable.
---

# Design Patterns And Principles

## Overview

Use this skill to analyze design forces before recommending patterns. Prefer the smallest justified change set, keep advice language-agnostic, and avoid forcing object-oriented patterns onto procedural, functional, data-oriented, or scripting code.

## Workflow

1. Classify the problem level before naming solutions: code unit, module, bounded context, application, integration boundary, distributed system.
2. Identify the forces first: volatility, coupling, lifecycle complexity, transactional boundaries, failure modes, consistency needs, concurrency, testability, deployment topology, team boundaries, trust boundaries, and validation placement.
3. Evaluate principle pressure using SOLID, DRY, KISS, YAGNI, GRASP, and Clean Code heuristics. Name the concrete smell or tradeoff instead of citing principles abstractly.
4. Read only the reference files relevant to the problem:
   - `references/principles-and-smells.md` for diagnosis criteria
   - `references/gof-patterns.md` for code and object collaboration patterns
   - `references/domain-patterns.md` for DDD tactical and strategic choices
   - `references/enterprise-patterns.md` for application and integration architecture
   - `references/distributed-patterns.md` for distributed, resilience, concurrency, and microservice tradeoffs
   - `references/pseudocode-examples.md` for language-agnostic examples
5. Generate a short candidate set. Do not pattern-stack. If two patterns solve the same force, recommend one primary option and explain why the others are worse here.
6. Prefer removal over addition when complexity is accidental. If KISS or YAGNI dominates, say that no pattern or only a local refactor is warranted.

## Response Contract

Default to this structure unless the user asks for something narrower:

1. `Context and constraints`
2. `Principle analysis`
3. `Pattern candidates`
4. `Recommended choice`
5. `Tradeoffs and risks`
6. `Refactor or implementation outline`

When useful, add:

- `When not to use this`
- `Migration path`
- `Open questions`

## Decision Rules

- Recommend a pattern only when a concrete force justifies its indirection, state model, or coordination cost.
- Prefer local refactors before architectural rewrites.
- Prefer explicit data flow over inheritance when extension pressure is low.
- Prefer composition over inheritance unless the subtype relationship is stable and behaviorally substitutable.
- Prefer DDD patterns only when the domain has meaningful invariants, ubiquitous language, or bounded context friction.
- Prefer enterprise or distributed patterns only when process, data, failure, or team boundaries make them necessary.
- For non-OO code, translate advice into modules, functions, pipelines, data contracts, or message flows instead of classes.

## Anti-Cargo-Cult Guardrails

- Do not recommend Abstract Factory, Saga, CQRS, event sourcing, or layered abstractions by default.
- Do not invoke SOLID as a slogan. Tie each principle claim to a concrete symptom, maintenance cost, or failure mode.
- Do not confuse duplication of syntax with duplication of knowledge. DRY is about a single source of truth for behavior or rules.
- Do not push patterns that add runtime indirection where a naming cleanup, extracted function, or simpler module split would suffice.
- Do not force DDD onto CRUD-heavy workflows with weak invariants; consider transaction script or simple service flows first.

## Output Style

- Write in English.
- Be explicit about assumptions.
- Use concise, implementation-oriented language.
- Prefer tradeoff statements over generic best-practice claims.
- If the user asks for examples, use language-agnostic pseudocode unless they request a concrete language.
- If the codebase already follows an established architecture, optimize for incremental alignment rather than idealized replacement.

## Trigger Examples

- "Choose between Strategy and a simple conditional design."
- "Review this service for SOLID violations and overengineering."
- "Recommend patterns for aggregates, repositories, and domain events in this workflow."
- "Where should validation and authorization live in this architecture?"
- "Compare saga, outbox, and event bus for this integration."
- "Tell me if this microservice boundary should stay or collapse into a module."
- "Propose a refactor path without forcing GoF patterns onto this script."

## Resources

Use `references/` as the primary extension surface for this skill. Keep `SKILL.md` lean and load only the relevant family file for the current request.
