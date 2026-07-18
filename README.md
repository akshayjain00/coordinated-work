# Coordinated Work — a Claude skill

Govern one bounded, multi-step or multi-agent workstream so its decisions stay traceable and a fresh agent can resume it cold. Claude acts as the **orchestrator**: the single source of truth, the only writer of the shared record, spawning workers and synthesizing their output.

The value is three things, proven in practice:

- **An append-only decision log** (`DECISIONS.md`) — the *why* behind every choice, so the rationale survives even when it would otherwise be lost.
- **A living board** (`BOARD.md`) — current state + handoff, held to a hard bar: a fresh zero-context agent can continue from it alone.
- **A risk-scaled review gate** — a maker-checker pass before shipping, and a **blind** checker (given only the source + the artifact, never the maker's reasoning) whenever the work is validated against a spec/schema/contract. This is what catches work that's *wrong but looks fine*.

Everything else (per-worker journals, a shared events log) is optional scale-up you add only when genuine parallel fan-out earns it.

## When to use — and when not to

- **Use it** for work that spans phases or fans out across sub-agents and needs a durable "why" trail + clean handoff: multi-phase analysis / build / audit / migration, or orchestrating several agents whose output you must synthesize and review.
- **Skip it** for trivial single-step tasks or simple Q&A — the ceremony costs more than it returns.

## Install

Clone straight into your Claude skills directory:

```bash
git clone https://github.com/akshayjain00/coordinated-work.git ~/.claude/skills/coordinated-work
```

(Or clone anywhere and copy the skill files — `SKILL.md`, `assets/`, `references/` — into `~/.claude/skills/coordinated-work/`. Claude loads the skill from `SKILL.md`; this `README.md` and `LICENSE` are repo metadata and are ignored by the loader.)

## Use

It's **manual-trigger only** (v1) — invoke it by name:

```
/coordinated-work
```

Claude will scaffold a `coordination/` folder in your working directory (an append-only `DECISIONS.md` + a living `BOARD.md` from the bundled templates), pick a SEQUENTIAL or PARALLEL mode and record why, run the orchestrator loop, and run the review gate before finalizing anything it delivers.

## What's in here

```
SKILL.md                 the skill (what Claude reads)
assets/DECISIONS.md      append-only decision-log template
assets/BOARD.md          living current-state / handoff template
assets/journal.md        per-worker journal template (scale-up tier)
references/protocol.md   the exact protocol: hard rules, done-test, checker mandate, scale-up tier
```

## Ecosystem & credits

This skill is the **decision / board / review layer**. It's designed to **compose with** a companion fan-out skill (`dispatching-parallel-agents`) which owns the mechanics of spawning parallel agents — this skill sits on top of it. It is deliberately **distinct from**:

- `gsd-*` — full project-lifecycle frameworks;
- `handoff` / `strategic-checkpoint` — pure pause/resume state.

Those companion skills come from the broader "Superpowers"-style Claude skills ecosystem; this repo ships only the `coordinated-work` skill itself.

**Status:** manual-trigger only. Auto-surfacing is intentionally deferred until after a few real runs, so the trigger boundary can be tuned to observed usage rather than guessed. Feedback and PRs welcome.

## License

[MIT](LICENSE) © 2026 Akshay Jain
