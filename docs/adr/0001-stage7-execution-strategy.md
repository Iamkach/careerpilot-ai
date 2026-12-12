# ADR 0001 — Stage 7 (auto-apply) execution strategy: from four directions to two

> **Update (2026-12-11):** The owner dropped Layer 4a (Claude-in-Chrome) entirely and chose agent-driven submit (Layer 4b, issue [#45](https://github.com/Iamkach/careerpilot-ai/issues/45)) with a different agentic browser. A new ADR 0002 will record that design.

**Status:** partially decided (superseded by the 2026-12-11 decision above; ADR 0002 pending). Layer 3 (the MV3 browser extension) is **decommissioned**, closed
2026-09-27 — see [triage map #61](https://github.com/Iamkach/careerpilot-ai/issues/61) and closed
issue [#34](https://github.com/Iamkach/careerpilot-ai/issues/34). Layer 4a (Claude-in-Chrome fill
flow) was already confirmed 2026-08-05 as Layer 3's replacement. What remains open is narrower
than the original four-way framing below: **Layer 2 vs. Layer 4a vs. Layer 4b**, specifically
whether Layer 4b (`auto-apply-agentic-submit`) supersedes, extends, or duplicates Layer 4a's
already-decided shape — tracked as [#45](https://github.com/Iamkach/careerpilot-ai/issues/45).

## Why this exists

Stage 7 originally had **four** separate designs for the same problem (getting a planned
application actually filled and, in some designs, submitted), tracked in two different systems
that didn't talk to each other — `spec/` folders and a GitHub-issue "wayfinder" decision chain.
The 2026-09-27 backlog triage (map #61) reconciled the systems and closed the Layer 3 question;
the historical four-way conflict and how it narrowed to two open questions is recorded below.

Remaining open issues on this question:

- [#45](https://github.com/Iamkach/careerpilot-ai/issues/45) — reconcile Layer 4b
  (`auto-apply-agentic-submit`) against the confirmed Layer 4a (Claude-in-Chrome) decision
- [#33](https://github.com/Iamkach/careerpilot-ai/issues/33) — testing strategy for the
  Claude-in-Chrome fill flow
- [#36](https://github.com/Iamkach/careerpilot-ai/issues/36) — the human-initiated
  LinkedIn/Indeed → ATS-board redirect handoff, additive to Layer 4a

Closed: [#24](https://github.com/Iamkach/careerpilot-ai/issues/24) (the original wayfinder map,
folded into #61) and [#34](https://github.com/Iamkach/careerpilot-ai/issues/34) (extension
decommission, decided: drop outright — designed incorrectly, not worth debugging back to
reliable).

## The four directions (historical — Layer 3 now closed)

| | Layer 2 — Playwright fill | Layer 3 — MV3 browser extension | Layer 4a — Claude-in-Chrome fill | Layer 4b — self-hosted agentic submit |
|---|---|---|---|---|
| Tracked in | `spec/auto-apply-subsystem/` | `spec/application-prefill-extension/` (superseded) | **GitHub issues only** — #24-#32 ("wayfinder"), ~~`docs/research/claude-in-chrome-execution-mechanics.md`~~ (obsolete; unmerged research branch deleted 2026-12-11). No `spec/` folder exists for this. | `spec/auto-apply-agentic-submit/` |
| State | Shipped (Phases 1-2), fill-and-stop, still referenced as continuing in #28 | **Decommissioned 2026-09-27** (closed #34): designed incorrectly, unreliable in real Chrome use despite passing automated tests, not worth debugging back to reliable. The unmerged remainder and its verification checklist were dropped with it (#42, #43). | **Confirmed as destination 2026-08-05 (#27), replacing the extension outright** — decided. #33 (testing strategy) and #36 (redirect handoff) still open, carried forward on #61. | Fully designed (`spec/`'s 8-file structure complete), not started. Relationship to Layer 4a not yet determined — tracked as #45. |
| Mode | Headless/interactive Playwright, human clicks Submit | Human-driven Chrome side panel, human clicks Fill then Submit | **This session's own `mcp__claude-in-chrome__*` tools**, sequential, human-supervised, triggered via a not-yet-built `/apply-live`-style skill (#30); a `PreToolUse` hook hard-blocks Submit by default (#28) | Self-hosted, MCP-style agentic loop, **clicks Submit autonomously** (no default block) |
| Reach | `FILLABLE_CHANNELS = {greenhouse, lever}` only | N/A — decommissioned | Any site the human has open + logged into | Whatever the agentic loop can navigate |
| Written when | Earliest | 2026-07-30–08-01 | 2026-08-05–07 (decisions), research dated same window | 2026-08-10 (references `docs/research/agent-browser-landscape.md`, same date) — **after** the Layer 4a decisions, but its `problem.md` never mentions them |

## Where they conflict

- **Layer 4a superseded Layer 3, and the transition is now fully closed** (#27: "extension path
  ruled dead — not worth debugging back to reliable"; #34, closed 2026-09-27: decommissioned
  outright rather than kept dormant). `spec/application-prefill-extension/meta.md` now reads
  `superseded` and cross-links #34/#61. Nothing further to resolve on this leg.
- **Layer 4a and Layer 4b were designed for the same problem two sessions apart, apparently without
  cross-reference.** Layer 4a's wayfinder chain went through seven separate closed decisions —
  disqualifying-field enforcement (#26), no-auto-submit hard-block via `PreToolUse` hook (#28),
  failure-mode handling (#29), orchestration/trigger shape (#30) — that Layer 4b's `spec/` folder
  does not reference or reconcile with. It is not yet established whether Layer 4b is a genuine
  alternative to Layer 4a, a redundant re-derivation of it, or a next step *after* it — that
  determination is left to the user, not made here.
- **Layer 2 is not explicitly superseded by anything** — #28 applies the same `PreToolUse`
  no-auto-submit hook "uniformly to Claude-in-Chrome and Layer 2," implying Layer 2 keeps running
  in parallel rather than being replaced. Whether that's still the intent given Layer 4a's broader
  reach is unaddressed.
- **Follow-on doc debt already flagged inside the wayfinder chain itself, not yet done:** #28 and
  #29 both call out required `CLAUDE.md` updates (the "no submit code path… not behind a flag"
  claim for Layer 2 no longer holds once the shared `PreToolUse` hook lands; the Stage 7 "never
  guessed" language needs narrowing to what `_LABEL_RULES` structurally catches). Neither has
  been applied to `CLAUDE.md` as of this ADR.

## What's NOT in question

Whatever combination of directions wins, the standing invariant across every version of Stage 7 to
date is untouched by this ADR: eligibility/sponsorship/salary answers come only from
`APPLICATION_PROFILE`/`EEO_RESPONSES`, never AI-composed, never guessed. Both Layer 4a (#26) and
Layer 4b's own `problem.md` independently affirm this as non-negotiable. This ADR does not reopen
that, and neither closed wayfinder decision claims to.

## Decision

**Partially made.** Layer 3 is decommissioned; Layer 4a is confirmed as its replacement — both
closed as of the 2026-09-27 triage (map #61). What remains before further Stage 7 build-out: (1)
reconcile whether Layer 4b is meant to supersede, extend, or duplicate Layer 4a's already-decided
shape (#45), and (2) resolve #33 (testing strategy) and #36 (LinkedIn/Indeed redirect handoff).
All three are live tickets on [#61](https://github.com/Iamkach/careerpilot-ai/issues/61).
