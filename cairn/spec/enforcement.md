---
cairn: spec
capability: enforcement
status: current
---

# Enforcement

Enforcement is optional and tiered. An in-loop Claude Code `Stop` hook lets an agent self-correct. A tool-agnostic git hook backstops every author. Both call the same read-only verifier, and neither is required.

### Requirement: In-loop enforcement
A `Stop` hook in the repository's `.claude/settings.json` SHALL run `impl/bash/verify --block` and, on violations, block completion and feed the violation report back to the agent.

#### Scenario: Agent forgets to log
- GIVEN a change was implemented but no log entry was written
- WHEN the agent tries to finish its turn
- THEN the Stop hook blocks and reports the missing entry

### Requirement: Tool-agnostic enforcement
A git `pre-commit` hook (enabled via `core.hooksPath`) SHALL run `impl/bash/verify` and abort the commit when the tree is non-conformant, regardless of which agent or human produced the change.

#### Scenario: Non-conformant commit
- GIVEN a repository with `core.hooksPath` set to `hooks`
- WHEN a commit is attempted on a non-conformant tree
- THEN the commit is aborted with the violation report
