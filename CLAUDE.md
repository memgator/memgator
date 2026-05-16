# Memgator — Project Context for AI Agents

> This file is loaded automatically by Claude Code (and similar agentic tools)
> at the start of every session. Keep it short, factual, and stable.
> Volatile decisions live in `specs/architecture/adr/`, not here.

---

## Identity

Memgator is the **open-source core** of a governance and promotion layer for
agent memory. It is **not** a memory store, **not** an ontology service, and
**not** a generic rules engine — it orchestrates lifecycle transitions
(consolidation, distillation, intelligent decay) between memory strata
defined by the CoALA framework.

The private SaaS GUI lives in a separate repo (`memgator-premium`) and must
**not** be referenced from this codebase. The core does not know premium exists.

---

## Workspace Layout (Sibling Repos)

This repository is one of three living side-by-side in a developer workspace:

```
~/mg/                          (or wherever the human keeps them)
├── memgator/                  ← YOU ARE HERE — public, open-source core
├── memgator-internal/         ← private — planning, .kiro, specs drafts, skills
└── memgator-premium/          ← private — SaaS GUI on top of the core
```

The three repos are **independent Git repositories**. They are not submodules,
not workspaces, and not linked at the build level. Code in this repo must
never `use` or `import` anything from the sibling repos.

**Access from this repo to siblings**: AI agents running inside `memgator/`
should assume they have access only to files under `memgator/`. References
in this document to `../memgator-internal/...` are for the human reader's
benefit, so they can locate context that lives outside this repo. If an
agent genuinely needs content from a sibling repo (e.g. a skill, a draft
spec), it should ask the human to either invoke it from the parent directory
or paste the relevant content into the conversation.

---

## Repository Layout

```
memgator/
├── compose.infra.yml       # Third-party infra for local dev (Qdrant, OTel)
├── compose.agents.yml      # Optional: agent runtime orchestration
├── dev-env/                # Local config (qdrant, otel, fixtures)
├── rust/                   # Cargo workspace root lives here
│   ├── Cargo.toml          # Virtual workspace
│   ├── core/memgator/      # The library crate
│   ├── adapters/openclaw/  # Adapter for the OpenClaw agent client
│   └── docker/             # Dockerfile.dev for the sandbox image
├── specs/                  # PUBLIC specs only
│   ├── architecture/adr/   # Architecture Decision Records (the public subset)
│   ├── contracts/          # OpenAPI, AsyncAPI, JSON Schema (source of truth)
│   └── policies/           # Cedar + JDM reference policies (skeletons only)
└── tests/
    ├── fitness/            # Architectural fitness functions
    ├── fixtures/
    └── integration/
```

The full set of ADRs, sprint specs (`.kiro`), product vision, and backlog
live in `../memgator-internal/` and are not synced here. Only ADRs explicitly
flagged `Visibility: public-ready` are mirrored into `specs/architecture/adr/`.

---

## Build, Test, Lint

All Rust commands run from `rust/`:

```bash
cargo build --workspace
cargo test  --workspace
cargo clippy --workspace --all-targets -- -D warnings
cargo fmt   --all -- --check
```

For the Docker sandbox used by AI coding agents (script lives in
`../memgator-internal/scripts/sandbox-coder.sh`, not in this repo):

```bash
../memgator-internal/scripts/sandbox-coder.sh
```

Fitness functions (architectural guards) live under `tests/fitness/` and must
pass in CI before merge. They cover: hot-path latency budgets, module cycle
detection, audit-log coverage, Cedar violation rate, no-vendor-in-domain.

---

## Conventions

- **Rust edition**: 2021 (set in workspace `Cargo.toml`).
- **Module boundaries**: each component (Interceptor, Evaluator, Supervisor,
  Identity) is its own crate or module with an explicit public interface.
  No cross-crate access to internal types.
- **External dependencies**: every third-party SDK (Cedar, Zen Engine, vector
  DB clients, identity providers) sits behind an anticorruption layer in
  `rust/core/memgator/src/infrastructure/`. Business logic never imports a
  vendor SDK directly. See ADR on anticorruption layers.
- **Contracts are source of truth**: `specs/contracts/memgator-api.yaml`,
  `memgator-events.async.yaml`, and `memory-schema.json` are authoritative.
  Code is generated or hand-written *from* them, never the other way around.
- **Commits**: Conventional Commits (`feat:`, `fix:`, `chore:`, `docs:`,
  `refactor:`, `test:`). Scope optional but encouraged
  (`feat(interceptor): ...`).
- **Branches**: `main` is protected. Work in `feat/<slug>` or `fix/<slug>`
  branches; PRs require fitness checks + at least one human review for
  changes outside `tests/` and `docs/`.

---

## Rules for AI Agents Working in This Repo

These are **hard constraints**. Violating any of them is a stop-the-line event.

1. **Never modify `specs/contracts/` without opening an explicit PR that
   updates `specs/contracts/CHANGELOG.md` and bumps the contract version.**
   Contracts are consumed by downstream code and external clients.

2. **Never introduce a direct dependency on a vendor SDK from inside
   `rust/core/memgator/src/domain/` or `src/application/`.** Vendor SDKs
   are only allowed inside `src/infrastructure/` behind an adapter.

3. **Never invoke an LLM inside the synchronous hot-path** (Interceptor →
   Cedar → Zen evaluation). LLM use is restricted to async workers
   (Consolidator, conflict adjudicator, distiller).

4. **Never reach across to sibling repos.** If a request seems to require
   reading or writing `../memgator-internal/` or `../memgator-premium/`,
   stop and ask the human.

5. **Never delete or rewrite an ADR.** Decisions are immutable. Supersede
   them with a new ADR that links the previous one.

6. **Before suggesting a new dependency**, check `Cargo.toml` to confirm
   it isn't already provided by an existing crate, and document the choice
   in an ADR if it changes architectural shape.

---

## Where to Find Things

| You need to know about... | Look at...                                            |
| ------------------------- | ----------------------------------------------------- |
| Why a decision was made   | `specs/architecture/adr/` (or ask for internal ADRs)  |
| Public API shape          | `specs/contracts/memgator-api.yaml`                   |
| Event schemas             | `specs/contracts/memgator-events.async.yaml`          |
| Memory record shape       | `specs/contracts/memory-schema.json`                  |
| Authorization rules       | `specs/policies/cedar/`                               |
| Scoring / lifecycle rules | `specs/policies/jdm/`                                 |
| Domain model & glossary   | `rust/core/memgator/src/domain/` (rustdoc)            |
| Architectural skill       | `../memgator-internal/skills/memgator-architect/`     |

The `memgator-architect` skill is the authoritative source for *how to
design* memgator (methodology, fitness functions, anti-patterns). This
CLAUDE.md is the local map of *this* repo. The two are complementary.

---

## When in Doubt

Ask the human. Do not invent contracts, policies, or architectural shifts.
The cost of asking is one round-trip; the cost of an incorrect commit is
much higher because every change here is public.
