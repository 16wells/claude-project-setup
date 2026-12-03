---
description: Summarize the current state of this tool
---

Give the user a concise status read on this tool. You must:

1. Read `AGENTS.md` and `01-context/state.md` to ground yourself in the project.
2. **Health checks (call out loudly):**
   - If `state.md` is over **150 lines**, say so and recommend `/trim-state` (or run it if asked).
   - If `state.md` last-updated is older than **7 days** and there has been git activity since, recommend `/project-setup` reconcile mode.
   - If this is a dormant tool (thin state only), say so and note how to wake it.
3. Read `01-context/decisions-log.md` if it exists; report open items.
4. Read only the last 2–3 entries of `01-context/activity-log.md` if it exists (skip archives).
5. Scan deliverables/build folders briefly for active work.
6. Call out anything that looks stale or blocked.

Keep the summary tight — one screen. If something needs a decision from them, say so explicitly.
