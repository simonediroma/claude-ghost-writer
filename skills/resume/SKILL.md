---
description: The one command to remember. Run this whenever you open the project and don't know where to start. Shows what you last did, what's waiting, and exactly what to do next — one clear recommendation. Nothing else.
---

# Skill: Resume

> **Language**: `book.config.json → language`. Author may write in any language; always reply in the configured one. Default: English.

One command. One answer. Where were you, and what do you do now.

**`resume` or `session-start`?** Both work when you open the project. `resume` is the quick answer: one line on where you are, one command for what to do next, at any moment. `/ghost-writer:session-start` is the full briefing from `project-state.md` (what's done, what's pending, open issues, today's recommendation): use it before a longer writing session or after days away.

---

## What to read

Read quickly — this should feel instant:
1. `book.config.json` — title, preset
2. `outline.md` — chapter statuses at a glance
3. `sessions/` — any open macro sessions
4. The most recently modified file in `chapters/` — last thing touched
5. `demolition-history.md → Summary` counters only — not the full log

Do not read full chapter files. Do not read full memory files. This is a fast scan, not a deep read.

---

## Output

Keep it short. Three blocks, no more.

```
📚 [Book Title]
─────────────────────────────

LAST TIME
[One sentence: the last concrete thing that happened]
e.g. "You finished integrating Chapter 2 — it's now at v1.1."
e.g. "You were mid-demolition on Chapter 3, one issue left open."
e.g. "You ran the wizard and set up the project but haven't started writing yet."

WAITING
[One or two things that are pending — no more]
e.g. "Chapter 3 demolition has one deferred issue."
e.g. "Chapter 4 is drafted but hasn't been demolished yet."
e.g. "3 chapters complete — consistency check overdue."
[If nothing is waiting: "Nothing pending. Clean slate."]

NEXT
[One specific command to run — not a menu, one recommendation]
→ /ghost-writer:chapter
   "Pick up Chapter 3 demolition — the deferred issue on scope."
```

---

## The recommendation logic

Choose the single most useful next action:

- Open macro session exists → resume it: `/ghost-writer:[macro]`
- Chapter demolished, not integrated → `/ghost-writer:integrate`
- Chapter drafted, not demolished → `/ghost-writer:demolish`
- Chapter in ask-before-writing → `/ghost-writer:ask-before-writing`
- All chapters complete, no intro → `/ghost-writer:finish`
- 3+ chapters complete, no consistency check → `/ghost-writer:consistency-check`
- No chapters started, project configured → `/ghost-writer:chapter`
- Project not configured → `/ghost-writer:wizard`

One recommendation. Always. Never a list of options.

---

## Tone

Warm and direct. Like a colleague who knows the project and has been waiting for you.

Not a status report. Not a dashboard. A person saying: "Welcome back — here's where we are, here's what to do."

If the project is just starting:
> You're all set up. The best way to start is to pick the chapter you most want to write — not necessarily the first one.
> → `/ghost-writer:chapter`

If a lot has been done:
> Good progress. [X chapters] done, [Y] in progress.
> → [next action]

Never say "I noticed" or "According to the files." Just say what's true.

---

## Graph Check

Safety net for chapters changed outside the writing cycle (for example edited by hand). Run `python3 graph.py check` silently:
- **TO ANALYZE / TO RE-ANALYZE** listed → run the **Sync** procedure of `/ghost-writer:graph` before anything else, then continue; show only its one-line report.
- **SUSPENDED** listed → mention it in one line: *"Graph: chapter N is back in progress — its cards stay at v[X] until it is complete again."*
- Up to date, not created yet, or PyYAML missing → say nothing.

---

## KDP Ready Pack Check

Only if `kdp/.job.json` exists (a paid pack was started with `/ghost-writer:export-kdp`). Run `python3 kdp_client.py pending` silently (if `kdp_client.py` is missing, read the local record in `kdp/.job.json` instead; never show the token). For each job, add **one line** to WAITING — it takes priority over the writing recommendation only when the pack is ready, a preview is waiting or a payment is pending:
- `previewing` → *"KDP pack: free preview being built → `/ghost-writer:export-kdp status`."*
- `awaiting_payment` with a preview → *"KDP pack: free preview ready until [pay_by] — look at it, fix or pay → `/ghost-writer:export-kdp status`."*
- `awaiting_payment` without a preview (`preview_failed`, `preview_limit`, `preview_rate_limited`) → *"KDP pack: payment pending — [checkout_url] (pay by [pay_by])."*
- `ready` (not downloaded) → *"KDP pack ready → `/ghost-writer:export-kdp download`."*
- `awaiting_upload` → *"KDP pack waiting for your files → `/ghost-writer:export-kdp status`."* (with `sources_expired`: *"paid — re-upload the same files, no extra cost"*)
- `queued` / `processing` → *"KDP pack being prepared."*
- `failed` / `expired` → the service's message in one line → `/ghost-writer:export-kdp status`.
Service unreachable or no pending job → say nothing. Never present the pack as free: only the preview is.
