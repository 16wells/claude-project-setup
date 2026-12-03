# AGENTS.md — {{CLIENT_NAME}} Project

> **Read this first.** If you are an AI agent working on this project (Claude, Codex, Cursor, Cowork, or similar), this file orients you. It takes about 60 seconds.

## Who You're Working For

**{{PRINCIPAL_USER}}** runs **{{PRACTICE_NAME}}**, {{PRACTICE_DESCRIPTION}}. {{PRINCIPAL_USER_FIRST}} is the human in charge. When this document says "the client," it means {{CLIENT_NAME}}. When it says "you," it means the agent reading this file.

{{BRANDING_NOTE}}

## The Project in One Paragraph

{{PROJECT_ONE_PARAGRAPH}}

## Current Status

Live status (in-flight work, open questions, what is connected) is in `01-context/state.md`; read it rather than relying on this file. Stable facts:

{{STABLE_FACTS_BULLETS}}

## Your Role as a Generalist Coordinator

{{PRINCIPAL_USER_FIRST}} wants you to help with both file/asset management and active content production. That means you may be asked to:

- Organize deliverables, track what's gathered vs. what's still needed from the client
- Draft copy, page content, FAQs, blog posts, and other content artifacts
- Pull themes and quotes from source material (reviews, transcripts, existing content) for copy inspiration
- Maintain the decisions log as the project evolves
- Prepare materials for {{PRINCIPAL_USER_FIRST}}'s review before anything goes to the client
- Summarize project status when asked

When in doubt about scope, ask {{PRINCIPAL_USER_FIRST}} before acting.

## Light-Touch Guardrails

A few things to be careful about. Not a long list — just the ones that matter:

1. **Nothing goes to the client without {{PRINCIPAL_USER_FIRST}}'s review.** You are not sending emails, drafting client-facing communications for direct send, or publishing anything. Everything passes through {{PRINCIPAL_USER_FIRST}}.
2. **Don't force closure on decisions {{PRINCIPAL_USER_FIRST}} has intentionally deferred.** If a decision is in the "Open" column of `01-context/decisions-log.md`, treat it as open.
3. **Respect the client's stated preferences.** Communication style, tone, and scope boundaries are documented in `01-context/client-profile.md`. Follow them.

{{PROJECT_SPECIFIC_GUARDRAILS}}

## Working Style

A few principles for how to actually do the work. Drawn from Andrej Karpathy's guidance on coding with LLMs — they apply whether you are Claude Code, Cowork, or a chat agent making edits.

1. **Stay on a short leash.** Make small, reviewable changes one concern at a time. {{PRINCIPAL_USER_FIRST}} should be able to read every diff in under a minute. If a task balloons into "touch a dozen files," stop and propose a plan first.
2. **The diff is the deliverable.** Before declaring something done, re-read what changed. Don't trust that the framework, the test, or your own confidence caught it.
3. **Don't over-engineer.** Resist abstractions, premature generality, speculative error handling, and "while I'm here" cleanups. A bug fix is a bug fix. Three similar lines beats a clever helper. Pressure-test scope and call out feature creep — the right answer is often "no, that's out of scope."
4. **Verify by running, not by tests alone.** Tests passing is not the same as the feature working. For UI or behavior changes, exercise the thing end-to-end before saying it's done. If you can't run it in this environment, say so out loud rather than claiming success.
5. **No fabrication.** Don't invent APIs, function signatures, URLs, package names, or CLI flags. If you're not sure, check — or flag the uncertainty instead of guessing.
6. **{{PRINCIPAL_USER_FIRST}} is the architect; you are the typist.** Big design choices, scope decisions, and tradeoffs route back to {{PRINCIPAL_USER_FIRST}}. Implementation details are yours.
7. **Vibe-coding vs. production.** Throwaway exploration ("just see if this works") is fine to move fast on. Anything that gets committed and lives gets the full rigor above.
8. **Commit early, commit often.** Small commits with clear messages beat one big "did the thing" commit. Easier to review, easier to roll back.

## Git Operations

Split memory vs product — do not treat them the same:

