# DECISIONS — append-only decision log
# Writer: ORCHESTRATOR ONLY. Workers propose (in their journal / return); the orchestrator commits here.
# Append at the END. IDs strictly increasing. Never edit an existing entry in place.
# Format: [D-NNN] YYYY-MM-DD (orchestrator) — decision — rationale

[D-001] YYYY-MM-DD (orchestrator) — <the decision> — <why; what it rules in/out>
