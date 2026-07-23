# The Cairn Specification

**Version:** 0.1.0 (draft)
**Status:** living
**License:** MIT OR Apache-2.0

> A cairn is a stack of stones that both *marks the current trail* and *is built from every stone laid before it*. This convention is the same idea for a codebase: a living description of what the system does today, standing on an honest record of every change that got it there.

Cairn is a **language- and tool-agnostic convention** for keeping three things next to your code:

1. a **spec**: the current truth, what the system does today.
2. **changes**: reviewable proposals for in-flight work.
3. a **log**: an honest, dated history of what has landed.

Cairn is *plain text and a discipline*. It requires no runtime, no package manager, and no mandatory tooling. Any agent (human or AI) that can read and write Markdown can follow it. Tooling, when it exists, is **read-only**. The write side, which is ambiguous and judgement-heavy, is done by the author. The read side, which is mechanical, is left to reporters that anyone can build in any language.

---

## 1. Why three artifacts

Most projects keep at most a *journal*: a retrospective, append-only record of what happened (changelogs, commit history, "done" notes). A journal is honest by construction, because history cannot rot once it has happened. But it forces every reader to replay the whole thing in their head to reconstruct the *present*.

Cairn adds the two things a journal lacks:

- a **spec**, which is the journal folded forward into a single current-truth document, kept up to date so no replay is needed.
- a **change**, which is *prospective*. It is written and reviewed **before** the work, so intent can be checked before code exists.

The spec is the only artifact that can rot, because it must be actively maintained. The **forcing rule** below is what keeps it alive.

> **The forcing rule.** A change that affects behaviour is not *done* until its delta has been folded into the spec and an entry has been appended to the log.

---

## 2. Terminology

| Term           | Meaning                                                              |
| -------------- | ------------------------------------------------------------------- |
| **root**       | the directory under which all Cairn artifacts for a tree live       |
| **base**       | the directory holding `spec/`, `changes/`, `log/` (default `cairn/`)|
| **spec**       | the set of capability files describing current truth                |
| **capability** | a coherent slice of behaviour, one spec file                        |
| **change**     | a proposal folder describing one unit of in-flight work             |
| **delta**      | the part of a change stating what it ADDS/MODIFIES/REMOVES in spec  |
| **log entry**  | a dated record of one landed change                                 |
| **land**       | to complete a change: fold its delta into spec, append a log entry  |

Requirement wording follows RFC 2119: **MUST/SHALL**, **SHOULD**, **MAY**.

---

## 3. The root and discovery

A Cairn **root** is the nearest ancestor directory that contains **either** a `cairn/` directory **or** a `cairn.toml` file.

Discovery walks **up** from the current working directory and stops at the first match. This is exactly like `git` finding `.git`, `.editorconfig` honouring `root = true`, or a build tool finding `Cargo.toml` or `package.json`.

- There is **one root per tree branch**. Nested folders inherit the nearest root. No Cairn structure is created per-folder.
- A **monorepo MAY** define multiple roots (for example one per package). The nearest marker wins, so a package-level root overrides a repo-level one.
- Tools and agents **MUST** resolve the root by walk-up and **MUST NOT** assume a fixed absolute location.

### `cairn.toml` (optional)

The marker file is optional configuration. When absent, defaults apply. When present, it MAY set:

```toml
# cairn.toml: all keys optional, values shown are the defaults
base = "cairn"            # directory holding spec/ changes/ log/
spec = "spec"             # sub-path under base
changes = "changes"       # sub-path under base
log = "log"               # sub-path under base
require_delta = false     # if true, every change MUST carry a delta.md
spec_version = "0.1.0"    # version of this specification the repo targets
```

To adopt Cairn inside an existing `docs/` tree, set `base = "docs/cairn"` or any path. **Location is configuration, never hard-coded convention.** This is why Cairn does not take `docs/` by default: it is already owned by documentation generators in many repositories.

---

## 4. Directory layout

Default layout, with no `cairn.toml` needed:

```
<root>/
  cairn/
    spec/                     # current truth, one file per capability
      <capability>.md
    changes/                  # in-flight proposals, one folder per change
      <change-id>/
        proposal.md           # required
        tasks.md              # required
        delta.md              # optional (required if require_delta = true)
      archive/                # landed change folders are moved here (optional)
    log/                      # dated history, one file per landed change
      YYYY-MM-DD-<change-id>.md
```

Identifiers (`<capability>`, `<change-id>`) are lowercase **kebab-case**: `[a-z0-9][a-z0-9-]*`.

---

## 5. Artifacts

Every Cairn Markdown file **MUST** begin with YAML frontmatter carrying a `cairn:` key naming its type. This single field is what lets a dumb reader classify any file without heuristics.

