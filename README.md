# Creative Dispatch Codex

**The OpenAI Codex CLI edition of Creative Dispatch** — phase-gated fiction
orchestration with Codex as the foreman and parallel Codex sessions as the crews. The
creative counterpart to [swarm-dispatch](https://github.com/FuFicFac/swarm-dispatch).

> Other harnesses, separate repos:
> [creative-dispatch-cc-plugin](https://github.com/FuFicFac/creative-dispatch-cc-plugin) (Claude Code) ·
> [creative-dispatch-hermes](https://github.com/FuFicFac/creative-dispatch-hermes) (Hermes) ·
> [creative-dispatch-openclaw](https://github.com/FuFicFac/creative-dispatch-openclaw) (OpenClaw)

```
premise → outline → draft → continuity → editorial → tighten → publish
```

## Install

Drop the skill into your Codex skills directory:

```bash
mkdir -p ~/.codex/skills/creative-dispatch
curl -fsSL https://raw.githubusercontent.com/FuFicFac/creative-dispatch-codex/main/skills/creative-dispatch/SKILL.md \
  -o ~/.codex/skills/creative-dispatch/SKILL.md
```

Then ask Codex for "creative dispatch" or "spin up a story."

## What it does

Each phase locks an artifact behind a hard gate — no prose before the outline gate
passes, no line edit before the structural edit. Persona crews (foundation review,
editorial swarm, polish pass) run as **parallel independent sessions** that never see
each other's reports, with a synthesis inspector and a top-tier adjudicator delivering
one verdict: `PASS | PASS-WITH-REVISIONS | BLOCK`. Gate scores route the work
mechanically — advance, targeted fix lanes, or loop back.

Highlights:

- **Lean vs. Deluxe loops** — Deluxe runs two independent editorial systems in parallel,
  adjudicated cold, for money chapters (openings, act breaks, climaxes, pre-export).
- **STORY_LEDGER.md** — one live file per project that always answers "where is this book?"
- **Tighten** — an execution phase for the cuts editorial only diagnosed, with a cut
  ledger and word deltas.
- **Folder-native** — all state is Markdown on disk. No servers, no databases, no hidden
  memory. Files on disk outrank chat memory.

Every phase carries its own persona charters, so the skill runs standalone — no external
crew skills required.

## Lineage

Same foreman pattern, two trades: swarm-dispatch runs the engineering lane; Creative
Dispatch runs the creative lane. Built by Ekello Harrid. MIT.
