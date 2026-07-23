---
cairn: spec
capability: tooling
status: current
---

# Tooling

Cairn needs no tooling. The structure is created and checked by reading the rules (see `GUIDE.md`). Optional reference ports live under `impl/<language>/`, one per language, none required. The bash port is two small scoped scripts, `impl/bash/init` and `impl/bash/verify`, plus a shared `common.sh`. A Claude Code skill wraps the same procedure.

### Requirement: Init scaffolds a root
`impl/bash/init [dir]` SHALL create `<dir>/cairn/` with empty `spec/`, `changes/`, and `log/` directories and SHALL NOT overwrite existing content.

#### Scenario: Fresh directory
- GIVEN a directory with no Cairn root
- WHEN `impl/bash/init` runs
- THEN `cairn/spec/`, `cairn/changes/`, and `cairn/log/` exist

### Requirement: Verify reports conformance
`impl/bash/verify [dir]` SHALL evaluate the conformance rules (CAIRN.md §8), print each violation with its rule id and reason, and exit non-zero when any violation is found. It SHALL NOT modify the tree.

#### Scenario: Conformant tree
- GIVEN a conformant Cairn root
- WHEN `impl/bash/verify` runs
- THEN it prints a conformant message and exits zero

### Requirement: Ports are optional
No port is required. Any agent SHALL be able to create and check a Cairn tree by reading the rules alone, with no tool in the loop.