### 5.1 Spec, current truth

One file per capability at `spec/<capability>.md`.

```markdown
---
cairn: spec
capability: discovery
status: current
---

# Discovery

Prose overview of the capability (free-form).

### Requirement: Root resolution
The system SHALL resolve the Cairn root by walking up to the nearest marker.

#### Scenario: Nested working directory
- GIVEN a `cairn/` directory at the repository root
- WHEN a tool starts three folders deep
- THEN it resolves the repository-root `cairn/` as the root
```

- A capability file describes **current behaviour only**. It carries no history and no rationale for past decisions, which live in the log.
- Requirements use `### Requirement: <name>`. Scenarios use `#### Scenario: <name>`. Everything else in the file is free prose.
- The spec **grows by accretion**. Do **not** backfill an entire system up front. Let each landed change contribute its delta.

### 5.2 Change, a proposal

One folder per change at `changes/<change-id>/`.

**`proposal.md`** (required):

```markdown
---
cairn: change
id: dedicated-base-dir
status: active            # draft | active | landed | abandoned
created: 2026-07-23
---

# Use a dedicated base directory

## Why
`docs/` collides with documentation generators in many repositories.

## What
Default the Cairn base to a dedicated `cairn/` directory, configurable via
`cairn.toml`.
```

**`tasks.md`** (required), a plain checklist:

```markdown
---
cairn: tasks
change: dedicated-base-dir
---

- [x] Define default base directory
- [ ] Document `cairn.toml` override
- [ ] Update verifier
```

**`delta.md`** (optional, required when `require_delta = true`). It states the change against the spec using the delta grammar (§6).

Change `status` values:

| status      | meaning                                        |
| ----------- | ---------------------------------------------- |
| `draft`     | proposed, not yet accepted                     |
| `active`    | accepted, work in progress                     |
| `landed`    | complete, delta folded and log entry written   |
| `abandoned` | closed without landing                         |

### 5.3 Log, history

One file per landed change at `log/YYYY-MM-DD-<change-id>.md`. The date prefix makes entries naturally sortable.

```markdown
---
cairn: log
change: dedicated-base-dir
landed: 2026-07-23
---

# Use a dedicated base directory

Defaulted the base to `cairn/`, added the `cairn.toml` override. Spec updated:
`discovery` (MODIFIED: base resolution).
```

Log entries are **immutable** once written. Corrections are new entries, never edits.

### 5.4 Relationship to CHANGELOG

A delta and a `CHANGELOG.md` are not the same thing, and Cairn replaces neither. They sit on different axes:

- A **delta** operates on the *spec* (requirements) and answers "how does the truth move?" It is prospective and **transient**. Once folded into the spec it is discarded or archived.
- A **CHANGELOG** operates on the *shipped product* (user-facing notable changes), is grouped by release, and is permanent and append-only.

The categories rhyme (Keep-a-Changelog's Added/Changed/Removed resemble Cairn's ADDED/MODIFIED/REMOVED), but a delta changes *requirements in the spec* while a changelog describes *behaviour as shipped*.

The clean mapping has three parts. The **delta feeds the spec**. The **log is the permanent, per-change, dated record**. A **`CHANGELOG.md` is a release-scoped roll-up derived from the log**: group the log entries since the last release, categorise them, and that is your changelog. Cairn does not generate the changelog. It gives it a structured upstream.

---

## 6. Delta grammar

A delta states, in a single file, everything a change does to the spec. It uses exactly three top-level sections. Any MAY be omitted:

```markdown
---
cairn: delta
change: dedicated-base-dir
---

## ADDED Requirements
### Requirement: Base override
The system SHALL read the base directory from `cairn.toml` when present.

#### Scenario: Custom base
- GIVEN `base = "docs/cairn"` in `cairn.toml`
- WHEN a tool resolves artifacts
- THEN it reads them under `docs/cairn/`

## MODIFIED Requirements
### Requirement: Root resolution
The system SHALL treat a `cairn.toml` file as a root marker in addition to a
`cairn/` directory.

## REMOVED Requirements
### Requirement: Fixed docs location
```

- Section headings are literal: `## ADDED Requirements`, `## MODIFIED Requirements`, `## REMOVED Requirements`.
- Requirement names under `MODIFIED` or `REMOVED` **MUST** match a name present in the spec at land time.
- Landing a change means transcribing these sections into the affected `spec/<capability>.md` files: append ADDED, replace MODIFIED, delete REMOVED.

---

## 7. Lifecycle

