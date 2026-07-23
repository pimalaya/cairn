---
cairn: change
id: bootstrap
status: landed
created: 2026-07-23
---

# Bootstrap the Cairn repository

## Why
Cairn needs a home: the normative spec, an activation surface any AI can adopt, optional reference ports, tiered enforcement, and licences. It should also dogfood itself, so the repository is its own worked example.

## What
Publish `CAIRN.md` (the spec, v0.1.0 draft), `README.md`, and `GUIDE.md`. Add the activation files (`AGENTS.md` plus `CLAUDE.md`, Cursor, and Copilot pointers). Provide an optional bash port as two scoped scripts, `impl/bash/init` and `impl/bash/verify`, and a Claude Code skill wrapping them. Add tiered enforcement (a `Stop` hook and a git `pre-commit` hook), dual MIT/Apache licences, and a dogfooded `cairn/` root describing the `tooling`, `activation`, and `enforcement` capabilities.
