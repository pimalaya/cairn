---
cairn: spec
capability: activation
status: current
---

# Activation

Cairn applies by default when an agent's always-loaded instructions point at it. A single `AGENTS.md` holds the stanza. Per-tool files are thin pointers, so there is one source of truth.

### Requirement: Single source of activation
`AGENTS.md` SHALL contain the activation instructions. Per-tool files (`CLAUDE.md`, `.cursor/rules/*.mdc`, `.github/copilot-instructions.md`) SHALL only point at `AGENTS.md` and carry no independent instructions.

#### Scenario: Claude Code
- GIVEN a repository whose `CLAUDE.md` contains `@AGENTS.md`
- WHEN an agent loads its always-loaded instructions
- THEN it follows the Cairn stanza without any command

### Requirement: Transparent by default
An activated repository SHALL cause a Cairn-aware agent to propose, implement, fold the spec, and log as a normal part of its work, without a per-prompt command from the user.
