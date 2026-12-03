# Activity Log — {{PROJECT_DISPLAY_NAME}}

> **Cross-surface handoff file.** Every meaningful session appends one entry. **Session start skips this file by default** — read the last 2–3 entries only when `state.md` is stale (>3 days) or Resume Notes are blank. Do not load archive files unless you need history.

## How to Use This File

**When you do read it** — scan the newest entries for:
- What was the previous agent working on?
- What's in progress but not finished?
- Were any decisions logged that I should know about?
- Is anything queued up for me specifically?

**When logging** — append a new entry with:
- Date (ISO format: `2026-04-17`)
- Surface (Cowork, Claude Code, Cursor, Claude.ai Chat, or Claude.ai Project)
- What you did (brief — one or two sentences per item)
- What's in progress / partial
- What's queued for next session

**Keep entries short.** Aim for 5–10 lines per entry max. Details belong in the decisions log or the actual deliverable file.

**Rotation:** Keep roughly the **newest ~30 entries** in this live file. Move older entries to `01-context/activity-archive/YYYY-Qn.md` during `/checkpoint` or `/trim-state`. Newest-first in both places.

**Do not duplicate the decisions log.** If a decision was made, log it in `decisions-log.md` and reference it here — don't restate it.

---

## Session Entries (newest first)

### {{LAST_UPDATED}} — Cowork — Project setup
- Scaffolded the project folder from `$TEMPLATE_ROOT/templates/internal-product/`
- Filled placeholder tokens in `AGENTS.md`, `README.md`, `01-context/*`
- **In progress:** _(nothing yet)_
- **Queued:** First working session

---

## Entry Template (copy this when adding a new entry)

```
### YYYY-MM-DD — [Surface] — [Short topic]
- [What you did — bullet per item, one sentence each]
- **In progress:** [Anything left partial — or "none"]
- **Queued:** [What the next session should pick up — or "none"]
```

---

## What Belongs Here vs. Elsewhere

| If it's... | Log it in... |
|---|---|
| A concrete decision (closed or open) | `decisions-log.md` |
| An external dependency we're waiting on | `decisions-log.md` → Outstanding External Dependencies |
| Working state / what I did today | **This file** |
| A draft copy or asset | The actual file in `03-assets/` |
| Research findings | The appropriate file in `04-research/` |

If you're ever unsure, err toward logging it here briefly with a pointer to where the full artifact lives.
