---
description: Summarize the current state of this client project
---

Give the user a concise status read on this client project. You must:

1. Read `AGENTS.md` and `01-context/state.md` to ground yourself in the project.
2. **Health checks (call out loudly):**
   - If `state.md` is over **150 lines**, say so and recommend `/trim-state` (or run it if asked).
   - If `state.md` last-updated is older than **7 days** and there has been git activity since, recommend `/project-setup` reconcile mode.
3. Read `01-context/decisions-log.md` and report:
   - Number of closed decisions
   - Any open decisions and why they're open
   - Any outstanding items the client owes us
4. Read only the last 2–3 entries of `01-context/activity-log.md` (skip archives) and report what's been worked on recently.
5. Skim `01-context/insights.md` only if something in state/activity suggests a relevant observation — otherwise skip.
6. Scan `02-deliverables/` (and `workstreams/` if present) and list what's active.
7. Call out anything that looks stale or blocked.

Keep the summary tight — one screen. The user should be able to read it in 60 seconds and know exactly where things stand. If something needs a decision from them, say so explicitly.
