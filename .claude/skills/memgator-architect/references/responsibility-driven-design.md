# Responsibility-Driven Design and Connascence — Memgator Applications

This reference assumes familiarity with Wirfs-Brock and McKean's *Object Design* (RDD) and Page-Jones's connascence taxonomy. Each entry states the concept's *purpose* in one sentence and describes Memgator-specific application.

---

## Responsibility-Driven Design (RDD)

### Core idea

*Purpose*: design by assigning *responsibilities* to *roles* and identifying the *collaborations* needed to fulfil them, before reaching for classes and methods.

*Memgator application*: every component in `specs/architecture/components.md` is described by responsibility, not by data structure. The Promotion Evaluator's responsibility ("decide a record's destiny") is the binding statement; its exact method signatures are implementation choices.

### Roles and Stereotypes

*Purpose*: classify each object by the kind of role it plays — *information holder*, *service provider*, *coordinator*, *controller*, *interfacer*, *structurer*.

*Memgator application*:

- *Information holders*: `MemoryRecord`, `Decision`, `ConflictBundle`.
- *Service providers*: each ACL adapter (Cedar adapter, Zen adapter, Agent Mesh adapter).
- *Coordinator*: Memory Interceptor — sequences identity, policy, scoring.
- *Controller*: Promotion Evaluator — decides categorically.
- *Interfacer*: `ISupervisor` facade.
- *Structurer*: domain types that compose other domain types (a `ConflictBundle` aggregates `MemoryRecord`s).

When a component does not fit a single stereotype, that is a signal that it has more than one responsibility.

### CRC Cards

*Purpose*: a lightweight design technique — index cards listing a Class, its Responsibilities, and its Collaborators — for surfacing misplaced responsibilities before they reach code.

*Memgator application*: mandatory before adding methods to the Promotion Evaluator (highest God Class risk in the system) and recommended whenever a new component is proposed. A CRC card lives in the ADR that introduces the component. Each responsibility on the card should be expressible in one sentence; collaborators are listed by role, not by concrete type.

---

## Connascence (Page-Jones)

*Purpose*: a taxonomy of coupling that gives architects a vocabulary to discuss strength and locality of dependencies. The rule of thumb: stronger forms of connascence should be more local; cross-component connascence should be the weakest forms only.

The taxonomy in descending strength:

### Static connascence (decidable at compile time)

- **Connascence of Name (CoN)** — agreement on identifiers. *Memgator example*: every component agrees on the name `IPolicyEngine`. Strong but unavoidable; minimize by exposing few names from each module.
- **Connascence of Type (CoT)** — agreement on type. *Memgator example*: the `Decision` enum's variants are part of the public domain; changing them ripples to every consumer. Static checking makes this safe to maintain but expensive to change.
- **Connascence of Meaning (CoM)** — agreement on the meaning of values. *Memgator example*: agreeing that Trust Score `500` is the auto-promotion threshold is CoM. Mitigation: encode it in a named constant or, better, in JDM rather than code. Pulling it out of JDM is anti-pattern.
- **Connascence of Position (CoP)** — agreement on positional order of arguments. *Memgator application*: keep function signatures short; prefer struct arguments for anything with three-plus fields to break CoP.
- **Connascence of Algorithm (CoA)** — two components must implement the same algorithm to interoperate. *Memgator example*: Cedar policies on agent-side and Cedar policies on Memgator-side must use the same Cedar version; mismatches manifest as silent permit/deny divergence. Mitigation: pin Cedar version in the ACL and emit a startup diagnostic.

### Dynamic connascence (decidable only at runtime)

- **Connascence of Execution (CoE)** — order of execution matters. *Memgator example*: the Interceptor must run identity-resolution before Cedar; running Cedar first is a runtime error. Mitigation: encode the order in the Chain-of-Responsibility pipeline; no caller chooses order.
- **Connascence of Timing (CoTm)** — timing of execution matters. *Memgator example*: Trust Score cache must refresh *before* an authorization check that depends on a recently revoked agent; otherwise stale grants leak through. Mitigation: explicit cache invalidation events from Agent Mesh, plus a maximum TTL that bounds the window.
- **Connascence of Identity (CoI)** — two components must reference the *same* instance of an entity. *Memgator example*: an audit event and the originating decision must reference the *same* correlation ID. Mitigation: a single trace-context propagation mechanism (OpenTelemetry's), not ad-hoc IDs.

### Practical rules in Memgator

- The quantum boundary (`memgator-core` ↔ `memgator-supervisor`) should carry only weak static connascence: agreement on the `ISupervisor` trait name and on the domain types that cross it. No CoA, no CoE, no CoI across the boundary.
- Within a single component, stronger connascence is acceptable; the component is the locality.
- When refactoring increases connascence (e.g., introduces CoT across a boundary that previously had only CoN), document it explicitly. The reverse direction is almost always healthy.
