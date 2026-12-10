# AGENTS.md

<!-- cairn-stanza v0.2.0 -->
This repository follows [Cairn](https://github.com/pimalaya/cairn) v0.2.0. By default, without being asked:

- Read [CAIRN.md](https://github.com/pimalaya/cairn/blob/master/CAIRN.md) in full, then all of cairn/spec/. Read cairn/changes/ and cairn/log/ only when the task needs them.
- Propose non-trivial work in cairn/changes/<id>/ and wait for review before coding.
- Land every behaviour change: fold the delta into the spec, write the log entry, set `status: landed`, move the folder to cairn/changes/archive/.
- Check conformance with cairn/verify.sh when the repository vendors it, else by reading CAIRN.md §4.
<!-- /cairn-stanza -->

## Conventions

- CAIRN.md is the specification itself and lives at the root of this repository: read ./CAIRN.md.
- Check this repository with impl/bash/verify.
