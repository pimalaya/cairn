---
name: cairn
description: Follow and enforce the Cairn convention in this repository. Keep a living spec, reviewable change proposals, and a dated log. Use when starting, implementing, or landing work, or when asked to create or check Cairn structure.
---

# Cairn

This repository follows **Cairn** (see `CAIRN.md`, `GUIDE.md`, and `AGENTS.md`). Keep the spec, changes, and log current as a normal part of doing the work. The user does not need to ask, and no tool is required. You create and check the structure by reading and following the rules yourself.

## Locate the root
Walk up from your working directory to the nearest `cairn/` directory or `cairn.toml`. If none exists and substantive work is starting, create `cairn/{spec,changes,log}` at the repository root.

## Propose, before non-trivial work
Create `cairn/changes/<id>/` (kebab-case id):

- `proposal.md`: *why* and *what*. Frontmatter: `cairn: change`, `id`, `status: active`, `created`.
- `tasks.md`: the checklist. Frontmatter: `cairn: tasks`, `change`.
- `delta.md`: what moves in the spec. Frontmatter: `cairn: delta`, `change`. Body uses only `## ADDED Requirements`, `## MODIFIED Requirements`, `## REMOVED Requirements`, with `### Requirement:` and `#### Scenario:` under them.

Pause for the human to review intent **before** writing code. A trivial fix may skip straight to landing.

## Implement
Do the work. Keep `tasks.md` checked off.

## Land, never skip
1. Fold the delta into `cairn/spec/<capability>.md`: append ADDED, replace MODIFIED, delete REMOVED. A capability file holds current truth only, with no history.
2. Append `cairn/log/YYYY-MM-DD-<id>.md`. Frontmatter: `cairn: log`, `change`, `landed`. Log entries are immutable.
3. Set the change `status: landed`. Optionally move its folder to `cairn/changes/archive/`.

The forcing rule: **a change that affects behaviour is not done until the spec is folded and the log entry is written.**

## Check by reading
Before finishing, verify the structure yourself against the rules in `CAIRN.md` §8 (the checklist is spelled out in `GUIDE.md` § Check): a discoverable root, `spec/ changes/ log/` present, every file carrying a valid `cairn:` type, each change having `proposal.md` and `tasks.md`, kebab-case names, literal delta headings, and a dated log entry for every landed change. Everything outside those rules is free.

Optional bash ports exist at `impl/bash/init` and `impl/bash/verify` for CI or a quick command, but they are never required. Reading the rules is the primary path.