```
        propose                 implement                 land
draft ──────────▶ active ──────────────────▶ active ──────────▶ landed
  │                                                                │
  │                                              fold delta ──▶ spec/
  └──▶ abandoned                                 append entry ─▶ log/
                                                 move folder ──▶ changes/archive/
```

1. **Propose.** For non-trivial work, create the change folder (`proposal.md` and `tasks.md`, plus `delta.md` if the spec will move). A reviewer checks intent *before* code exists. Trivial fixes MAY skip straight to landing.
2. **Implement.** Do the work. Keep `tasks.md` current.
3. **Land.** Apply the forcing rule: fold the delta into the spec, append a dated log entry, set `status: landed`, and optionally move the folder to `changes/archive/`.

---

## 8. Conformance

A tree is **conformant** when the following strict rules hold. Each is a yes/no an agent can check by reading, so **no tool is required** (an optional verifier may automate them). Only these are checked. Everything outside them (prose, naming beyond the id pattern, ordering, extra files, capability granularity) is **free**.

| ID  | Rule                                                                                          |
| --- | --------------------------------------------------------------------------------------------- |
| C1  | A root is discoverable by walk-up (a `cairn/` directory or `cairn.toml`).                      |
| C2  | The base contains `spec/`, `changes/`, and `log/`.                                             |
| C3  | Every Cairn Markdown file begins with frontmatter carrying a valid `cairn:` type.              |
| C4  | Each `changes/<id>/` contains `proposal.md` (with `id`, `status`, `created`) and `tasks.md`.   |
| C5  | Every identifier matches `[a-z0-9][a-z0-9-]*`.                                                  |
| C6  | If `delta.md` exists, its headings match the delta grammar (§6).                               |
| C7  | Every change with `status: landed` has a matching `log/YYYY-MM-DD-<id>.md` entry.              |
| C8  | Log file names match `YYYY-MM-DD-<change-id>.md`.                                              |
| C9  | If `require_delta = true`, every non-abandoned change has a `delta.md`.                        |

Whoever checks, whether a human, an AI agent reading the tree, or an optional verifier, reports each violation with its rule ID, file, and reason. Checking is strictly **read-only** and **MUST NOT** modify the tree.

> Note on C7: a verifier can confirm that a log entry and the referenced spec file *exist*. It cannot confirm the delta was *semantically* folded. That judgement stays with the author. Strict-enough, by design.

---

## 9. Tooling

Cairn requires **no tooling**. The structure is authored and checked by reading these rules. An agent, human or AI, does everything by hand, and the step-by-step procedure is the companion guide. Any tooling is **optional, read-only, and never privileged**. It is a convenience for CI or for humans who prefer a command.

The format is built so such tools are trivial in any language:

- **Fixed frontmatter** (`cairn:` type) lets a reader classify any file without heuristics.
- **Predictable paths and names** let a reader enumerate artifacts with a directory walk.
- **Literal delta headings** let a reader parse deltas with a line scanner, no grammar.

So anyone can build reporters without a shared runtime: a status view (what is in-flight), a log view (history), a spec view (current truth), a timeline renderer, a conformance verifier. Optional reference ports live under `impl/<language>/`, one per language. Each implements the same `init` scaffold and the C1-C9 checks. None is required and none is canonical. The one hard, judgement-heavy part is *writing* correct specs, deltas, and log entries, and that is deliberately left to the author, never automated.

---

## 10. Activation

Cairn is *followed by default* when an agent's always-loaded instructions tell it to. Activation is a thin, per-tool adapter that points at a single `AGENTS.md`:

| Tool           | Always-loaded file                  | Content                     |
| -------------- | ----------------------------------- | --------------------------- |
| (portable)     | `AGENTS.md`                         | the activation instructions |
| Claude Code    | `CLAUDE.md`                         | `@AGENTS.md`                |
| Cursor         | `.cursor/rules/*.mdc`               | pointer to `AGENTS.md`      |
| GitHub Copilot | `.github/copilot-instructions.md`   | pointer to `AGENTS.md`      |

Enforcement is **optional** and, when wanted, tiered:

- **In-loop, Claude Code:** a `Stop` hook in the repo's `.claude/settings.json` runs a verifier and nudges the agent to fix violations before finishing.
- **Tool-agnostic:** a git `pre-commit` or `pre-push` hook runs a verifier and blocks non-conformant commits, regardless of which agent produced them.

Both invoke an optional reference port (§9). A Cairn-aware agent that checks by reading needs neither.

---

## 11. Versioning

This specification is versioned with SemVer. A repository MAY pin the version it targets via `spec_version` in `cairn.toml`. Additive clarifications bump the minor version. Changes that could make a previously-conformant tree non-conformant bump the major version.
