---
cairn: change
id: archive-rule-and-prose-style
status: abandoned
created: 2026-10-18
---

# Settle the archive rule and the style scope of Cairn prose

## Why

Two questions about the convention came out of the Pimalaya alignment audit of 2026-10-18 (CLI_ALIGNMENT_PLAN.md, items E1 and E2). Neither has an answer yet, so this change is a draft.

**E1, archiving.** GUIDE.md:101 and CAIRN.md §7 say a landed change folder is *optionally* moved to `changes/archive/`, and the repositories that follow Cairn have each picked their own reading. cardamum's AGENTS.md makes the move part of landing, comodoro's keeps it optional, himalaya's, calendula's and carillon's do not mention it. On 2026-10-18 sirup, ical, vcard and tcard archive every landed change, calendula, carillon and comodoro archive none, and himalaya (56 landed folders left in place) and neverest (75) archive a few. A reader cannot tell from `changes/` alone what is in flight.

**E2, prose style.** The Pimalaya style rules (no em dashes, no hard-wrapped Markdown, absolute dates) apply to repository docs, but nothing says whether they also cover the prose inside `cairn/`: proposals, specs, log entries. CAIRN.md §8 leaves prose free for conformance, which answers what a verifier checks, not what an author writes. Today the repositories differ (neverest's AGENTS.md is hard-wrapped, cardamum's restates "no em dashes").

## What

Decide both, then write the answers down.

- E1: either make the move part of landing (a SHOULD or a MUST in CAIRN.md §7, with GUIDE.md:101 following) or state that `status` alone marks a landed change and the folder stays. Either answer is a minor bump if it only clarifies, a major one if it makes a conformant tree non-conformant (CAIRN.md §11).
- E2: either state in GUIDE.md that Cairn prose follows the host project's style rules, or that it is outside them. Cairn itself stays style-agnostic either way; the answer is about where the host's rules reach.

## Outcome

Folded into concise-spec on 2026-12-10, which settles both questions in CAIRN.md v0.2.0: E1, a landed change SHOULD move to `changes/archive/` (§3, no new check); E2, prose under the base follows the host project's style rules (§2).
