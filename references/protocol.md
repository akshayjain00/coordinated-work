# coordinated-work — protocol detail

Read this when scaling beyond a single sequential orchestrator, or when you need the exact rules behind the SKILL.md summary.

> **Status: manual-trigger only (v1).** Auto-surfacing and description-optimization are deferred until after ~3–4 real runs, so the trigger boundary is tuned to observed usage rather than guessed queries. During trial runs, note: cases where it *should* have surfaced on its own, any collision with `gsd-*` / `handoff` / `dispatching-parallel-agents`, and whether the lean core (DECISIONS + BOARD, no journals) was enough. Revisit the description + auto-trigger with that evidence.

## Universal hard rules
These exist to remove whole classes of failure, not as ceremony:

- **Append-only, never edit-in-place** for `DECISIONS.md` (and `events.jsonl`). Append at the **end**; IDs strictly increasing. Editing history in place is how trails silently drift — e.g. IDs landing out of order or a rationale being quietly rewritten.
- **Mutable files are single-writer.** `BOARD.md` is written only by the orchestrator; each `journals/<agent-id>.md` only by its one owner. One writer per file eliminates concurrent-clobber entirely.
- **`events.jsonl` is the only multi-writer file, and only via atomic one-line appends** — one ≤4 KB JSON object per line, written with Bash:
  ```bash
  printf '%s\n' "$json_line" >> coordination/events.jsonl
  ```
  Do **not** use the Write or Edit tools for it: Write overwrites the whole file and Edit does a match-replace — neither appends, so concurrent writers would lose each other's lines. Bash `>>` of a sub-`PIPE_BUF` line is the only safe primitive here.
- **DECISIONS is orchestrator-only.** Workers *propose* (in their returned output or their journal); the orchestrator *commits*. A single committer keeps the decision trail authoritative.
- **Stamp `agent-id` + `timestamp` on every entry** (DECISIONS, BOARD updates, journals, events). Timestamps come from Bash `date` — agents have no built-in clock.
- **BOARD is a projection.** In the lean/sequential default the orchestrator writes it directly. In PARALLEL / scale-up it is folded from the journals (+ events) — the journals are the source, BOARD is the synthesized view.

## Step 0 — mode select (detail)
Answer, and record the answers + chosen mode in BOARD before starting:
1. Decomposable into sub-tasks that don't need each other's live output?
2. Breadth or depth?
3. Can parallel workers avoid writing the same BOARD section?
4. Worth the extra token cost + a synthesis step?

**PARALLEL** only if 1 = yes AND breadth AND 3 = yes AND 4 = yes. Otherwise **SEQUENTIAL** (default when unsure). When in doubt, sequential — the coordination overhead of parallel rarely pays off below genuine, independent breadth.

## Done-test (per tier)
- **Lean v1:** a fresh zero-context agent can continue from **BOARD alone**.
- **Scale-up:** from **BOARD + journals**.

If a fresh agent couldn't continue, the record is incomplete — fix BOARD before proceeding or handing off. This is the single most useful quality bar for the whole system.

## Review gate — the checker's mandate
The checker's job is to find what the maker is blind to, across three lenses:
- **Blind spots** — unaddressed cases, missing requirements, silent assumptions.
- **Resource constraints** — cost, time, feasibility, whether a claim is affordable/operable.
- **Logical flaws** — claims that don't hold, internal contradictions, over-reach.

Tell it to **attack, not rubber-stamp.** Make it **blind** whenever the artifact is validated against a spec/schema/contract: give it only the source + the artifact, never the maker's reasoning — the maker's rationale is exactly what would bias it toward agreeing. Fold every must-fix back in and log it as a decision, so the trail records what the review changed.

## Scale-up tier
Add these only when the work genuinely needs them; for a single sequential orchestrator they are pure overhead.

### Per-worker journals
Engage when workers run **concurrently** and would otherwise contend for the same BOARD section. Each concurrent worker gets its own single-writer `coordination/journals/<agent-id>.md`; BOARD then becomes the projection folded from them. The trigger is **concurrent write-contention**, not a fixed agent count — a sequential run needs no journals at all.

**Isolation caveat (important):** a sub-agent running in an isolated worktree or remote filesystem **cannot** persist a journal the orchestrator can see — its file writes vanish with the throwaway environment. So **isolated agents RETURN their journal content in their final message and the orchestrator writes it.** Only non-isolated (shared-filesystem) agents may write their own journal file.

### PARALLEL mode + events.jsonl
Only when Step 0 selects PARALLEL. `events.jsonl` is the shared, append-only activity log — one ≤4 KB JSON line per event, Bash `>>` only (see hard rules). Keep events small and factual (who / what / when + a pointer to detail), not full payloads. BOARD is folded from journals + events.

## Anti-patterns
- **Restating decisions in BOARD** instead of referencing them by ID → the two files drift out of sync.
- **Prepending new decisions or reusing IDs** → breaks the append-only, strictly-increasing trail.
- **Spawning a checker for trivial internal notes** → cost with no payoff; the gate is risk-scaled for a reason.
- **Journals / events for a single sequential orchestrator** → machinery that's written and never read.
- **Giving the blind checker the maker's reasoning** → defeats the independence that makes it catch real errors.
