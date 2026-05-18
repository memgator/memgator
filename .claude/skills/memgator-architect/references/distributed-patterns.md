# Distributed Patterns — Memgator Applications

This reference assumes familiarity with the distributed-systems pattern catalogues — Hohpe & Woolf's *Enterprise Integration Patterns*, Fowler's catalogues, and Richards & Ford's *Software Architecture Patterns*. Each entry states the pattern's *purpose* in one sentence and describes Memgator-specific application or rejection.

---

## Anti-Corruption Layer (Evans / DDD)

*Purpose*: insulate the domain model from external systems by translating between their representation and the domain's at a single boundary.

*Memgator application*: foundational. Every external dependency lives behind an ACL in `infrastructure/`. See `20260516-anticorruption-layers-required.md`. Not optional, not deferred.

---

## Circuit Breaker (Nygard / Fowler)

*Purpose*: stop calling a failing dependency to prevent cascading failure and to give the dependency time to recover.

*Memgator application*: AGT Agent SRE provides circuit-breaking for async LLM calls in Quantum B. The Distiller and Conflict Adjudicator wrap their LLM calls in supervised actors that trip on repeated failures. On the hot-path (Quantum A), circuit breaking is not used — Cedar and Zen are embedded and a "failure" is a panic, which is converted to a deny-with-remediation rather than an open-circuit state.

---

## Bulkhead (Nygard)

*Purpose*: partition resources so that failure or saturation in one partition cannot exhaust resources for other partitions.

*Memgator application*: Quantum A and Quantum B run as separate logical bulkheads even when co-located in the same process. The Supervisor's workers run in their own tokio task pools, separate from the hot-path runtime. Tenant-level bulkheading (one tenant's traffic cannot starve another's) is a deployment concern; the architecture admits it but does not enforce it at the core level.

---

## Saga

*Purpose*: coordinate a long-running, distributed transaction as a sequence of local transactions, each with a compensating action for rollback.

*Memgator application*: relevant for distillation pipelines that span multiple writes (consolidate → distill → promote → audit). The Supervisor implements the saga as a state machine; failures invoke compensations (e.g., un-promote, mark candidates as rejected). Saga is *not* used inside the hot-path: hot-path decisions are atomic from the caller's perspective.

---

## CQRS — Command/Query Responsibility Segregation

*Purpose*: separate the model used for writes (commands) from the model used for reads (queries) when their requirements diverge enough to make a unified model awkward.

*Memgator application*: not used currently. Memgator's reads (memory retrieval) and writes (memory storage) flow through the same Interceptor with the same domain model. Watch for the day when retrieval semantics diverge substantially (e.g. semantic-search reads that need a denormalized view); that is when CQRS becomes a candidate. Until then, simpler is better.

---

## Event Sourcing

*Purpose*: persist the application's state as a sequence of immutable events, deriving current state by replaying them.

*Memgator application*: the audit stream is *event-sourcing-shaped* for compliance purposes — every decision becomes an immutable event. However, Memgator does not *use* the audit stream as its primary state (the vector and graph stores hold current memory state). Adopting full Event Sourcing for memory state itself is out of scope; it would change the persistence model fundamentally and the gain is not yet justified.

---

## Sidecar

*Purpose*: deploy a peripheral concern (logging, authentication, traffic shaping) in its own process alongside the main application, sharing fate but not address space.

*Memgator application*: explicitly rejected for AGT. AGT is embedded, not a sidecar (see `20260516-agt-integration-embedded-library.md`). The reasoning is latency — sidecars add IPC overhead that would consume the hot-path budget. Where sidecars *do* make sense in deployment is for the OpenTelemetry collector and the audit-store gateway; those are deployment concerns, not core architecture.

---

## Backends for Frontends (BFF)

*Purpose*: create a dedicated backend for each frontend type, tailoring data shapes and aggregations to that frontend's needs.

*Memgator application*: relevant to `memgator-premium`, not `memgator-core`. The premium GUI may have BFFs tailored for the audit viewer, the billing console, and the pipeline manager. The core exposes a generic contract and lets BFFs adapt.

---

## Strangler Fig (Fowler)

*Purpose*: incrementally replace a legacy system by routing functionality piece by piece to the new system until the old one can be retired.

*Memgator application*: not relevant to the core itself (Memgator is new). Relevant to adoption stories — Memgator is positioned as a Strangler Fig around naïve agent-memory implementations. A new client integration starts by routing one stratum through Memgator (typically episodic), then expands.

---

## Outbox

*Purpose*: write events to a local outbox table in the same transaction as the business write, and emit them asynchronously, to guarantee at-least-once delivery without distributed transactions.

*Memgator application*: relevant for the audit stream. If the audit sink's backend is unreachable, the sink can buffer to a local outbox and emit when the backend recovers. The "non-blocking emission" discipline is the consumer-facing guarantee; outbox is one implementation strategy for it. Specific outbox shape is an infrastructure-adapter concern.

---

## Service Bus / Event Bus

*Purpose*: a centralized messaging substrate through which services communicate asynchronously, decoupling sender from receiver.

*Memgator application*: not present in v1. Communication between Quantum A and Quantum B goes through the `ISupervisor` facade — direct call when embedded, RPC when remote. A full event bus is justified only when there are multiple consumers of the same event; the current shape has one consumer per event type.

---

## Patterns Deliberately Not Adopted

For clarity of why they are absent:

- **Microservices**. The two-quanta architecture is a deliberate *non*-microservices decision. Quanta capture the boundaries that matter without paying the operational tax of true microservices.
- **Distributed Transactions / 2PC**. Sagas with compensating actions cover the cases where atomicity is needed.
- **Shared Database between Services**. Quantum A owns the vector/graph stores; the Supervisor writes through Quantum A's domain types, not directly. The boundary holds.
