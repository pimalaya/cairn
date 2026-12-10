---
cairn: change
id: concise-spec
status: active
created: 2026-12-10
---

# Make the specification concise (v0.2.0)

## Why

Cairn is read by agents, and every token an agent reads costs time and context. Local models make the cost concrete: on a Ryzen AI Max+ 395 running Qwen4-35B-A3B, prompt processing runs at about 824 tokens/s (measured 2026-12-10), so CAIRN.md plus one repository's spec (16,726 tokens) takes 20.3 s to read before the agent does anything.

Measured with the Qwen4 tokenizer on 2026-12-10:

- CAIRN.md: 3,969 tokens. GUIDE.md: 1,250. The activation stanza in a host repository (io-free AGENTS.md): 831.
- The same rules are stated up to three times: the conformance list in CAIRN.md §8, GUIDE.md § Check and every AGENTS.md; the file templates in CAIRN.md §5 to §6 and GUIDE.md § Create.
- A large part of CAIRN.md is motivation, not rules: §1 (why three artifacts), §5.4 (relationship to CHANGELOG), most of §9 (why tooling is trivial), the lifecycle diagram in §7.

## What

Rewrite the specification for density and release it as v0.2.0. Decided 2026-12-10:

- CAIRN.md keeps only the normative content (root, layout, `cairn.toml`, artifacts, delta grammar, lifecycle, conformance, activation, versioning), one template per artifact. Measured: 1,733 tokens, against 5,219 for CAIRN.md plus GUIDE.md in v0.1.0.
- GUIDE.md is merged into CAIRN.md and removed. Its only own content, the list of valid `cairn:` types and the archive/ scope of C4, moves to CAIRN.md §2 and §4.
- Motivation (the journal argument, the CHANGELOG relationship, the tooling rationale) stays in README.md, which humans read and agents do not need.
- Reading rule: an agent reads CAIRN.md in full, then the whole spec of the repository; it reads changes and log entries only when the task needs them. Because the spec is read in full, CAIRN.md recommends size limits for it (SHOULD, not checked): 10,000 characters per capability file, 600 per paragraph, 40,000 for the whole spec.
- The activation stanza shrinks to a pointer at CAIRN.md plus the reading rule, between `<!-- cairn-stanza v0.2.0 -->` markers so a host repository can diff it against this repository's AGENTS.md.
- archive-rule-and-prose-style is folded in and abandoned: E1, moving a landed change to `changes/archive/` becomes a SHOULD; E2, prose under the base follows the host project's style rules.
- Conformance rules C1 to C9 are unchanged, so every conformant tree stays conformant and the vendored verifiers need no change: a minor bump.

## Open question

Where do host repositories get CAIRN.md, since agents must read it in full? Today the stanza links to GitHub, which an offline or web-restricted agent cannot open. Option: vendor CAIRN.md into each host repository next to cairn/verify.sh, at the same version.
