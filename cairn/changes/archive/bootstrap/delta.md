---
cairn: delta
change: bootstrap
---

## ADDED Requirements

### Requirement: Init scaffolds a root
`impl/bash/init` creates a `cairn/` root with empty `spec/`, `changes/`, and `log/`.

### Requirement: Verify reports conformance
`impl/bash/verify` evaluates the conformance rules read-only and exits non-zero on violations.

### Requirement: Ports are optional
No port is required. An agent can create and check a Cairn tree by reading the rules alone.

### Requirement: Single source of activation
`AGENTS.md` holds the activation stanza. Per-tool files only point at it.

### Requirement: In-loop enforcement
A `Stop` hook runs `impl/bash/verify --block` and blocks on violations.

### Requirement: Tool-agnostic enforcement
A git `pre-commit` hook runs `impl/bash/verify` and aborts non-conformant commits.
