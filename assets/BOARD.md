# BOARD — current state & handoff
# Mutable, single-writer (orchestrator). Reference decisions by ID (see D-NNN); do not restate them.
# Done-test: a fresh zero-context agent can continue from this file alone (+ journals in scale-up mode).
Updated: YYYY-MM-DD (orchestrator)

## Mode
SEQUENTIAL | PARALLEL — <one line: the Step-0 answers that chose this>

## Roster
- orchestrator (me) — synthesis + sole writer of DECISIONS / BOARD
- <worker-id> (running | done) — <one-line scope> → <where its output landed>

## Pending / next
1. <the next concrete step>

## Shared context (facts the work depends on)
- <source-cited fact>  [see D-NNN if a decision fixed it]

## Learnings / caveats
- <something discovered that changes how we proceed>
