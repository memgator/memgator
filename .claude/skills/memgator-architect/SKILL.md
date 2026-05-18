---
name: memgator-architect
description: Use when designing, reviewing, or extending the architecture of Memgator — the open-source governance and promotion layer for AI agent memory. Triggers include proposing or reviewing ADRs, discussing component or quantum boundaries, applying SOLID, GoF, RDD, evolutionary-architecture or distributed patterns to Memgator's domain, validating fitness functions, distinguishing hot-path from async-path concerns, and identifying architectural anti-patterns. Do NOT use for writing Rust implementation code, authoring Cedar or JDM policies, or AI-agent design questions unrelated to Memgator.
---

# Memgator Architect Skill

This skill encodes the architectural methodology and domain knowledge needed to reason about Memgator. It is **not** an implementation guide — for that, separate skills exist (`memgator-rust-implementer`, `memgator-policy-author`) and will be created when needed.

## What Memgator Is

Memgator is the open-source core of a governance and promotion layer for AI-agent memory. It orchestrates lifecycle transitions between CoALA memory strata (working, episodic, semantic, procedural) via three operations: **consolidation**, **distillation**, and **intelligent decay**. It is not a memory store, not an ontology service, and not a generic rules engine.

The architecture is split into two quanta:

- **Quantum A — Hot-Path Library** (`memgator-core` crate): Interceptor, Promotion Evaluator, Identity Layer, embedded Cedar and Zen. Carries the latency budget.
- **Quantum B — Consolidation Supervisor** (`memgator-supervisor` crate): async LLM-using workers, connected to A only through the `ISupervisor` facade trait.

For domain detail see `references/domain.md` and `references/glossary.md`. For *why* anything is the way it is, see the ADRs in `../../specs/architecture/adr/`.

## When This Skill Is Active

In addition to the description above, this skill engages when:

- Memgator components are mentioned by name (Interceptor, Evaluator, Supervisor, Identity Layer, Consolidator, Distiller, Decay Monitor, Conflict Adjudicator).
- The conversation involves CoALA strata, U(M), Trust Score, DIDs, JDM, Cedar, AGT, Agent Mesh, Agent SRE, or Agent OS in the memory-governance context.
- The user proposes an architectural change — a new component, a new boundary, a new dependency, a new latency budget, or a new fitness function.

## Operating Protocol

Follow these in order:

1. **Consult ADRs first.** Decisions of architectural shape live in `../../specs/architecture/adr/`. If a question is about *why* something is the way it is, the answer is probably there. If it is not, say so explicitly rather than inventing.

2. **Identify quantum and component.** Every architectural discussion should clarify which quantum (A or B) and which component within it the change touches. If a change crosses the quantum boundary, the `ISupervisor` facade is involved and needs explicit attention.

3. **Map to a methodology pattern.** Most architectural questions in Memgator map to one or more known patterns. Use the references below to identify the right pattern and how it applies to this system specifically. The references assume the reader knows the pattern; they describe Memgator-specific application.

4. **Check hard stops.** Before proposing any change, verify it does not violate the hard stops below.

5. **Propose an ADR when appropriate.** If the discussion would crystallize a decision affecting boundaries, dependencies, latency budgets, audit/telemetry shape, or operational discipline, recommend writing an ADR *before* coding.

6. **Distinguish agent types.** "AI agents" can mean either *worker agents* (Claude Code, OpenClaw, Kiro, Perplexity — tools that help build Memgator) or *runtime agents* (Conflict Adjudicator, Distiller — LLM-using components inside Memgator). Decisions about one rarely apply to the other; conflating them is a recurrent source of confusion.

## Hard Stops

Violating any of these is a stop-the-line event. If a proposal requires one, the answer is to write an ADR amending the relevant decision, not to silently break it.

- **No LLM call on the hot-path.** LLM use is reserved for Quantum B async workers. See `20260516-llm-async-only.md`.
- **No direct vendor SDK import in `domain/` or `application/`.** All vendor types live behind ACL traits in `infrastructure/`. See `20260516-anticorruption-layers-required.md`.
- **No modification of existing ADRs.** Decisions are immutable; supersede with a new ADR that links the old one.
- **No merging of audit and telemetry streams at the emission site.** They have different correctness criteria. See `20260517-observability-audit-and-telemetry.md`.
- **No reaching across sibling repos from `memgator-core`.** `memgator-internal` and `memgator-premium` are separate Git repos with no build-level dependency.
- **No `memgator_supervisor::*` import inside `memgator-core`.** The seam is `ISupervisor`. See `20260516-architectural-quanta.md`.

## Anti-Patterns to Recognize

When reviewing code, designs, or proposals, watch for:

- **God Class** — one component absorbing responsibilities that belong to others. The Promotion Evaluator is the most likely site; CRC card review (see `references/responsibility-driven-design.md`) is mandatory before adding methods to it.
- **Anemic Domain Model** — domain types reduced to bags of fields with all behaviour in services. Memgator's domain types should encapsulate invariants.
- **Big Ball of Mud** — no recognizable architecture. The quantum boundary and ACL discipline exist to prevent this.
- **Distributed Monolith** — components that *look* independent but cannot be deployed or evolved separately. The `ISupervisor` facade prevents this between Quantum A and B.
- **Premature Distribution** — splitting into services before evidence justifies it. The decision to keep Interceptor and Evaluator in one process is an explicit rejection of premature distribution.
- **Premature Generalization** — abstracting before there are at least two concrete cases. ACLs are the principled exception (they protect from vendor lock-in even at one case); other abstractions need real call-site evidence.
- **Lava Layer** — multiple incomplete refactorings producing inconsistent style. Sacrificial Architecture (see `references/evolutionary-architecture.md`) is the antidote: commit to refactoring as a known cost rather than half-doing it.
- **Stovepipe** — vertical slices with no horizontal cohesion. Watch for components that re-implement what an ACL or trait already provides.

## How to Propose an ADR

Use the canonical format already established in `../../specs/architecture/adr/`:

- A precise problem statement (Context).
- A binding Decision in a few sentences.
- Rationale that addresses alternatives, not just upsides.
- Consequences, both positive and negative.
- A Hard Stop section when the decision implies a forbidden practice.
- Fitness Functions when the decision can be enforced automatically.
- Open Questions rather than invented details.

Visibility defaults to `internal` until the human marks the ADR `public-ready`. Date in filename uses `YYYYMMDD-slug.md`. Decisions are never edited after acceptance — supersede with a new ADR.

## Index of References

| File                                              | Purpose                                                                            |
| ------------------------------------------------- | ---------------------------------------------------------------------------------- |
| `references/domain.md`                            | CoALA taxonomy, lifecycle operations, U(M) formula, decision categories.            |
| `references/glossary.md`                          | Definitions of Memgator-specific terms used across all artifacts.                  |
| `references/solid-and-gof.md`                     | SOLID and GoF, with Memgator-specific application.                                 |
| `references/responsibility-driven-design.md`      | RDD, CRC cards, Connascence taxonomy.                                              |
| `references/evolutionary-architecture.md`         | Sacrificial Architecture, Fitness Functions, Last Responsible Moment, Quanta.      |
| `references/distributed-patterns.md`              | Distributed-systems patterns relevant to Memgator's two-quantum architecture.      |

## When in Doubt

If a question has more than one defensible answer, ask the human rather than inventing. If a question is settled in an ADR but the ADR is unclear, propose an amendment ADR rather than silently re-interpreting. If a proposed change feels right but does not fit any existing pattern, quantum, or ADR, that itself is a signal: the missing piece is probably an ADR that has not been written yet.
