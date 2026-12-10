---
cairn: delta
change: concise-spec
---

## ADDED Requirements

### Requirement: Reading order
The activation stanza SHALL tell the agent to read CAIRN.md in full, then the whole spec of the repository, and to read changes and log entries only when the task needs them.

#### Scenario: New session
- GIVEN a host repository with a Cairn root
- WHEN an agent starts a task
- THEN it has read CAIRN.md and every spec file, and no log entry

## MODIFIED Requirements

### Requirement: Verify reports conformance
`impl/bash/verify [dir]` SHALL evaluate the conformance rules (CAIRN.md §4), print each violation with its rule id and reason, and exit non-zero when any violation is found. It SHALL NOT modify the tree.

#### Scenario: Conformant tree
- GIVEN a conformant Cairn root
- WHEN `impl/bash/verify` runs
- THEN it prints a conformant message and exits zero
