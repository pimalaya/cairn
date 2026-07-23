---
cairn: log
change: bootstrap
landed: 2026-07-23
---

# Bootstrap the Cairn repository

Published the Cairn spec (`CAIRN.md`, v0.1.0 draft), `README.md`, and `GUIDE.md`, plus the activation surface (`AGENTS.md` with `CLAUDE.md`, Cursor, and Copilot pointers). Added an optional bash port as two scoped scripts (`impl/bash/init` and `impl/bash/verify`), a Claude Code skill wrapping them, tiered enforcement (a `Stop` hook and a git `pre-commit` hook), and dual MIT/Apache licences.

Spec updated: `tooling`, `activation`, `enforcement` (all ADDED). The repository now dogfoods Cairn on itself. This log entry and the `bootstrap` change are the first stones.
