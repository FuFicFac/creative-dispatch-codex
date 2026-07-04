---
name: creative-dispatch
description: Codex-foreman orchestration for fiction and creative production (Codex CLI Edition). Runs a phase-gated dispatch loop (premise → outline → draft → continuity → editorial → tighten → publish) that coordinates creative crews — intake, story-brain, drafting, editorial personas, anti-slop cleanup, polish — as parallel independent passes with a synthesis inspector and a top-tier adjudicator. Use when the user says "creative dispatch", "spin up a story", "run the pipeline on this book", "swarm this chapter", or asks Codex to orchestrate fiction production across phases or agents.
---

# Creative Dispatch — Codex CLI Edition

> **This is the OpenAI Codex CLI edition** (Creative Dispatch Codex). Codex is the
> foreman; Codex subagents (or parallel `codex exec` sessions) are the crews. For the
> Claude Code edition, see the separate repo:
> [creative-dispatch-cc-plugin](https://github.com/FuFicFac/creative-dispatch-cc-plugin).

## Overview

[swarm-dispatch](https://github.com/FuFicFac/swarm-dispatch) orchestrates engineering
swarms. **Creative Dispatch is its fiction counterpart**: the same foreman loop and gate
discipline, applied to creative production. The foreman coordinates crews — it never
drafts prose while crews are out, and it never advances a phase past a failed gate.

One foreman. Seven gates. No idle agents. No drafting past a broken foundation.

## Model Currency Rule

Always invoke the **current top model per tier** — never hardcode names.
- **Adjudicator tier** — the strongest reasoning model available to you. Verdicts only.
- **Inspector/synthesis tier** — a mid-tier model that reads all crew reports.
- **Crew tier** — the cheapest capable model for parallel persona lanes and bounded
  prose passes.

## The Phase Map

Each phase locks an artifact on disk before the next may begin.

| Phase | What runs | Artifact locked | Gate |
|---|---|---|---|
| 1. Premise | Structured intake interview (core concept, protagonist, conflict, tone, target reader; coverage tracked per zone) | Intake bundle + coverage report | Coverage READY |
| 2. Outline | Story-brain synthesis (dossier + voice profile) → 5-persona foundation review (structure / character psychology / world / pacing / market), run as parallel independent passes | DOSSIER.md, VOICE_PROFILE.md, EVALUATION_REPORT.md | No persona ≤ 4, avg ≥ 7 |
| 3. Draft | Prose crews, one lane per independent chapter; deep POV, anti-slop, canon-locked to the dossier | Chapter files | Chapters complete; continuity updates captured |
| 4. Continuity | Whole-timeline sweep: timeline, who-knows-what, world rules, physical descriptions | CONTINUITY_LOG.md updated | Zero unresolved contradictions |
| 5. Editorial | Six-persona editorial swarm (prose surgeon / rhythm / character / continuity / scene surgeon / market pulse) as parallel independent passes → synthesis → adjudicated verdict; anti-slop cleanup mandatory when flagged | REVISION_PLAN.md | Avg ≥ 7.0, no persona ≤ 4 |
| 6. Tighten | Compression crews executing the revision plan's cut list only — no new invention; every cut logged with word delta | Tightened chapters + cut ledger | Polish pass (4 lanes: structural/voice/continuity/logic) returns PASS |
| 7. Publish | Export/packaging; verify the package exists on disk | Final export | Export verified, path recorded |

If a dedicated crew skill exists for a phase (e.g. a StoryCraft-style intake or drafting
skill), invoke it — never rebuild its job inline. If none exists, run the phase with
generic crew sessions following the persona charters above.

## The Dispatch Loop (foreman protocol)

1. **Frame the outcome.** Read `STORY_LEDGER.md` first. One sentence: what manuscript
   state counts as done this session, and which phase the project is actually in.
2. **Split lanes.** 2–6 non-overlapping lanes. Persona passes always run in parallel;
   chapters with no shared scene state may draft in parallel.
3. **Assign ownership.** Every lane gets: inputs (dossier, voice profile, brief),
   expected artifact, stop condition. Crews return artifacts, not opinions.
4. **Keep the main thread useful.** The foreman holds canon and arbitration.
5. **Harvest and reassign.** Integrate each returning artifact into the ledger; send
   sharper follow-ups; open the next lane.
6. **Repeat until the gate.** spawn → harvest → reassign → integrate.
7. **Synthesize.** Gate verdict, scores, changes locked, open risks, next phase.

## Independence Rule (non-negotiable)

Persona crews run as **separate sessions that never see each other's reports** before
submission. Shared context is anchoring bias; independence is the entire value of a
parallel pass. The inspector synthesizes all raw reports; the adjudicator reads the
synthesis plus raw reports cold and returns one verdict:
`PASS | PASS-WITH-REVISIONS | BLOCK`, with fix assignments. Adjudicators never implement.

## Lean vs. Deluxe Creative Loops

**Lean (default):** draft crew → editorial persona swarm → inspector synthesis → foreman
arbitrates → fix crew applies the revision plan → single verifier confirms.

**Deluxe (money chapters — ch. 1, act breaks, climax, pre-export, or a second BLOCK on
the same unit):** run **two independent editorial systems in parallel** — the six-persona
fiction swarm and a four-lane generalist pass (structural/voice/continuity/logic) —
neither sees the other; the adjudicator reads both cold. Cross-system parallel inspection
kills anchoring bias the same way the engineering Deluxe loop does.

## STORY_LEDGER.md (foreman state)

Keep a live ledger in the project folder:

```text
project: <name>
phase: premise | outline | draft | continuity | editorial | tighten | publish
gate scores: foundation 8.2 | editorial 7.4 (ch1-3) | ...
lanes:
  - crew: editorial swarm (6× crew-tier)
    scope: Act 1
    status: running | needs follow-up | done | blocked
artifacts locked: DOSSIER.md ✓, VOICE_PROFILE.md ✓, EVALUATION_REPORT.md ✓
continuity: 0 unresolved | list
next gate: editorial avg ≥ 7.0
```

Files on disk outrank chat memory. Read the ledger before framing any session; update it
after every harvest.

## Score-Driven Routing

- Any persona ≤ 4 → **BLOCK**: loop back one phase; do not advance.
- Avg 5–6.9 → targeted fix lanes on the flagged findings only, then re-gate with **only
  those personas** (cheap re-check, not a full swarm).
- Avg ≥ 7 → advance. Avg ≥ 9 → advance and downgrade the next gate to Lean.
- Two consecutive BLOCKs on the same unit → escalate to Deluxe and flag the author.

## Common Rationalizations

| Excuse | Rebuttal |
|---|---|
| "The voice will emerge in revision — just draft." | Voice drift compounds per chapter. The voice profile locks at the outline gate for exactly this reason. |
| "The outline is close enough; fix structure while drafting." | Structural fixes post-draft cost 10× the words. No PASS, no prose. |
| "The personas can share one session to save tokens." | Shared context is anchoring bias. Crew-tier lanes are cheap; independence is the product. |
| "Skip continuity; the editorial pass will catch it." | Editorial scores one unit. The continuity sweep checks the whole timeline. Different jobs. |
| "It scored 6.8, that rounds to 7." | Gates are hard numbers. 6.8 routes to targeted fix lanes — which is fast. Rounding routes to reader refunds. |

## Red Flags

- Prose being generated before the foundation review shows PASS.
- A persona report that quotes another persona — independence was broken.
- The foreman writing chapter prose while crews are running.
- Continuity notes from drafting lanes not captured into the log.
- Advancing a phase without updating STORY_LEDGER.md.
- An adjudicator verdict that includes rewritten prose.

## Verification (before closing any session)

- [ ] STORY_LEDGER.md updated: phase, gate scores, lane statuses, artifacts locked.
- [ ] Every gate crossed this session has its artifact **on disk** (path listed).
- [ ] Every BLOCK or PASS-WITH-REVISIONS has assigned fix lanes with owners.
- [ ] Continuity log reflects all updates from drafting lanes.
- [ ] Synthesis delivered: verdict, changes, open risks, next phase, next gate.

## Genesis

Creative counterpart to `swarm-dispatch` (FuFicFac). Codex Edition, v0.1.0, 2026-07-04.
