---
name: coordinated-work
description: >-
  MANUAL-TRIGGER ONLY (invoke by name / `/coordinated-work`; do not auto-surface — auto-trigger is deferred pending
  3–4 real runs). Governs a single bounded multi-step or multi-agent workstream with a durable, resumable decision
  trail and a risk-scaled review gate: sets up a `coordination/` folder (append-only DECISIONS.md + a living BOARD.md),
  runs an orchestrator loop, and requires a maker-checker before shipping — a BLIND checker when an artifact is
  validated against a spec/schema/contract. Composes with `dispatching-parallel-agents` (fan-out mechanics), and is
  distinct from `gsd-*` (full project lifecycle) and `handoff`/`strategic-checkpoint` (pure pause/resume state).
---

# Coordinated Work

Govern one bounded, multi-step or multi-agent workstream so its decisions stay traceable and a fresh agent can resume it cold. You act as the **orchestrator** — the single source of truth, the only writer of the shared record, spawning workers and synthesizing their output.

The value is three things, proven in practice: an **append-only decision log** (why choices were made), a **living board** (current state + handoff), and a **review gate** that catches real defects before you ship. Everything else is optional scale-up you add only when the work earns it.

## When to use — and when not to
- **Use it** for work that spans phases or fans out across sub-agents and needs a durable "why" trail + clean handoff: multi-phase analysis/build/audit/migration, or orchestrating several agents whose work you must synthesize and review.
- **Skip it** for trivial single-step tasks or simple Q&A — the ceremony costs more than it returns.
- **Compose, don't collide:** `dispatching-parallel-agents` owns the mechanics of fanning out; this skill is the decision/board/review layer *on top* of it. For a whole project lifecycle use `gsd-*`; for pure pause/resume state use `handoff` / `strategic-checkpoint`.

## Setup
Scaffold a `coordination/` folder in the working directory from the bundled templates in `assets/`:
- `coordination/DECISIONS.md`  ← `assets/DECISIONS.md`
- `coordination/BOARD.md`  ← `assets/BOARD.md`

(Journals and an events log belong to the scale-up tier — see `references/protocol.md`; the lean default needs neither.)

**If `coordination/` already exists,** don't silently append to it — it may belong to unrelated work. Show the user the current BOARD summary and ask whether to *resume* it or *archive* it to `coordination/archive/<timestamp>/` and start fresh. Mention whether they want it `.gitignore`d or committed deliberately — their call.

## Step 0 — pick the mode (and record why)
Answer four questions before starting:
1. Decomposable into sub-tasks that don't need each other's *live* output?
2. Breadth (cover many things) or depth (one hard thing)?
3. Can parallel workers avoid writing the same BOARD section?
4. Worth the extra token cost + a synthesis step?

→ Choose **PARALLEL** only if **1 = yes AND breadth AND 3 = yes AND 4 = yes**. Otherwise **SEQUENTIAL** — the default whenever you're unsure. Record the chosen mode and the reasoning in BOARD before work begins.

Most work is SEQUENTIAL with a single orchestrator. That's the lean path and needs no journals or events log.

## Roles and the orchestrator loop
- **Orchestrator (you):** the sole writer of DECISIONS + BOARD; you spawn workers and synthesize.
- **Workers:** each does one scoped task and **returns** its findings (and any proposed decisions) in its final message. Workers do not write the shared record.

After each worker returns: **re-evaluate → update BOARD → commit any decisions to DECISIONS → decide the next step** (spawn / synthesize / stop). You are the central node — nothing becomes truth until you record it.

## The record
- **DECISIONS.md** — append-only, you-only. One entry per decision, appended at the **end**, IDs strictly increasing: `[D-NNN] YYYY-MM-DD (orchestrator) — decision — rationale`. Workers propose; you commit. This is the "why" trail, and it survives even when the reasoning behind a choice would otherwise be lost.
- **BOARD.md** — the living current-state and handoff. Sections: **mode · roster · pending/next · shared-context · learnings**. Reference decisions by ID (`see D-007`) rather than restating them — restating is how two files drift apart. The bar to hold: a fresh zero-context agent could continue from BOARD alone (the *done-test*).

Get timestamps from the shell (`date`) — agents have no built-in clock. Stamp agent-id + timestamp on entries.

## Review gate (risk-scaled)
Work that's wrong but *looks* fine is the expensive failure mode, so review before finalizing — scaled to what's at stake:
- **Externally-delivered artifact** (goes to a user, team, or PR) → run a **maker-checker** pass. The checker hunts **blind spots, resource constraints, and logical flaws**, and attacks the work rather than rubber-stamping it.
- **Artifact validated against a spec / schema / contract** → make it a **BLIND checker**: a fresh agent given *only* the source + the artifact, **not** your reasoning for why it's right. Independence is the whole point — your rationale would bias it, and the errors worth catching are exactly the ones your own reasoning is blind to.
- **Trivial / internal-only output** → skip the gate; it isn't worth the cost.

Fold the checker's must-fixes back in and log each as a decision, so the trail shows what the review changed.

## Scaling up (only when it earns its place)
For genuine parallel fan-out, add per-worker journals and (in PARALLEL mode) a shared events log. This is machinery most work doesn't need and shouldn't pay for. Before engaging it, read **`references/protocol.md`** — it also holds the universal hard rules, the per-tier done-test, the checker's mandate, and why isolated sub-agents can't write their own journals.

## Checklist
1. Scaffold — or resume/archive — `coordination/`.
2. Step 0 — record the mode + why in BOARD.
3. Work the orchestrator loop; keep DECISIONS + BOARD current as you go.
4. Run the review gate before finalizing any delivered artifact (blind when it's spec/schema-validated).
5. Leave BOARD in a resumable state — pass the done-test.
