# State — {{CLIENT_NAME}}

> **What is happening right now.** A fresh agent reading `AGENTS.md` + this file should pick up without chat history.
>
> **Hard cap: ≤150 lines.** This is a dashboard, not a second activity log. When detail ages out or is superseded, move it verbatim under a dated heading in `state-archive.md` (or to `activity-log.md` / a deliverable). **Never append a status banner** — rewrite the current row; archive the old text.
>
> Do not load `state-archive.md` at session start unless you need history.

---

## Where Things Stand

> Current truth only — no history. Short table or bullets. Rewrite rows in place.

| Area | State | Source / link |
|---|---|---|
| | | |

{{INITIAL_STATE_NOTE}}

---

## Active Focus / Workstreams

> **Single-track engagement:** fill Sub-project + Folder below.
> **Multi-workstream umbrella:** leave Sub-project as the current focus slug, and keep the pointer table current. Detail lives in `workstreams/<name>/state.md` (create that lean file when a workstream is active for more than one session). Do not dump every workstream's narrative into this file.

**Sub-project / focus:** {{ACTIVE_SUBPROJECT_SLUG}}
**Folder:** `02-deliverables/{{ACTIVE_SUBPROJECT_SLUG}}/` or `workstreams/{{ACTIVE_SUBPROJECT_SLUG}}/`

| Workstream | One-line status | State file / Linear |
|---|---|---|
| *(single-track: one row, or "n/a — single track")* | | |

---

## In-Progress Work

> One focus only — not a session diary.

- **Focus:**
- **Surface:** *(Cowork / Claude Code / Cursor / Claude.ai chat)*
- **Step:** *(next concrete action)*
- **Last touched file(s):**

---

## Awaiting Human Decision

> **Blocking** questions only. One table — never stack dated duplicate sections.
> Full open set (including non-blocking) lives in `decisions-log.md`. Link there for non-blocking items.

| Opened | Question | Options on the table | Leaning |
|---|---|---|---|
| | | | |

If nothing is blocking, write "None — agent is unblocked."

---

## Most Recent Commit

- **SHA:**
- **Subject:**
- **What it landed:**
- **What it intentionally did NOT land:**

---

## External Systems State

> Tables only — no narrative banners. Advisory engagements: "None — engagement is advisory."

{{EXTERNAL_SYSTEMS_INVENTORY_HINTS}}

### Deployed Services
| Service | Environment | Identifier | Status | Notes |
|---|---|---|---|---|
| | | | | |

### Cloud Resources
| Resource | Provider | Identifier (ARN / ID / name) | Region | Notes |
|---|---|---|---|---|
| | | | | |

### Third-Party API State
| API | Account / tenant | What's configured | Notes |
|---|---|---|---|
| | | | |

### Secrets / Environment Variables
| Name | Where stored | Purpose | Last rotated |
|---|---|---|---|
| | | | |

### Scheduled / Recurring Jobs
| Job | Cadence | Mode (live / dry-run / paused) | Last run | Next run |
|---|---|---|---|---|
| | | | | |

### Production Data State
> In-flight mutation, partial recovery, or known source/target divergence — one short paragraph max.

---

## Open Risks / Known Mid-Recovery Items

- *(none / list — remove items when cleaned up)*

---

## Resume Notes for the Next Agent

> ≤3 bullets. Multi-stream: which workstream to open next. Longer detail belongs in that workstream's `state.md` or a deliverable.

1.
2.

---

*Last updated: {{LAST_UPDATED}} by {{LAST_UPDATED_SURFACE}}*
