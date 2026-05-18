# Memgator Domain Reference

The *what* of Memgator. For the *why* of any boundary or constraint, see the ADRs.

## CoALA Memory Strata

Memgator adopts the CoALA framework's taxonomy of agent memory. Records in Memgator are always tagged with a stratum.

- **Working memory** — short-lived context for a single agent turn or transaction. Not persisted by Memgator; passes through the Interceptor for authorization but is not subject to lifecycle operations.
- **Episodic memory** — time-stamped events and experiences. The default destination of authorized writes. Subject to consolidation, distillation, and decay.
- **Semantic memory** — facts and concepts abstracted from episodes. Promoted into this stratum via distillation. Stable, infrequently updated.
- **Procedural memory** — rules, heuristics, learned procedures. Promoted from semantic via additional distillation when patterns of use are detected. Most stable stratum.

Promotion flows *upward* (episodic → semantic → procedural). Decay flows *downward* (procedural and semantic stay; episodic ages and may be archived or summarized).

## Lifecycle Operations

Three async operations owned by Quantum B (`memgator-supervisor`). See `20260516-memory-lifecycle-operations.md`.

### Consolidation

Triggered by similarity signals between episodic records. Fuses near-duplicates, groups thematically related records, and resolves conflicts using JDM-based strategies (recency, source priority). When JDM cannot resolve, the case escalates to the Conflict Adjudicator.

Owner: Consolidator worker.

### Distillation

Triggered by saliency or frequency thresholds. Uses schema-first LLM extraction to produce candidates for promotion to a higher stratum. The schema is provided by the calling application — Memgator does not define what counts as semantic knowledge for a specific tenant.

Owner: Distiller worker.

### Intelligent Decay

Each memory record receives a composite utility score U(M). Records whose utility drops below threshold ε are flagged for active forgetting: archive, delete, or compact-summary, depending on JDM policy.

Owner: Decay Monitor worker.

## The Utility Formula U(M)

For each memory record M_i:

```
U(M_i) = α · R_i + β · S_i + γ · V_i
```

Where:

- **R_i** — *recency*. Exponential decay over time since last access.
- **S_i** — *saliency*. Assigned at creation by the Promotion Evaluator. Reflects how important the record was deemed when written.
- **V_i** — *value of use*. Historical read frequency × downstream impact. Updated on each access.
- **α, β, γ** — weights, tenant-configurable via JDM.
- **ε** — the threshold below which active forgetting fires. Tenant-configurable via JDM.

Initial values for α, β, γ, ε are provisional and to be calibrated against empirical data. They live in `specs/policies/jdm/decay-defaults.json`.

## Decision Categories

The Promotion Evaluator produces decisions in one of these categories. The exact representation in code is determined during implementation; the categories themselves are part of the domain.

- **Store** — accept the write into its stated stratum.
- **Promote(target_stratum)** — accept the write and promote to a higher stratum.
- **Purge** — refuse the write outright (e.g., policy violation).
- **Quarantine(reason)** — accept but isolate pending review. Not visible to subsequent reads until reviewed.
- **EscalateHuman** — route to the HITL backlog for explicit human decision.

Every decision generates an audit event. See `20260517-observability-audit-and-telemetry.md`.

## Identity and Trust

Every record carries the DID of the agent that originated it. Trust Score (0–1000) is fetched from Agent Mesh and cached locally with short TTL.

- Trust Score < 500 blocks automatic promotion to organizational semantic memory; affected records route to the HITL backlog instead. Threshold tunable per tenant via JDM.
- The exact algorithm for Trust Score evolution lives in Agent Mesh, not in Memgator. Memgator is a consumer.

## Memory Sharing (Forthcoming)

A *Memory Sharing Protocol* and a special *memory object* type are currently being designed. When that work lands, both the lifecycle ADR and parts of this reference will be superseded. Treat any current statement about cross-agent or cross-tenant sharing as provisional until the protocol is published.

## What Memgator Is Not

Stated explicitly to avoid scope creep:

- **Not a memory store**. It governs access to memory stored elsewhere (vector DBs, graph DBs, document stores). It tags, decides, and orchestrates; it does not own the bytes.
- **Not an ontology service**. It does not maintain knowledge graphs or formal taxonomies beyond the CoALA strata.
- **Not a generic rules engine**. Zen Engine handles JDM, but the rules themselves are Memgator-specific and follow Memgator's domain semantics.
- **Not an LLM provider**. LLMs are consumed via `ILlmProvider`; Memgator does not host models.
- **Not an identity provider**. Agent Mesh owns identity; Memgator consumes it.
