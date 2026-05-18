# SOLID and GoF — Memgator Applications

This reference assumes the reader knows SOLID and the Gang of Four catalog. Each entry states the pattern's *purpose* in one sentence (to disambiguate names that recur across pattern families) and then describes how it applies to Memgator specifically.

For canonical treatments, see Robert C. Martin's writings on SOLID and the original Gamma et al. *Design Patterns* (1994).

---

## SOLID Principles

### Single Responsibility Principle (SRP)

*Purpose*: a module should have one reason to change, defined by the actor whose concerns it serves.

*Memgator application*: the Interceptor decides *whether* an operation is allowed; the Evaluator decides *what to do* with it; the Identity Layer *resolves* identity. Conflating these into a single component is the most common architectural mistake we expect contributors to make. Each component has one stakeholder concern.

### Open/Closed Principle (OCP)

*Purpose*: modules should be open for extension and closed for modification, achieved through abstraction.

*Memgator application*: adding a new policy engine should not require changing the Interceptor. Adding a new lifecycle worker should not require changing the Supervisor's orchestration loop. Both are achieved through traits (`IPolicyEngine`, lifecycle worker traits).

### Liskov Substitution Principle (LSP)

*Purpose*: subtypes must be usable in place of their base types without surprising the caller.

*Memgator application*: any `IPolicyEngine` implementation must satisfy the same behavioural contract (deterministic for a given input, no side effects beyond audit emission, no panic). A new vendor that violates this is not a valid implementation regardless of compile success.

### Interface Segregation Principle (ISP)

*Purpose*: clients should not depend on methods they do not use.

*Memgator application*: the `ISupervisor` facade trait is intentionally coarse-grained for the hot-path's needs. Internally, each worker satisfies its own narrower trait. The Interceptor depends on `IPolicyEngine` (one method, `evaluate`), not on a giant `IAGTServices` trait.

### Dependency Inversion Principle (DIP)

*Purpose*: high-level modules and low-level modules both depend on abstractions, not the other way around.

*Memgator application*: this is the principle that motivates ACLs. Domain code depends on traits; vendor SDKs live behind ACLs that implement those traits. The fitness function `no_vendor_in_domain` enforces it mechanically.

---

## GoF Patterns

The following patterns appear in Memgator. Patterns not listed are not currently relevant; revisit when a concrete case appears.

### Strategy

*Purpose*: encapsulate interchangeable algorithms behind a uniform interface so they can vary independently of the clients that use them.

*Memgator application*: `IConflictResolutionStrategy` (recency / source-priority / LLM-adjudication) allows the Consolidator to swap strategies without conditional logic in its body. JDM tables choose which strategy fires.

### Adapter

*Purpose*: convert the interface of an existing class into the interface a client expects.

*Memgator application*: every ACL is an Adapter from a vendor SDK's interface to Memgator's trait. The `RemoteSupervisor` is an Adapter from `ISupervisor` to a remote RPC contract.

### Decorator

*Purpose*: add responsibilities to an object dynamically without changing its class.

*Memgator application*: telemetry emission is layered around `IPolicyEngine` via a Decorator implementation that wraps the underlying Cedar adapter. The same applies to caching of Trust Score around `IIdentityProvider`.

### Observer

*Purpose*: define a one-to-many dependency so that when one object changes state, dependents are notified.

*Memgator application*: the audit and telemetry streams are an Observer pattern in spirit — components emit events; sinks observe them without the emitter knowing the consumer. The non-blocking-emission discipline is what makes Observer safe on the hot-path.

### Chain of Responsibility

*Purpose*: pass a request along a chain of handlers until one handles it.

*Memgator application*: the Interceptor pipeline is a CoR (Identity → Cedar → Zen → emit decision). Each handler may short-circuit (Cedar denying terminates the chain). The pipeline shape is fixed; only the handlers' implementations vary.

### Composite

*Purpose*: compose objects into tree structures and treat individual objects and compositions uniformly.

*Memgator application*: Cedar policies compose via the same interface as a single policy. The Supervisor exposes one trait whether its workers are one or many. Uses are limited; do not introduce Composite for its own sake.

### Visitor

*Purpose*: separate an algorithm from the object structure it operates on, allowing new operations without modifying the structure.

*Memgator application*: rare. Considered for audit-event serialization (visit the decision graph and emit per node) but rejected so far in favour of straightforward emission. Mention here only because if you find yourself wanting to add a new operation across all decision types, Visitor is the candidate; assess whether DIP and Strategy already suffice first.

### Template Method

*Purpose*: define the skeleton of an algorithm in a base, deferring some steps to subclasses.

*Memgator application*: avoided where possible. Rust's preferred shape is Strategy + composition rather than inheritance-based Template Method. Use only inside async workers when the skeleton (retry / circuit break / emit) is genuinely identical and only the inner step differs.

### Factory Method

*Purpose*: define an interface for creating an object, letting subclasses or wiring decide which concrete type to instantiate.

*Memgator application*: startup wiring uses Factory Method to construct `EmbeddedSupervisor` versus `RemoteSupervisor` from configuration. The factory is the only place that knows both concrete types; the rest of `memgator-core` sees only `ISupervisor`.

### Builder

*Purpose*: separate the construction of a complex object from its representation, allowing the same construction process to create different representations.

*Memgator application*: relevant for configuration objects (sink configuration, supervisor configuration) where many optional knobs exist. Cargo crate `bon` or `typed-builder` provides ergonomic Rust support; whether to depend on either is an implementation choice.

### State

*Purpose*: allow an object to alter its behaviour when its internal state changes, the object appearing to change its class.

*Memgator application*: the Conflict Adjudicator's confidence-driven branching (`merge` / `keep_one` / `escalate_human`) is State-like, but is more cleanly expressed as Strategy plus a confidence-aware dispatcher. Use State only if true state-dependent behaviour appears that does not collapse to a strategy choice.

---

## Patterns Deliberately Not Used

- **Singleton** — global state is harder to test and reason about. Use dependency injection of constructed types instead.
- **Active Record / Anemic Domain anti-pattern** — see the anti-patterns section in `SKILL.md`. Domain objects encapsulate behaviour with state.
- **Service Locator** — DIP via traits gives the same flexibility without the implicit dependencies.
