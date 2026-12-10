---
cairn: tasks
change: concise-spec
---

- [x] Decide on archive-rule-and-prose-style: folded in (E1 SHOULD, E2 host style applies)
- [x] Answer the open questions in proposal.md (except where host repositories get CAIRN.md)
- [x] Write E1 and E2 into CAIRN.md, set archive-rule-and-prose-style to `status: abandoned` with an Outcome pointing here
- [x] Rewrite CAIRN.md as v0.2.0, normative content only (1,733 tokens)
- [x] Keep motivation in README.md, add the CHANGELOG relationship
- [x] Merge GUIDE.md into CAIRN.md, remove it, repoint references (impl/, .claude/skills/cairn, README.md)
- [x] Write the v0.2.0 stanza in this repository's AGENTS.md
- [x] Check impl/bash and its README still match the rules: they do, except a v0.1.0 bug in C7
- [x] Fix C7 in impl/bash/verify and the 37 vendored cairn/verify.sh: match log/YYYY-MM-DD-<id>.md exactly, so the log entry of another change whose id ends with this id no longer satisfies it (all 38 trees still conformant)
- [x] Update `spec_version` examples and references to 0.2.0
- [ ] Decide where host repositories get CAIRN.md (vendoring)
- [ ] Update the prose of cairn/spec/tooling.md (GUIDE.md reference) when folding
- [ ] Fold the delta into cairn/spec/activation.md, log, land, archive
