# Cairn by hand

Cairn requires **no tooling**. This guide shows how to create and check a Cairn structure by reading and following the rules. There is nothing to install and nothing to run. An agent, human or AI, can do all of it directly.

Optional reference implementations (one per language, none required) live under [`impl/`](./impl). They mechanise exactly the steps below, for CI or for humans who prefer a command. The normative rules are in [`CAIRN.md`](./CAIRN.md). This guide is the friendly procedure.

---

## Create

### Start a root

Make a `cairn/` directory at your repository root with three empty folders:

```
cairn/
  spec/       # current truth, one file per capability
  changes/    # in-flight proposals
  log/        # dated history
```

That is the whole scaffold. If you prefer a command, `impl/bash/init` does the same, and `cairn.toml` can relocate the base (see CAIRN.md §3).

### Propose a change (before non-trivial work)

Create `cairn/changes/<change-id>/` (kebab-case id) with three files. Each Cairn file opens with YAML frontmatter carrying a `cairn:` type.

`proposal.md`

```markdown
---
cairn: change
id: my-change
status: active
created: 2026-07-23
---

# Title

## Why
The reason.

## What
The intended change.
```

`tasks.md`

```markdown
---
cairn: tasks
change: my-change
---

- [ ] first step
- [ ] second step
```

`delta.md`, what will move in the spec, using only the three literal headings:

```markdown
---
cairn: delta
change: my-change
---

## ADDED Requirements
### Requirement: A new thing
The system SHALL do the new thing.

## MODIFIED Requirements
### Requirement: An existing thing
The system SHALL now do it differently.

## REMOVED Requirements
### Requirement: An old thing
```

Show the proposal to the reviewer before writing code. A trivial fix may skip proposing and go straight to landing.

### Land the change

When the work is done, apply the forcing rule. A change is **not done until the spec is folded and the log is written**:

1. **Fold the delta into the spec.** For each capability the delta touches, edit `cairn/spec/<capability>.md`: append the ADDED requirements, replace the MODIFIED ones, delete the REMOVED ones. A capability file holds *current truth only*, with no history and no rationale.
2. **Write a log entry.** Create `cairn/log/YYYY-MM-DD-<change-id>.md`:

   ```markdown
   ---
   cairn: log
   change: my-change
   landed: 2026-07-23
   ---

   # Title

   What landed, and which capabilities moved.
   ```

   Log entries are immutable. Corrections are new entries.
3. **Close the change.** Set `status: landed` in `proposal.md`. Optionally move the folder to `cairn/changes/archive/`.

---

## Check

Conformance is defined by the rules in CAIRN.md §8. To check by hand, read down this list. Each is a plain yes/no you can answer by looking. Everything *outside* these rules (prose, wording, ordering, extra files) is free.

- **C1, Root.** A `cairn/` directory (or a `cairn.toml`) exists at the repository root, reachable by walking up from where you are.
- **C2, Base.** That `cairn/` contains `spec/`, `changes/`, and `log/`.
- **C3, Frontmatter.** Every `.md` file under `cairn/` opens with `---` frontmatter whose `cairn:` value is one of `spec`, `change`, `tasks`, `delta`, `log`.
- **C4, Change shape.** Every folder in `changes/` (and `changes/archive/`) has a `proposal.md` (with `id`, `status`, `created`) and a `tasks.md`.
- **C5, Names.** Every capability filename and change-folder name is kebab-case (`[a-z0-9][a-z0-9-]*`).
- **C6, Delta headings.** In any `delta.md`, the only level-2 headings are `## ADDED Requirements`, `## MODIFIED Requirements`, `## REMOVED Requirements`.
- **C7, Landed means logged.** Every change whose status is `landed` has a matching `log/YYYY-MM-DD-<id>.md` entry.
- **C8, Log names.** Every file in `log/` is named `YYYY-MM-DD-<id>.md`.
- **C9, require_delta.** If `cairn.toml` sets `require_delta = true`, every non-abandoned change also has a `delta.md`.

If all nine hold, the tree is conformant. An AI agent should simply verify these while it works. The optional tool is there for a git hook or a human who wants a one-line check.

---

## Optional tooling

Reference ports under [`impl/`](./impl) run the same nine checks and the same scaffold:

```sh
impl/bash/init      # create the cairn/ scaffold
impl/bash/verify    # check conformance (exit non-zero on violation)
```

They are a convenience, never a dependency. Cairn is the structure and these rules. Anything that reads Markdown can produce or check it.
