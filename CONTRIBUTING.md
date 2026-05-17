# Contributing to Memgator

## Branch Strategy

Memgator uses **trunk-based development** (GitHub Flow). There is one long-lived branch:

- **`main`** — always green, always deployable. Protected: all changes arrive via pull request with CI passing.

### Branch naming

```
<type>/<slug>
```

Where `<type>` is one of:

| Type       | When to use                                              |
| ---------- | -------------------------------------------------------- |
| `feat`     | New functionality or capability                          |
| `fix`      | Bug fix                                                  |
| `refactor` | Code restructuring without behaviour change              |
| `docs`     | Documentation only                                       |
| `chore`    | Build, CI, dependency updates, housekeeping              |
| `test`     | Adding or fixing tests                                   |

The `<slug>` is a short, lowercase, hyphenated description: `feat/cedar-acl-adapter`, `fix/decay-monitor-panic`, `docs/adr-llm-async`.

### Branch lifetime

Branches should be short-lived — ideally merged within a few days. Long-lived branches accumulate merge conflicts and signal scope creep. If a branch lives longer than a week, consider splitting the work.

### Releases

Releases are cut from `main` by tagging: `v0.1.0`, `v0.2.0`, etc. There are no `release/*` or `hotfix/*` branches. If maintenance of an older release is needed in the future, a `release/v0.x` branch will be created at that time.

---

## Commit Messages

Follow [Conventional Commits](https://www.conventionalcommits.org/):

```
<type>(<scope>): <subject>

<body>

<trailers>
```

- **type**: same as branch types above.
- **scope**: optional but encouraged. Use component names: `interceptor`, `evaluator`, `supervisor`, `identity`, `cedar`, `zen`, `contracts`, `ci`.
- **subject**: imperative mood, lowercase, no period. Under 72 characters.
- **body**: optional. Explain *why*, not *what* (the diff shows what).
- **trailers**: `Co-Authored-By`, `Refs`, `Fixes #N`.

### AI attribution

When an AI agent generates or substantially modifies code, the commit must include a `Co-Authored-By` trailer identifying the agent and model:

```
feat(interceptor): add Cedar ACL adapter

Implement the IPolicyEngine trait backed by Cedar via AGT Agent OS.
Wraps cedar_policy::Authorizer behind the anticorruption layer.

Co-Authored-By: Claude Sonnet 4.6 <noreply@anthropic.com>
```

For OpenClaw or other agents, use their respective attribution format. The trailer is **not optional** — it is part of the project's audit trail.

---

## Pull Request Workflow

### For human contributors

1. Create a branch from `main`: `git checkout -b feat/my-feature`.
2. Make commits following the conventions above.
3. Push and open a PR. Fill out the PR template.
4. CI must pass. At least one human review is required when `required_approving_review_count` is raised above 0.
5. Squash-merge into `main`. Delete the branch.

### For AI coding agents (Claude Code, OpenClaw)

AI agents follow the **same workflow** as humans, with these additional rules:

1. **Always work on a branch, never on `main`.** The branch protection enforces this, but the agent should not attempt to push to `main` directly.

2. **Create the branch yourself.** Agents are expected to run:
   ```bash
   git checkout -b feat/<slug>
   ```

3. **Commit with attribution.** Claude Code does this by default. For other agents, ensure the `Co-Authored-By` trailer is present.

4. **Push and open the PR.** Agents can use `gh pr create` to open the PR. The PR body must follow the template and declare the agent that generated the change.

5. **Do not merge your own PR.** The human reviews and merges. Even if the CI passes and the human has approved, the merge action is the human's.

6. **Respect the hard stops in `CLAUDE.md`.** If a change touches `specs/contracts/`, the PR must update `CHANGELOG.md`. If a change introduces a new dependency, an ADR is required. If in doubt, ask.

### AI agent branch naming

AI agents use the same `<type>/<slug>` convention. There is no separate `ai/` prefix — the agent is identified in the commit trailer, not in the branch name. This keeps the branch namespace clean and avoids questions about "who owns this branch."

---

## Code Review

### What reviewers check

- Does the change respect component boundaries (SRP, ACL discipline)?
- Does it stay within the hot-path latency budget or the async SLO?
- Are fitness functions passing?
- Is there an ADR if the change affects architectural shape?
- Is AI attribution present when applicable?

### Reviewing AI-generated code

AI-generated code receives the **same scrutiny** as human-written code. The `Co-Authored-By` trailer is a signal to the reviewer, not a pass. Common things to watch for in AI-generated code:

- Hallucinated APIs or crate names that don't exist.
- Patterns that look correct but miss project-specific conventions (e.g., importing a vendor SDK in domain code).
- Over-abstraction or premature generalization.
- Missing or incorrect error handling.

---

## Filing Issues

Use GitHub Issues for bugs, feature requests, and architectural questions. Label conventions:

- `bug` — something is broken.
- `enhancement` — new feature or improvement.
- `architecture` — needs an ADR or architectural discussion.
- `good first issue` — suitable for new contributors.
- `ai-generated` — the issue was filed by an AI agent (for traceability).

---

## License

By contributing to Memgator, you agree that your contributions will be licensed under the same license as the project (see `LICENSE`).