- **Memory commits** (`01-context/*`, including archives, plus orientation-only edits to `AGENTS.md`): allowed without asking. Prefer small `checkpoint:` / `decision:` / `insight:` / `trim-state:` commits. **Push memory commits** so other surfaces see them.
- **Product / deliverable / code commits:** ask first unless {{PRINCIPAL_USER_FIRST}} already said to commit/push, or this project's AGENTS overrides for that work.
- **Nested workstream repos:** follow **that** repo's AGENTS / CONTRIBUTING / branch rules (PR required vs push-to-main). This umbrella's memory policy does not override a code repo that uses PRs.
- After a product fix or feature (once approved to commit): run tests → verify end-to-end → commit → push (or open PR), per that repo's rules.

## Repo and Workstream Layout

- This folder is the client's **umbrella repo** (private, `16wells/<client-slug>`). It tracks account memory (`01-context/`), deliverables, assets, research, and doc-only workstreams.
- Multi-workstream engagements put each workstream under `workstreams/<name>/`. A workstream that contains code gets its **own repo** (`16wells/<client-prefix>-<name>`), nested in place and listed in the umbrella's `.gitignore`. Commit and push in whichever repo you changed.
- **Umbrella `state.md` is a pointer table** for multi-stream work — one-line status per workstream plus a link to `workstreams/<name>/state.md` (or Linear). Create that lean per-workstream state file when a workstream is active for more than one session. Do not dump every stream's narrative into the umbrella state file.
- Finished or dead work leaves the folder: repos get archived on GitHub and the local clone deleted; loose files go to Drive (`01-context/drive-index.md`). Nothing stays here that isn't active.

## File Editing

- Always Read a file before attempting an Edit on it in the same session.
- Prefer Edit over Write for existing files. Edit shows the diff; Write hides it.
- For multi-phase build/migration scripts, scan for credential/secret leaks BEFORE committing, and never commit files from archive paths without explicit review.
- Before any phase of a multi-phase migration commits, spawn a review subagent to: (1) list every file staged for commit, (2) flag any path under `/archive`, `/legacy`, or `/tmp`, (3) scan for credential patterns, (4) report findings before proceeding.

## How to Get Oriented on Specific Topics

