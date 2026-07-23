---
cairn: change
id: hidden-base-dir
status: abandoned
created: 2026-07-23
---

# Use a hidden `.cairn` base directory

## Why
A `.cairn` directory would group with the other dot-directories (`.git`, `.claude`, `.github`) and read as "meta", keeping the repository root visually cleaner.

## What
Rename the default base directory from `cairn/` to `.cairn/`, updating discovery, the docs, and the bash port.

## Outcome
Abandoned during review. Cairn's spec and log are content meant to be read, not tool wiring, so hiding them contradicts the goal of being readable by any agent, human or AI. Hidden directories are also excluded by default in ripgrep, many globs, and GitHub's file view, so a default agent search could miss them. The visible `cairn/` stays the default. Adopters who prefer it hidden can set `base = ".cairn"` in `cairn.toml`.
