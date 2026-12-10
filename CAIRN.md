# The Cairn Specification

**Version:** 0.2.0 (draft). **License:** MIT OR Apache-2.0.

Cairn keeps three things next to the code, in plain Markdown: a **spec** (what the system does today), **changes** (proposals for work in flight) and a **log** (dated history of what landed). No tooling is required: an agent, human or AI, creates and checks everything by reading this file. Requirement words follow RFC 2119.

> **The forcing rule.** A change that affects behaviour is not done until its delta is folded into the spec and a log entry is written.

## 1. Root and layout

The root is the nearest ancestor of the working directory holding a `cairn/` directory or a `cairn.toml` file, found by walking up as git finds `.git`. Nested folders inherit the nearest root; a monorepo MAY have one root per package. Tools MUST resolve the root by walk-up, never from a fixed location.

```
cairn/
  spec/<capability>.md       current truth, one file per capability
  changes/<id>/proposal.md   required
  changes/<id>/tasks.md      required
  changes/<id>/delta.md      optional
  changes/archive/<id>/      landed changes
  log/YYYY-MM-DD-<id>.md     one entry per landed change
```

Identifiers (`<capability>`, `<id>`) are kebab-case: `[a-z0-9][a-z0-9-]*`.

`cairn.toml` is optional. All keys, with their defaults:

```toml
base = "cairn"          # directory holding spec/ changes/ log/
spec = "spec"           # sub-paths under base
changes = "changes"
log = "log"
require_delta = false   # if true, every change MUST carry a delta.md
spec_version = "0.2.0"  # version of this specification the repo targets
```

## 2. Artifacts

Every Markdown file under the base MUST open with YAML frontmatter whose `cairn:` key is one of `spec`, `change`, `tasks`, `delta`, `log`. Prose under the base follows the host project's style rules.

**Spec**, spec/<capability>.md:

```markdown
---
cairn: spec
capability: discovery
status: current
---

# Discovery

Free prose overview.

### Requirement: Root resolution
The system SHALL resolve the root by walking up to the nearest marker.

#### Scenario: Nested working directory
- GIVEN a `cairn/` directory at the repository root
- WHEN a tool starts three folders deep
- THEN it resolves that `cairn/` as the root
```

A spec file holds current behaviour only, no history and no rationale. It grows by accretion, one landed delta at a time; do not backfill a whole system up front. Agents read the whole spec, so keep it short: a capability file SHOULD stay under 10,000 characters, a paragraph under 600, and the whole spec under 40,000 (about 10,000 tokens). Past that, tighten the prose before splitting capabilities.

**Change**, changes/<id>/proposal.md:

```markdown
---
cairn: change
id: dedicated-base-dir
status: active        # draft | active | landed | abandoned
created: 2026-07-23
---

# Use a dedicated base directory

## Why
`docs/` collides with documentation generators.

## What
Default the base to `cairn/`, configurable in `cairn.toml`.
```

Status: `draft` proposed, `active` accepted and in progress, `landed` folded and logged, `abandoned` closed without landing.

**Tasks**, changes/<id>/tasks.md: frontmatter `cairn: tasks` and `change: <id>`, then a checklist (`- [ ] step`).

**Delta**, changes/<id>/delta.md: frontmatter `cairn: delta` and `change: <id>`, then no level-2 heading but these three, any of them omitted:

```markdown
## ADDED Requirements
### Requirement: Base override
The system SHALL read the base from `cairn.toml` when present.

## MODIFIED Requirements
### Requirement: Root resolution
The system SHALL also treat `cairn.toml` as a root marker.

## REMOVED Requirements
### Requirement: Fixed docs location
```

Requirement names under MODIFIED and REMOVED MUST match the spec at land time.

**Log**, log/YYYY-MM-DD-<id>.md: frontmatter `cairn: log`, `change: <id>`, `landed: <date>`, then what landed and which capabilities moved. Entries are immutable: a correction is a new entry. A CHANGELOG.md, when kept, is a release roll-up over the log.

## 3. Lifecycle

1. **Propose.** For non-trivial work, write proposal.md, tasks.md and, if the spec will move, delta.md. A reviewer checks intent before code exists. A trivial fix MAY skip to landing.
2. **Implement.** Keep tasks.md current.
3. **Land.** Fold the delta into the spec (append ADDED, replace MODIFIED, delete REMOVED), write the log entry, set `status: landed`. The folder SHOULD then move to changes/archive/, so that changes/ lists only work in flight.

## 4. Conformance

A tree is conformant when these rules hold. Everything else (prose, ordering, extra files, capability granularity, the size recommendations of §2) is free.

| ID | Rule |
| --- | --- |
| C1 | A root is discoverable by walk-up. |
| C2 | The base contains spec/, changes/ and log/. |
| C3 | Every Markdown file under the base has a valid `cairn:` type. |
| C4 | Every folder in changes/ and changes/archive/ has proposal.md (with `id`, `status`, `created`) and tasks.md. |
| C5 | Every capability and change id matches `[a-z0-9][a-z0-9-]*`. |
| C6 | A delta.md has no level-2 heading other than the three of §2. |
| C7 | Every landed change has a log/YYYY-MM-DD-<id>.md entry. |
| C8 | Every log file is named YYYY-MM-DD-<id>.md. |
| C9 | With `require_delta = true`, every non-abandoned change has a delta.md. |

Checking is read-only and reports each violation with its rule ID, file and reason. C7 confirms that the entry exists, not that the delta was folded correctly: that stays the author's judgement. Optional reference ports under impl/<language>/ run C1 to C9 (`verify`) and create the scaffold (`init`); none is required.

## 5. Activation

An agent follows Cairn by default when its always-loaded instructions say so. The host repository's AGENTS.md carries the stanza; per-tool files only point at it (CLAUDE.md holds `@AGENTS.md`, .cursor/rules/ and .github/copilot-instructions.md refer to AGENTS.md). The stanza tells the agent, without being asked, to:

- read this specification in full, then the whole spec of the repository;
- read changes and log entries only when the task needs them;
- propose, land and check as in §3 and §4.

Enforcement is optional: a Claude Code `Stop` hook or a git pre-commit hook can run a verifier and block on violations.

## 6. Versioning

SemVer. A repository MAY pin `spec_version` in `cairn.toml`. Clarifications bump the minor version; a change that can make a conformant tree non-conformant bumps the major version.
