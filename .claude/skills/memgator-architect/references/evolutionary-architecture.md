# Evolutionary Architecture — Memgator Applications

This reference assumes familiarity with Ford, Parsons, and Kua's *Building Evolutionary Architectures* and related literature. Each concept's *purpose* is stated in one sentence; the bulk is Memgator-specific application.

---

## Sacrificial Architecture

*Purpose*: design the first version of an architecture knowing it will be replaced, so that replacement is cheap rather than catastrophic.

*Memgator application*: every "v1 default" in Memgator is sacrificial in this sense.

- `EmbeddedSupervisor` is the v1 default with `RemoteSupervisor` as a known successor path; the facade is the mechanism that makes the sacrifice cheap.
- The provisional initial values for U(M) weights (α, β, γ, ε) are sacrificial — they exist to be replaced once empirical data arrives.
- The current `compose.infra.yml` choice of Qdrant is sacrificial: should evidence justify a different vector store or a graph-first model, the `IVectorStore` ACL keeps the replacement local.

The discipline is to *acknowledge* what is sacrificial in the ADR (the *Reversibility* and *Open Questions* sections do this) and to *avoid* accidentally promoting sacrificial choices to load-bearing decisions by writing code that depends on their incidental properties.

---

## Fitness Functions

*Purpose*: automated, repeatable tests that measure an architectural characteristic, making "good architecture" enforceable rather than aspirational.

*Memgator application*: every binding architectural decision in an ADR should produce at least one fitness function. The ones already in scope:

| Fitness function                          | What it enforces                                                          | Source ADR                              |
| ----------------------------------------- | -------------------------------------------------------------------------- | --------------------------------------- |
| `hot_path_latency`                        | p95 < 0.8 ms for Interceptor → Evaluator                                   | `20260516-hot-path-latency-budget.md`   |
| `no_vendor_in_domain`                     | No vendor SDK symbols in `domain/` or `application/`                       | `20260516-anticorruption-layers-required.md` |
| `no_llm_on_hotpath`                       | No LLM-call symbols in `interceptor/` or `evaluator/`                      | `20260516-llm-async-only.md`            |
| `no_supervisor_in_core`                   | No `memgator_supervisor::*` imports inside `memgator-core`                 | `20260516-architectural-quanta.md`      |
| `audit_coverage`                          | Every decision-emitting function emits an audit event                      | `20260517-observability-audit-and-telemetry.md` |
| `non_blocking_emission`                   | Sink with stalled backend does not degrade caller latency                  | `20260517-observability-audit-and-telemetry.md` |
| `no_payload_in_audit_schema`              | Audit event schema declares no payload-carrying fields                     | `20260517-observability-audit-and-telemetry.md` |

### Taxonomy (Ford et al.)

Useful framing when designing new fitness functions:

- **Atomic vs holistic**: atomic checks one characteristic in isolation (latency budget); holistic checks emergent behaviour (end-to-end memory lifecycle correctness).
- **Triggered vs continual**: triggered runs in CI; continual runs in production (latency monitor with alerting).
- **Static vs dynamic**: static analyses code shape (no_vendor_in_domain); dynamic measures runtime behaviour (latency, throughput).

Memgator's CI today is triggered + atomic + a mix of static and dynamic. Continual fitness in production is a deployment concern, not core.

### When to add a fitness function

Add one whenever an ADR establishes a binding rule that can be checked mechanically. If a rule cannot be mechanically checked, that is a signal the rule is too vague or too cross-cutting — refine the rule before relying on review.

---

## Last Responsible Moment (LRM)

*Purpose*: defer decisions until the cost of *not* deciding exceeds the cost of deciding, ensuring decisions are made with the most evidence and the least lock-in.

*Memgator application*: applied across the ADR portfolio.

- The choice between p99 and p95 latency targets: deferred to v2 because the data needed to make it well does not exist.
- Initial values of U(M) weights: deferred to first concrete tenant data.
- `RemoteSupervisor` transport (gRPC vs message queue): deferred to first remote-deployment scenario.
- Signing algorithm for audit events: deferred until coordinating with Agent Mesh's roadmap.

LRM is not procrastination. It is making the *open questions* in an ADR explicit so that the next contributor knows what is undecided and why.

Two failure modes to watch for:

- *Last Responsible Moment becomes Never*: a deferred decision lingers, the relevant component is shipped without it, and the "default" silently becomes the decision. Mitigation: every open question links to an issue or a planned ADR with an owner.
- *Premature decision dressed as LRM*: a decision is locked in early but justified as "we had to choose something". Mitigation: ADR review explicitly asks whether the decision could have been deferred.

---

## Architectural Quanta

*Purpose*: define an *architectural quantum* as an independently deployable artifact with high functional cohesion and its own static coupling, used as the unit of architectural change.

*Memgator application*: Memgator has two quanta by design (see `20260516-architectural-quanta.md`):

- **Quantum A** — `memgator-core`. Interceptor + Evaluator + Identity Layer + Cedar + Zen. Independently deployable as a library/binary.
- **Quantum B** — Supervisor. Implementable as `EmbeddedSupervisor` (same process as A in v1) or `RemoteSupervisor` (separately deployable). The facade is the seam.

The quantum count is deliberately small. Each additional quantum carries operational cost; new quanta should be justified by an ADR with evidence (scaling needs, independent evolution, different security posture).

### Tests for "is this really a quantum?"

1. Can it be deployed without the other?
2. Does it have its own scaling profile or failure model?
3. Does it have its own evolution trajectory (different release cadence, different team, different language even)?

If at least two are *no*, the candidate is a *component within a quantum*, not a quantum itself. The Identity Layer is such a component: it is its own concern (no LLM, different latency profile from the rest of the hot-path) but it is not deployable independently of the Interceptor.

---

## Evolutionary Pressures to Anticipate

Even with sacrificial design, some pressures are predictable and worth pre-positioning for:

- **Cost pressure on LLM use**. Distillation and adjudication are LLM-bound; their cost will scale with tenant traffic. Mitigation pre-positioned: JDM-based heuristics handle the common cases, LLM is the fallback.
- **Latency pressure from new policy domains**. New Cedar policy domains or new JDM tables will push hot-path latency upward. Mitigation pre-positioned: the budget is binding; new policies must demonstrate they fit before merge.
- **Regulatory pressure on audit**. Different tenants will require different retention and signing. Mitigation pre-positioned: audit is a separate stream with its own backend, swappable per deployment.
- **Multi-region pressure**. Trust Score caching and audit-store latency become first-order concerns when deployed across regions. Not pre-positioned in v1; will require a regional-deployment ADR when the scenario is real.
