# Memgator Glossary

Definitions of Memgator-specific terms and Memgator-specific uses of generic terms. Universally known terms (LLM, REST, JSON) are not included unless they have a Memgator-specific meaning.

---

**ACL — Anticorruption Layer.** A translation layer between Memgator's domain types and an external vendor SDK. Lives in `infrastructure/`. Required for every vendor dependency. See `20260516-anticorruption-layers-required.md`.

**ADR — Architecture Decision Record.** A markdown document recording a single architectural decision, its context, rationale, alternatives, and consequences. Immutable after acceptance; superseded by new ADRs.

**Agent Mesh.** AGT subsystem providing zero-trust agent identity (DIDs, signing, Trust Score).

**Agent OS.** AGT subsystem providing the security plane (Cedar policy engine, PII redaction, prompt-injection detection).

**Agent SRE.** AGT subsystem providing operational reliability (circuit breakers, supervision, observability pipeline).

**AGT — Agent Governance Toolkit.** Microsoft's open-source toolkit for AI agent governance. Memgator integrates AGT as an embedded library (not a sidecar). Composed of Agent OS, Agent Mesh, and Agent SRE.

**Audit Stream.** The no-loss observability channel that records every authorization, lifecycle, and trust decision. Distinct from telemetry. See `20260517-observability-audit-and-telemetry.md`.

**Backlog (HITL Backlog).** Queue of decisions routed to human reviewers (e.g. low-confidence promotions, low Trust Score writes). API in `memgator-core`; review UI in `memgator-premium`.

**Cedar.** AWS-developed policy language and engine for authorization. Used by Memgator (via AGT Agent OS) for binary authorization decisions on the hot-path. See `20260516-cedar-for-authorization.md`.

**CoALA.** Cognitive Architectures for Language Agents — the framework whose memory taxonomy (working / episodic / semantic / procedural) Memgator adopts.

**Connascence.** Page-Jones's taxonomy of coupling. See `references/responsibility-driven-design.md`.

**Consolidation.** Lifecycle operation that fuses near-duplicate episodic records and groups thematically related ones. See `references/domain.md`.

**Decay (Intelligent Decay).** Lifecycle operation that applies the U(M) formula and routes records below threshold ε to active forgetting.

**DID — Decentralized Identifier.** W3C-standard identifier for an agent. Issued by Agent Mesh. Tagged on every memory record.

**Distillation.** Lifecycle operation that uses schema-first LLM extraction to produce candidates for promotion from one stratum to a higher one.

**Episodic Memory.** CoALA stratum: time-stamped events and experiences. Default destination of authorized writes.

**Evaluator (Promotion Evaluator).** Hot-path component in Quantum A. Decides the destiny of an authorized, scored record (store / promote / purge / quarantine / escalate).

**Fitness Function.** Automated test that enforces an architectural characteristic. Examples in Memgator: hot-path latency p95 < 0.8 ms, no vendor SDK in domain, audit coverage ≥ 99%.

**Hot-Path.** The synchronous Interceptor → Evaluator pipeline that runs on every memory read/write. Constrained by a strict latency budget. See `20260516-hot-path-latency-budget.md`.

**HITL — Human-In-The-Loop.** Workflow involving human review for cases that automation cannot or should not decide.

**Identity Layer (Memory Identity Layer).** Hot-path component in Quantum A that resolves DIDs and Trust Scores. Outside the hot-path latency budget; has its own sub-budget.

**Interceptor (Memory Interceptor).** Hot-path component in Quantum A. Synchronous middleware that captures every memory operation and orchestrates Cedar, Zen, identity, and telemetry.

**JDM — Just-in-time Decision Model.** GoRules' rule format used by Zen Engine. Authoring is tenant-editable; policy lives in `specs/policies/jdm/`.

**ML-DSA-65.** NIST-standardized post-quantum signature algorithm. Supported by Agent Mesh; relevance to Memgator deferred to future ADR.

**OpenTelemetry / OTel.** Standard observability framework. Memgator's telemetry stream is OpenTelemetry-shaped.

**Procedural Memory.** CoALA stratum: rules, heuristics, learned procedures. Most stable stratum.

**Quantum (Architectural Quantum).** Independently deployable unit with high cohesion and its own static coupling boundary. Memgator has two: A (hot-path) and B (supervisor). See `20260516-architectural-quanta.md`.

**Quarantine.** Decision category. Record is accepted but isolated, not visible to reads until reviewed.

**Saliency.** Importance score assigned to a memory at creation. Component S_i of the U(M) formula.

**Semantic Memory.** CoALA stratum: facts and concepts abstracted from episodes.

**Sink (Telemetry / Audit Sink).** Implementation of the unified `ITelemetrySink` trait. Routes audit-class events to durable storage and telemetry-class events to the OTel pipeline.

**Supervisor (Consolidation Supervisor).** Quantum B's owner. Orchestrates the Consolidator, Distiller, Decay Monitor, and Conflict Adjudicator workers.

**Telemetry Stream.** The sampleable, OTel-shaped observability channel. Distinct from audit.

**Trust Score.** Integer 0–1000 assigned by Agent Mesh to each agent. Threshold 500 (default, tunable) blocks automatic promotion.

**U(M) — Utility Formula.** `U(M_i) = α · R_i + β · S_i + γ · V_i`. Determines whether a record survives intelligent decay.

**Working Memory.** CoALA stratum: short-lived single-turn context. Authorized by the Interceptor but not persisted by Memgator.

**Zen (Zen Engine).** GoRules' embedded decision engine. Handles business-logic scoring (JDM tables) for Memgator. Distinct from Cedar, which handles authorization. See `20260513-zen-engine-embedded.md`.