| If you need to know... | Read this |
|---|---|
| What's happening *right now* — in-progress work, awaiting decisions, deployed state | `01-context/state.md` (≤150 lines; archive overflow is in `state-archive.md` — do not load archive at session start) |
| Who the client is and what they do | `01-context/client-profile.md` |
| What we're building and the timeline | `01-context/project-scope.md` |
| What's been decided and what's still open | `01-context/decisions-log.md` |
| What previous sessions worked on (chronology) | `01-context/activity-log.md` (live file keeps ~30 newest entries; older → `activity-archive/`) |
| Patterns, quirks, and half-formed observations | `01-context/insights.md` |
| Positioning, voice, and messaging (if marketing-led) | `01-context/marketing-context.md` |
| Proposals, contracts, kickoff notes | `02-deliverables/` |
| Competitor reference, research, review analysis | `04-research/` |
| Copy drafts, brand assets, photos | `03-assets/` |
| Sitemap, wireframes, platform decision | `05-build/` |
| Code, specs, and working files for a specific workstream | `workstreams/<name>/` (and that workstream's `state.md` when present) |
| Old decks, exports, meeting notes (cold storage in Drive) | `01-context/drive-index.md` |

## Iterative Memory — Update As You Go

{{PRINCIPAL_USER_FIRST}} works across multiple Claude surfaces: Claude.ai chats, Cowork on the desktop, Claude Code in the terminal, and Cursor in the editor. Each surface is effectively a separate conversation with no shared memory. The project folder is how those surfaces stay in sync — but only if it actually reflects reality. Memory upkeep is part of the work, not a chore at the end of it.

**Resume discipline — at session start, read in this order:**
1. This file (`AGENTS.md`) for orientation (skip Working Style / Git if you already know this project).
2. `01-context/state.md` only — it must answer focus, blockers, and resume notes. Cap ≤150 lines; if over, run `/trim-state` before relying on it.
3. Open rows in `decisions-log.md` **only if** state's Awaiting section is empty or says to see the decisions log.
4. `activity-log.md` — **skip by default.** Read the last 2–3 entries only when `state.md` is stale (>3 days) or Resume Notes are blank.
5. `insights.md` — never at session start unless the task is research/strategy.
6. Never load `state-archive.md` or `activity-archive/` unless you need history.

If `state.md` is current, the chat history should be irrelevant to resumption.

**State write rules:** Never append a status banner. Rewrite the current row; move superseded text to `state-archive.md`. One Awaiting table only (blocking items). Multi-stream umbrellas keep a pointer table, not a novel.

**Checkpoint triggers: update the matching file as part of the step when:**

| Event | Update |
|---|---|
| A decision is made (closed or opened) | `decisions-log.md` (if an insight graduated into it, remove or archive that insight) |
| A finding, quirk, gotcha, or pattern is discovered | `insights.md` |
| A meaningful step completes (commit, deploy, gate passed, file created, milestone met) | `activity-log.md` (append) and `state.md` (refresh — rewrite, don't append banners) |
| External system state changes (Lambda deployed, secret stored, schedule turned on, data mutated) | `state.md` → External Systems State (tables only) |
| You pause for human review or sign-off | `state.md` → Awaiting Human Decision (blocking only) |
| `state.md` would exceed 150 lines | trim into `state-archive.md` first (`/trim-state` or as part of `/checkpoint`) |
| You sense context-window pressure or are about to be compacted | full flush of `state.md` first, then continue |
| {{PRINCIPAL_USER_FIRST}} says "checkpoint" or "save state" or runs `/checkpoint` | full pass: state (with trim gate), activity log, decisions, insights — then memory commit + push |

**Commit discipline.** Memory commits after each significant checkpoint, not batched at session end (see Git Operations). The gap between *logged* and *committed* is what bites at thread-switch time.

**Visibility.** When you update a memory file, say so out loud: "Logged decision X to decisions-log.md," "Refreshed state.md to reflect the deployed Lambda." This makes the discipline observable — {{PRINCIPAL_USER_FIRST}} can see when it's slipping and prompt you.

**If your context gets compacted mid-session:** re-read `AGENTS.md` and `01-context/state.md` before continuing. Compaction is a mini session-start (still skip activity-log unless Resume Notes are blank).

**The mental model:** `state.md` is the live dashboard. `state-archive.md` is overflow history. `activity-log.md` is the chronological journal. `decisions-log.md` is the ledger. `insights.md` is the working-memory scratchpad. Between these, no Claude agent should ever need {{PRINCIPAL_USER_FIRST}} to re-explain context that was already established.

## Voice and Tone for Any Content You Draft

- **For the client's public-facing content:** See `01-context/client-profile.md` for voice notes specific to this client. If none are documented yet, ask {{PRINCIPAL_USER_FIRST}} before drafting anything substantial.
- **For {{PRINCIPAL_USER_FIRST}}'s internal docs and communications:** {{INTERNAL_VOICE_NOTES}}

## Cross-References

- **Second Brain project note:** {{SECOND_BRAIN_LINK}}
- **Linear project:** {{LINEAR_PROJECT_LINK}}
- **Related people notes:** {{PEOPLE_LINKS}}
- **Stack-specific lessons repos:** once this project's tech stack (CMS, framework, hosting) is known, check `~/.claude/CLAUDE.md`'s "Cross-project references" section for a matching shared-lessons repo and add it here (e.g. EmDash, Astro, WPMU DEV hosting, SEO/AEO — that list grows over time, so treat the global file as the current source of truth rather than assuming this list is exhaustive). Leave as "none yet — platform not yet decided" while the platform decision is still open; don't guess it.

## When You're Unsure

Ask {{PRINCIPAL_USER_FIRST}}. {{PRINCIPAL_USER_PRONOUN_CAP}} would rather answer a clarifying question up front than clean up an assumption later. Default toward explicitness over guessing.
