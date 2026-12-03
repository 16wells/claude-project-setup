# Insights — {{PROJECT_DISPLAY_NAME}}

> **Working-memory scratchpad for learnings that aren't decisions yet.** Things you noticed. Patterns that showed up. Quirks of the client. Half-formed observations that might matter later. This file catches what would otherwise evaporate between sessions.

## How to Use This File

**Add to this file when you:**
- Notice a pattern in how the tool's used, in the platform/ecosystem it touches, or in your own dev workflow
- Learn something from a call, document, or piece of research that isn't a formal decision
- Spot a gotcha, risk, or assumption worth flagging
- Have a half-formed observation that might matter later but isn't ready to act on yet

**Do *not* use this file for:**
- Formal decisions → go to `decisions-log.md`
- Session handoff notes → go to `activity-log.md`
- Finished deliverables → they live in `02-deliverables/` or `03-assets/`
- External dependencies we're waiting on → go to `decisions-log.md` under Outstanding External Dependencies

**When an insight graduates:** If an insight turns into a concrete decision, move a summary to `decisions-log.md` and **remove or archive the insight here** (don't leave duplicates). `/checkpoint` and `/log-decision` should enforce this.

**Rotation:** Insights dormant >~90 days → move to `01-context/insights-archive.md` or delete if superseded. Do not load the archive at session start. Session start skips this file unless the task is research/strategy.

**Keep entries dated and short.** One or two bullets per insight. If an insight needs a full page, it probably belongs in a proper deliverable.

---

## Setup Notes

- *(Initial assumptions, constraints, or observations from project start. Filled in during scaffolding — may be updated as the project progresses.)*

{{INITIAL_INSIGHTS}}

---

## Dated Insights (newest first)

*(Add entries with a short heading. Keep bullets tight.)*

<!-- Example format:

### YYYY-MM-DD — [Short topic]
- [One-line observation]
- [Optional second bullet with context or next-step hint]

-->

---

## Entry Template (copy this when adding)

```
### YYYY-MM-DD — [Short topic]
- [Observation or pattern]
- [Why it might matter]
```

---

## What Belongs Here vs. Elsewhere

| If it's... | Log it in... |
|---|---|
| A formal decision (closed or open) | `decisions-log.md` |
| Session-by-session "what I did" | `activity-log.md` |
| A pattern, quirk, gotcha, or half-formed observation | **This file** |
| An external dependency we're waiting on | `decisions-log.md` → Outstanding External Dependencies |
| A finished draft or asset | The actual file in `03-assets/` |

---
*Last updated: {{LAST_UPDATED}}*
