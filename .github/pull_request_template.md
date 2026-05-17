## What

<!-- One sentence: what does this PR do? -->


## Why

<!-- Why is this change needed? Link to issue if applicable. -->


## How

<!-- Brief description of the approach. For non-trivial changes, explain the design choices. -->


## Checklist

- [ ] Commits follow [Conventional Commits](https://www.conventionalcommits.org/) format
- [ ] `Co-Authored-By` trailer present if AI-assisted
- [ ] `cargo clippy --workspace --all-targets -- -D warnings` passes
- [ ] `cargo test --workspace` passes
- [ ] No vendor SDK imported in `domain/` or `application/`
- [ ] If `specs/contracts/` was modified: `CHANGELOG.md` updated and version bumped
- [ ] If a new dependency was added: ADR created or existing ADR referenced
- [ ] If architectural shape changed: ADR created

## AI Assistance

<!-- Delete the section that does not apply. -->

**This PR was human-authored.** No AI agent was involved.

**This PR was AI-assisted.** Agent(s) used:
- [ ] Claude Code (model: <!-- e.g. Sonnet 4.6 -->)
- [ ] OpenClaw
- [ ] Other: <!-- specify -->

<!-- Brief note on what the agent did vs what the human did, if relevant. -->

## Related

<!-- Links to ADRs, issues, other PRs. -->

- Fixes #
- Related ADR: `specs/architecture/adr/`
