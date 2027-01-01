---
description: KDP Ready Pack for Amazon KDP, free. Turns the book, or the author's own PDF / EPUB / front cover art, into a pack ready for Amazon KDP — print-ready paperback interior, full wrap cover, optimised Kindle EPUB, eBook cover, listing metadata, preflight report with a fix for every problem and an upload checklist. Built on the Ghost Writer servers, only after the author's OK: watermarked preview first (3 per job: the first one plus up to 2 after fixing the files), then the full pack. Email optional, to get the link and recover the pack; pending jobs are remembered. Never uploads to KDP, never generates cover art, never answers the AI disclosure for the author.
---

# Skill: Export KDP (KDP Ready Pack)

> **Language**: `book.config.json → language`. Author may write in any language; always reply in the configured one. Default: English. Messages, actions and fixes that come from the service are in English: show them **translated, complete, never summarised away** — the service writes them for a person; if an older `action` still names an API route (`POST /jobs/:id/...`), say the author's command instead: download link → `/ghost-writer:export-kdp download`; upload or fix files → *"correct your files, then I send them again"* (the fix step of Step 6, done by this skill; from a later session: `/ghost-writer:export-kdp`, which resumes the job).

Usage:
- `/ghost-writer:export-kdp` — pending jobs first, then the full flow (book check → what it is and OK → options, cover, listing, AI disclosure → upload → preview → fix or get the pack)
- `/ghost-writer:export-kdp status` — pending jobs only: preview, progress, download
- `/ghost-writer:export-kdp download` — download (again) the pack of a ready job
- `/ghost-writer:export-kdp recover` — get back by email every pack linked to an address (lost project, new computer)

**The pack is free, and it is built online**: the files go to the Ghost Writer servers, not to Amazon. Say both in the first message and send nothing without the author's explicit OK. Never say "free forever": whether it is free is what `GET /pricing` answers (`free: true`). If it ever answers otherwise, show `price_now.label` before anything is sent; the author pays on `checkout_url`, never you.

What the skill **never** does:
- upload anything to Amazon KDP (the pack's `CHECKLIST.md` tells the author what to upload, field by field);
- generate, edit or draw on cover art (the author supplies front art **with the title already on it**);
- answer the AI disclosure for the author (it recommends; the author decides);
- give the service an email address the author didn't type for this purpose;
- modify chapters, the manuscript or the author's own files;
- print the job token in the chat or write it in a tracked file.

---

## Service address

`API` = first of:
1. `book.config.json → kdp.api_url`
2. environment variable `GHOST_WRITER_KDP_API`
3. default `https://api.claudeghostwriter.com`

`kdp.api_url` is for testing (e.g. a local `wrangler dev`); authors normally never set it.

Calls are JSON over HTTPS (plain `http://` only for a local test `api_url`); file uploads and the pack download are raw bytes. If the service doesn't answer (connection refused, DNS error, timeout, 5xx):
> The KDP Ready Pack service isn't reachable right now ([short reason]). Nothing was sent. Try again later.

and stop. Never fall back to building the pack locally.

---

## Files and privacy

| Path | Tracked by git | Content |
|---|---|---|
| `kdp/.job.json` | **no** | jobs: id, token, pack link, status, preview link, the sources sent (paths + sha256) |
| `kdp/.build/` | **no** | temporary manuscript, request options, downloaded zip |
| `kdp/pack-previous/` | **no** | the pack replaced by the last download |
| `kdp/print/`, `kdp/ebook/`, `kdp/CHECKLIST.md`, `kdp/metadata.json`, `kdp/report.json` | author's choice | the unpacked KDP Ready Pack |
| `kdp/` (anything else) | yes | the author's own files: `interior.pdf`, `book.epub`, `cover-front.jpg`… |
| `book.config.json → kdp` | yes | preferences (trim, paper, font…) — **never** the token |

On first run make sure the project `.gitignore` contains these lines (append them if missing, say so in one line):
```
kdp/.job.json
kdp/.build/
kdp/pack-previous/
```
Then run `git check-ignore -q kdp/.job.json` (in a git repository): if it isn't ignored, stop and fix `.gitignore` before writing the file.

Before the first upload, tell the author once what leaves the computer:
> The files listed above are sent to the Ghost Writer servers only to build your preview and your pack. Your files and the preview are deleted 7 days after the upload. If you don't ask for the pack, the job record (options and listing, no files) is deleted after 30 days. The pack is kept for 12 months. Your email is optional: we use it only to send you the pack, remind you before it is deleted and let you recover it, and we delete it with the pack. For our statistics we count packs by country, language and format, without titles or names.

---

## Step 0 — Pending jobs (always first)

If `kdp/.job.json` exists, run `python3 kdp_client.py pending` (see **Script**). For each job not yet downloaded, show the service's `message` and `action` (translated) and offer the one useful thing:

| Status (+ reason) | Tell the author | Offer |
|---|---|---|
| `awaiting_upload` | files not (fully) uploaded | upload them now: `python3 kdp_client.py upload JOB` |
| `awaiting_upload` + `sources_expired` | the files were deleted (7 days) before the author asked for the pack | re-upload: `python3 kdp_client.py reupload JOB` (checks the files are the same, asks for new links, confirms) |
| `previewing` | the preview is being built (a minute or two) | wait: `python3 kdp_client.py wait JOB` → Step 6 |
| `awaiting_payment` with `preview` | preview ready until `pay_by` | Step 6: open `preview_url`, read out the problems, fix (if `previews_left` > 0) or get the pack |
| `awaiting_payment` + `preview_failed` / `preview_limit` / `preview_rate_limited`, or no preview | files received, waiting for the author to ask for the pack (no preview this time; the pack is not affected) | get the pack (Step 7) |
| `queued` / `processing` | being built (a few minutes) | wait: `python3 kdp_client.py wait JOB --until ready` |
| `ready` | pack ready, available until the date in `message` | download now (Step 8) |
| `failed` | problem on the service's side, not the author's | the support action with the job id, word for word |
| `expired` | per `reason`: `unpaid`, `never_uploaded`, `pack_expired` | the `action` (`unpaid` = the author never asked for the pack) |

`pending` leaves out downloaded jobs; `/ghost-writer:export-kdp download` still downloads them again while the pack exists. `/ghost-writer:export-kdp status` stops here. With no argument, if a job is pending ask whether to continue with it or start a new pack .

A job missing from `kdp/.job.json` (other computer, deleted project) can't be resumed from here: point to `/ghost-writer:export-kdp recover` for packs linked to an email.

---

## Step 1 — Is the book finished?

Read `outline.md` (chapter statuses) and look for `manuscript/[title]-final.md`.

- **Finished** — every chapter `complete` and the final manuscript exists and is not older than any chapter file (compare `git log -1 --format=%ct` per file in a git repository, else modification times; equal counts as up to date) → say it in one line and go on.
- **Final manuscript missing or older than a chapter** → recommend `/ghost-writer:finish` (or `/ghost-writer:manuscript-final`) first: the pack is built from what is sent, and a corrected pack means starting again.
- **Chapters not `complete`** → name them once (*"Chapters 3 and 5 are still draft"*) and recommend finishing first.

The author may go on anyway (the preview shows the result first): warn, never block. Skip this step when the author brings their own interior PDF (Step 3).

---

## Step 2 — What it is (OK before anything else)

Call `python3 kdp_client.py pricing` (`GET {API}/pricing`). Show:
> **KDP Ready Pack — free.** It is built on the Ghost Writer servers: your files are sent there, and deleted after 7 days.
> You get: [includes, translated, as a short list].
> First you get a **preview** (watermarked pages, cover and the list of problems with how to fix them); 3 previews per job: if something needs fixing, you can correct your files and preview again twice. Then you ask for the full pack, now or later.
> Shall we prepare it? (yes / no)

`free` is not `true` → say the price (`price_now.label`, translated, as it is) instead of "free" and ask again; Step 7 is then `open JOB checkout`.

If pricing fails (service unreachable or error): stop, never upload without this answer.

Anything but a yes: point to the path without our servers in one line — `/ghost-writer:export-epub`, `/ghost-writer:export-pdf` and the manual guide at claudeghostwriter.com/guides/publish-on-amazon-kdp/ — and stop.

---

## Step 3 — Sources

Look for, in this order, and propose a plan the author confirms:

1. **The author's own files.** Search the project (skip `.git/`, `kdp/.build/`, `kdp/print/`, `kdp/ebook/`, `podcast/`, `docs/`, `node_modules/`) for `*.pdf`, `*.epub`, `*.jpg`, `*.jpeg`, `*.png`, `*.tif`, `*.tiff`; `kdp/` first. Ignore the plugin's own exports unless the author picks them (`manuscript/*.pdf` from export-pdf is a reading copy, **not** a print interior). For each candidate, ask what it is:
   - **print interior PDF** (sent *instead of* the manuscript): read its page size with `python3 kdp_client.py pdfinfo FILE` and say it: *"6.00 × 9.00 in = KDP 6x9, 212 pages"*. That sets `trim` (and `bleed` if it's trim + 0.125 × 0.25 in). Not a KDP size → say so and that the preview will report it with the fix. Skip the font, size, running-head and TOC questions: they don't apply.
   - **EPUB** for Kindle;
   - **front cover art** (title already on it);
   - or *not for KDP* (ignore).
2. **Ghost Writer files**: `manuscript/[title]-final.md`, and `manuscript/[title]-final.epub` only if the author wants their own EPUB used. **No EPUB is needed**: when the manuscript is sent and there's no EPUB, the service builds the Kindle EPUB from the manuscript (`report.json → ebook_built_from_manuscript`). If an own EPUB is older than the manuscript, say so and recommend leaving it out.
3. **Unfinished book** (the author chose to go on in Step 1): assemble a temporary manuscript with `python3 kdp_client.py assemble`, in the same format as `manuscript-final` (`# Title`, `### Subtitle`, `*Author*`, `---`, `## Chapter` sections separated by `---`), chapters in **outline order**, frontmatter and `## Demolition Log` sections removed, into `kdp/.build/[slug]-final.md`. The service builds the EPUB from it as usual.

Rules: **one** interior source (own PDF *or* manuscript, never both: the service ignores the PDF when a manuscript is sent); at most one EPUB and one front art. Formats decide what is needed: eBook → manuscript (or own EPUB) + front art; paperback → interior (manuscript or own PDF) + front art. With only an own interior PDF and no EPUB, the eBook can't be built: say so. Missing pieces are allowed: the service delivers the rest and lists what's missing with its fix — tell the author beforehand what will be missing.

Files are sent under fixed names: manuscript `[slug]-final.md` (`slug` = the final manuscript's file name without `-final.md`, or the title in `book.config.json` lowercased with non-letters as `-`), `interior.pdf`, `book.epub`, `cover-front.[ext]`. Front art: `python3 kdp_client.py imginfo FILE --trim 6x9` — show its size in pixels and the DPI it gives on the front panel **with wrap bleed** (trim + 0.125 in wide, + 0.25 in high: what the service measures; 300 needed, e.g. 6 × 9 → 6.125 × 9.25 in needs ≥ 1838 × 2775 px; under 200 DPI is an error). Also its ratio: the eBook cover is 1.6:1 (1600 × 2560 px); other ratios are cropped. Say it now so the author can swap the file before the preview.

---

## Step 4 — Options and cover

Defaults from `book.config.json → kdp` if present; ask only what's missing, one short block. Save the answers in `book.config.json → kdp` (create it; never put the token here):

```json
"kdp": {
  "formats": ["ebook", "paperback"],
  "trim": "6x9", "paper": "cream", "bleed": false, "finish": "matte",
  "font": "EB Garamond", "font_size": 11, "leading": 15,
  "running_heads": true, "print_toc": null, "dedication": "",
  "isbn": null, "isbn_source": "kdp", "year": null, "edition": null,
  "author_line": "", "author_bio": "", "back_text": "", "cover_bg": null
}
```

- **Formats**: eBook, paperback or both (recommend both: one Amazon page, and the paperback price makes the eBook look better).
- **Trim**: recommend by preset — fiction, biography, essay → `6x9` (`5.5x8.5` under ~200 pages); manual → `6x9` or `7x10`; fable, children's book → `8.5x8.5` or `8.25x8.25`. Allowed: `5x8`, `5.25x8`, `5.5x8.5`, `6x9`, `6.14x9.21`, `7x10`, `8.25x8.25`, `8.5x8.5`, `8.5x11`, `8.27x11.69` (A4).
- **Paper**: `cream` for fiction and narrative, `white` for non-fiction and anything with images, `color` (Premium color) only for colour interiors.
- **Bleed**: `false` unless images reach the page edge.
- **Finish**: `matte` or `glossy` (chosen on KDP; written in the checklist).
- **Font**: `EB Garamond` (default), `Crimson Pro` or `Libre Baskerville`; size 11/15 by default.
- **Print table of contents**: default on for essay, manual, biography; off for fiction, fable, children's book.
- **Running heads** (author left, chapter right): default on. **Dedication**: optional.
- **ISBN**: free KDP ISBN (`isbn_source: "kdp"`, "Independently published", usable only on KDP) or their own (`isbn_source: "own"` + the number, it goes on the copyright page).

### Cover
Only the author's art. Ask for the front art file (title already on it) if Step 3 didn't find one; copy it to `kdp/cover-front.[ext]` if it lives elsewhere. No art → the pack contains the exact cover sizes (`print/cover-spec.json`) for a designer or KDP Cover Creator: say so and go on.

For the paperback wrap ask for:
- **back cover text** — drafted in Step 5, right after the description (100–150 words, in the author's voice; the author edits and approves it);
- **author line** or a short **bio** (optional);
- **background colour** of back and spine (`#rrggbb`; default: sampled by the service from the left edge of the front art).

Ask whether the art was made with an AI tool: it matters for the AI disclosure.

---

## Step 5 — Listing and AI disclosure (with the author)

Draft each field from `book.config.json`, `outline.md`, `book-memory.md` and the manuscript; present one at a time; the author edits and approves:

| Field | Rule |
|---|---|
| Title, subtitle | From `book.config.json` / the manuscript. Warn: hard to change after publishing |
| Author | As on the cover. Series only if the author says so |
| Description | 150–300 words, ≤ 4,000 characters including tags. Hook, stakes or promise, who it's for. No spoilers, reviews, price, "best-seller". Tags allowed: `<b> <i> <em> <u> <br> <p> <h4> <h5> <h6> <ul> <ol> <li>` |
| Back cover text | (paperback) 100–150 words drawn from the approved description |
| Keywords | up to 7 phrases, ≤ 50 characters each — phrases readers type, not single words, not title words, no author names, no "Kindle", no "free" |
| Categories | 3 Amazon browse paths (e.g. *Literature & Fiction › Literary Fiction*), one line each on why |
| Language | `book.config.json → language` |

**The listing wins.** The service prints title, subtitle and author from the listing on the title page, copyright page, running heads, spine and back cover; the manuscript's own title block (`# Title`, `### Subtitle`, `*Author*`) is replaced (the preview then shows a ⚠️ *Manuscript* line naming both values). Compare them before going on: if they differ, show both and ask which is right. If it's the listing, go on (the manuscript can be fixed later with the Ghost Writer skills); if it's the manuscript, change the listing. The front art must carry the same title and author: ask the author to check.

### AI disclosure — the author's decision, never yours
KDP asks it separately for **text**, **images** and **translations**:
- **AI-generated**: created by an AI tool, even if edited heavily afterwards → must be disclosed.
- **AI-assisted**: the author created it and used AI to brainstorm, edit, check or improve → no disclosure.

Look for evidence in `project-state.md`, `sessions/`, `demolition-history.md` and chapter history: text drafted with `/ghost-writer:write`, `write-opening`, `write-closing` or `chapter` is **AI-generated**; text the author wrote and ran through `demolish` / `integrate` / `revise` is **AI-assisted**. Use the author's answer about the cover art; ask about any translation. Recommend one answer per category with the reason, then **ask**:
> The disclosure isn't shown to readers, but a wrong answer can get the book removed. The decision is yours: what do you answer for text, images and translations?

Record **only the author's own answers**: `ai_disclosure: {"text": "...", "images": "...", "translations": "..."}`, each one of `"AI-generated"`, `"AI-assisted"`, `"none"` (no AI used) or `"to confirm"` — the service writes them as they are in `CHECKLIST.md`. If they haven't decided, send `"to confirm"` — never fill it in for them, not even with your recommendation.

### Price on Amazon (estimates, only if asked)
Royalties on amazon.com — eBook 70% for list prices $2.99–$12.99 (minus ≈ $0.15/MB delivery), else 35%; paperback 60% at $9.99 and above (50% below) of list price minus printing (black ink, regular trim: $2.30 flat for 24–110 pages, else $1.00 + $0.012/page; large trim: $2.84 flat, else $1.00 + $0.017/page). Add: *KDP shows the exact numbers; check the current values in the KDP Help pages.*

---

## Step 6 — Summary, upload, preview

Write the request to `kdp/.build/options.json` (keys exactly as below; `print_toc: null` in the config becomes the preset default, `true` or `false`; leave out any key whose value is `null` or `""`: `isbn` only with `isbn_source: "own"`, `cover_bg` only if the author chose one):
```json
{
  "formats": [...], "trim": "...", "paper": "...", "bleed": false, "finish": "...",
  "font": "...", "font_size": 11, "leading": 15, "running_heads": true, "print_toc": false,
  "dedication": "...", "isbn": null, "isbn_source": "kdp", "year": 2026, "edition": null,
  "author_line": "...", "author_bio": "...", "back_text": "...", "cover_bg": "#1d2b3a",
  "ai_disclosure": {"text": "...", "images": "...", "translations": "..."},
  "metadata": {"title": "...", "subtitle": "...", "author": "...", "series": "...",
               "description_html": "...", "keywords": [...], "categories": [...], "language": "en"}
}
```
Show one block and ask for an explicit yes:
```
KDP READY PACK — [title]
  Formats:   eBook + paperback (6 × 9 in, cream, no bleed, matte)
  Sending:   kdp/.build/my-book-final.md  (temporary — chapters 3, 5 still draft)
             kdp/cover-front.jpg  (1838 × 2775 px → 300 DPI at 6 × 9)
  eBook:     built by the service from the manuscript
  Missing:   —
  AI disclosure (your answers): text [..] · images [..] · translations [..]
  Now:       upload + preview
  Then:      the full pack, free, when you ask for it
  Upload?    (yes / no)
```
Before the yes, say clearly: *"After the upload you can still replace the **files** (3 previews in all: up to 2 fixes), but not the options or the listing: a different trim, paper, font, cover text, description or AI-disclosure answer means a new job."* Anything but a clear yes → stop, nothing sent. On yes, the privacy line (see **Files and privacy**) if not said before, then:

```bash
python3 kdp_client.py create --options kdp/.build/options.json \
  --file manuscript=kdp/.build/my-book-final.md \
  --file cover=kdp/cover-front.jpg
python3 kdp_client.py wait JOB --until preview
```
`create` creates the job, saves it in `kdp/.job.json` **before** uploading, uploads, confirms, and prints the status. Upload interrupted or links expired (1 h) → `python3 kdp_client.py upload JOB` asks for new links and resumes.

### The preview
When `wait` returns `awaiting_payment` with a `preview`:
1. Open `preview_url` in the browser (`python3 kdp_client.py open JOB preview`) and always print the link too: it shows the watermarked pages, the cover and every check.
2. `python3 kdp_client.py preview JOB` and read out, translated: trim, pages, spine, which images were built (`preview.images`; a missing one is explained by a check), the date the preview is deleted (`preview.until`); then **every** problem from `preview.preflight, errors first, each with its fix — never dropped or merged:
   ```
   ❌ Cover — Front art is 180 DPI at 6 × 9 in (minimum 200).
      How to fix: export the art at 1838 × 2775 px or larger and upload it again.
   ⚠️ eBook cover — Art is 1.5:1, cropped to 1.6:1.
      How to fix: …
   ```
   and the count of checks passed (✅) in one line. The preview page is in the book's language, but `message` / `fix` are in English: always translate them. A fix that names a pack file (`ebook/cover-ebook.jpg`, `print/…`) refers to the preview image of it on the preview page: say so.
   Then ask the author to **look at the cover** on the preview page: title and author readable on the front, the right ones, nothing important cut off. The service checks sizes and DPI, not what the art says.
3. Ask what to do:
   - **Fix and preview again** (only while `previews_left` > 0; say how many are left): help the author fix **their** files (never the pack's files; the manuscript through the normal Ghost Writer skills, then re-assemble or re-export), then `python3 kdp_client.py fix JOB --file ...` (the full list of files, sent again) and `wait JOB --until preview` → back to point 1. Options and listing stay as sent: a different trim, paper, font or listing text means a new job (with its own previews) — remind the author before they fix.
   - **Get the pack** → Step 7.
   - **Later** → the job is saved; the preview and the files stay until `pay_by`.

`previews_left` = 0 → no more fixes on this job: get the pack as it is, or start a new job.
No `preview` → say the `message` and go to Step 7, the pack is built as usual: `preview_failed` (preview couldn't be built), `preview_limit` (3 previews used), `preview_rate_limited` (too many previews today: no preview this time, the pack still works).

---

## Step 7 — Get the pack

1. Ask once for the optional email: *"Do you want the download link by email too? It works on any computer for 12 months and lets you recover the pack if you lose this project. You can also say no."* Use only an address the author types now; never one found in git, in the config or in the files.
2. `python3 kdp_client.py claim JOB` or, with an address, `python3 kdp_client.py claim JOB --email ADDRESS`.
3. `python3 kdp_client.py wait JOB --until ready` (polls every 15 s for up to 15 minutes; usually a minute).

Without an email, say it before going on: *"The pack can then be downloaded only from this project: keep a copy."* The address can be added later with the same command, as long as the pack has none.

`awaiting_upload` / `sources_expired` after the claim → the files were already deleted: `python3 kdp_client.py reupload JOB`, then `wait`.
`429 rate_limited` or `daily_limit` → too many packs today (from this connection, for this address, or in all): show the `message`; the job is saved, `/ghost-writer:export-kdp status` picks it up tomorrow.

Prefers a web page → `python3 kdp_client.py open JOB checkout` opens `checkout_url`: the same request, with a button and an optional email field.

---

## Step 8 — Download, report, checklist

When `ready`: `python3 kdp_client.py download JOB` — gets a fresh 24 h link (`POST /jobs/:id/download-link`), saves the zip in `kdp/.build/`, unpacks it into `kdp/` (an earlier, different pack there is first moved to `kdp/pack-previous/`), sets `downloaded: true`, and prints the report. Then show:

1. **Every** preflight problem from `kdp/report.json → preflight`, errors first, each with its fix, translated (same format as the preview).
2. The count of checks passed (✅), in one line.
3. `kdp/CHECKLIST.md` (translated): what to upload where and which values to copy from `metadata.json`, including the AI disclosure lines **as the author answered them**, the **Check the cover yourself** line and **You decide on KDP** (ISBN as chosen, territories and publishing rights, KDP Select, age range, list price and royalty plan; the royalty estimates in Step 5 help, if asked). If the checklist has no "You decide on KDP" section (packs built before 2026-12-04), say those points yourself.
4. Where things are: `kdp/print/interior.pdf`, `kdp/print/cover-paperback.pdf`, `kdp/ebook/book-kindle.epub`, `kdp/ebook/cover-ebook.jpg`, `kdp/metadata.json`. Offer to show `kdp/print/cover-preview.png` and a couple of interior pages (`python3 kdp_client.py render`) so the author can look at them.

If there are ❌ or ⚠️ whose fix means new files (e.g. new art): say which ones the author fixes in their files and that a corrected pack is a new job. Never "fix" the pack's files by hand. The preview link keeps working until its date, then it is deleted.

`failed` → the service's message and action word for word (support + job id).

Close:
> (only with an email) We also sent you a **download link that works on any computer for 12 months**. If it doesn't arrive in a few minutes, check the spam folder. Lost everything? `/ghost-writer:export-kdp recover` sends the links again.
> Upload on KDP is up to you: `kdp/CHECKLIST.md` has every field. Review takes up to 72 hours. Optional final checks (Kindle Previewer, epubcheck) are in the checklist.

---

## Recover — `/ghost-writer:export-kdp recover`

For packs asked for with an email (or paid for, before 2027) that can't be downloaded from here (new computer, project deleted, `kdp/.job.json` lost). A pack taken without an email can't be recovered: build a new one, it's free.

1. Say what happens: *"Enter the email you gave for your packs. The service sends it the download links of every pack linked to that address. The same answer comes back whether or not there are packs."*
2. Ask for the email. Send it only after the author types it (it is sent to the service; never saved in the project).
3. `python3 kdp_client.py recover --email ADDRESS` (`POST {API}/recover {email}`) → show the service's `message` (translated): check the inbox and the spam folder.
4. `400 bad_email` → ask again. `429 rate_limited` (at most 3 requests per address and 10 per connection, per hour) → try again in an hour.
5. Also give the web page: `{API}/recover` (works without Claude Code).

Each link in that email works on any computer while the pack exists. A pack older than 12 months is deleted: build a new one.

---

## Script: kdp_client.py

If `kdp_client.py` doesn't exist in the project root, or has no `claim` command (written by a version before 1.11), generate it now: **standard library only** (`urllib.request`, `json`, `hashlib`, `zipfile`, `argparse`, `re`, `shutil`, `time`, `webbrowser`), Python 3.9+. `pypdf` or `pymupdf` optional, only for `pdfinfo` and `render`. Exit quietly on a closed pipe (`| head`). It must:

- Resolve `API` as in **Service address**; send `Accept: application/json`, `User-Agent: ghost-writer-export-kdp`, and the job token as `Authorization: Bearer <token>` on job calls. Never print the token. Timeout 60 s (600 s for uploads).
- Store jobs in `kdp/.job.json` (`{"jobs": [{job_id, token, created, title, status, reason, checkout_url, pay_by, preview_url, previews_left, downloaded, files: [{role, name, path, sha256, size}]}]}`), written atomically (temp file + rename), refusing to write if git doesn't ignore it. `status` is always the service's; `downloaded` is a separate `true`/`false` flag (the service has no "downloaded" status).
- `kdp/.job.json` missing or the job not in it → say so and point to `/ghost-writer:export-kdp recover` for packs linked to an email; exit 1.
- Service contract: `POST /jobs` → `201 {job_id, job_token, uploads: [{name, url}], checkout_url, price}` (`checkout_url` = the page where the person asks for the pack). `POST /jobs/:id/claim {email?}` → the status object plus `email_saved`; safe to repeat. `POST /jobs/:id/upload-urls` → `{uploads, previews_left, previews_left_after_upload}` (`previews_left` before this upload; `previews_left_after_upload`, when present, is what's left once it is previewed — say that number). Upload = `PUT` the bytes to `uploads[].url` with `Content-Length` only — **no** `Authorization` header (the URL is signed). `POST /jobs/:id/download-link` → `{download_url, expires_in}`; the download is a plain `GET`, no token. `GET /jobs/:id`, `POST /jobs/:id/uploaded` → the status object.
- On HTTP errors print `ERROR <status> <error>` with a plain explanation and exit 1: connection errors → service unreachable; `404 not_found` on a job → unknown job or wrong token (the local record may be from another server); `409 status_<s>` → the job is now `<s>`, run `status`; `409 preview_limit` → no previews left, get the pack or start a new job; `409 upload_first` → upload the files before the claim; `409 payment_required` → the service is not free now, use `open JOB checkout`; `429 daily_limit` → no more packs today, try tomorrow; `400 missing_upload:<name>` → that file didn't arrive, run `upload`; `400 bad_file_size:<name>` → empty or over 5 GB; `400 bad_email` → not an email address; `429 rate_limited` → too many requests (new jobs: 10 per hour per connection; previews: 15 per day; packs: 20 per day, 5 per address; recovery: 3 per address and 10 per connection per hour), try again later — print the service's `message`.
- Print, for every status it receives, `status`, `reason`, `message`, `action`, and when present `checkout_url`, `pay_by`, `preview_url`, `previews_left`, `preview` (and `error` when `failed`, as a detail for support) — never hide them.
- `pending` shows each `expired` job once (stored flag `expired_shown: true`), then leaves it out; downloaded jobs are left out too. `status` with no JOB = `pending`.
- When a status no longer carries `checkout_url` / `pay_by` (pack asked for), clear them in `.job.json`.
- Preflight lines (preview and `report.json → preflight`) are `{area, level, message, fix}`, `level` = `error` / `warn` / `ok` → ❌ / ⚠️ / ✅. `report.json` also holds `ok`, `ebook_built_from_manuscript`, `ebook`, `interior`, `print`, `cover`: print a one-line summary of those, then the preflight.
- The zip has no top-level folder: `print/`, `ebook/`, `CHECKLIST.md`, `metadata.json`, `report.json`.
- `preview_url` carries its own view parameter (`t=`), not the job token: it may be shown and opened.

Subcommands:
| Command | Does |
|---|---|
| `pricing` | `GET /pricing` → prints `free`, `price_now.label`, `price_now.amount` + currency, `vat_included`, `includes` |
| `assemble [--out PATH]` | temporary manuscript from `chapters/` in outline order (see Step 3); prints the path and the chapters whose `status` isn't `complete`. Order: the `**File**:` lines of `outline.md`, then `00-*` first and `99-*` last, any other chapter files sorted by name at the end. Title/subtitle from `book.config.json`, author from `author_profile.name`. Chapter heading: frontmatter `title`, else the file's first `# ` heading, else the file name. Drop frontmatter and everything from `## Demolition Log` on; demote headings inside chapters by one level below `##` |
| `pdfinfo FILE` | page size in inches, page count, matching KDP trim (± 0.01 in; with or without bleed) |
| `imginfo FILE [--trim 6x9]` | pixel size read from the PNG / JPEG header (standard library; TIFF only with Pillow, else "size unknown, the preview will check it"), the DPI it gives at the trim (300 needed, under 200 is an error), and its ratio vs the eBook's 1.6:1 |
| `create --options F --file role=PATH ...` | roles `manuscript`, `pdf`, `epub`, `cover`; refuses `manuscript` + `pdf` together; renames to the fixed names; `POST /jobs {options, files:[{name,size}], src: "plugin"}`; saves the job (`job_id`, `job_token`, `checkout_url`) to `kdp/.job.json` **as soon as the response arrives**, before anything else — on an unexpected response shape, print the keys received and stop (never lose a created job); `PUT` each file to its `uploads[].url` (body = bytes, `Content-Length`); `POST /jobs/:id/uploaded` |
| `upload JOB` | `POST /jobs/:id/upload-urls` (no body: the files declared at `create`), `PUT` each file, then `POST /jobs/:id/uploaded` — the first upload's preview is one of the 3 |
| `reupload JOB [--accept-changes]` | like `upload`, for `sources_expired`; checks each stored `sha256` first and, if a file changed or is missing, lists them and exits 2 without sending: the author decides (restore the original, send the current one with `--accept-changes`, or stop) |
| `fix JOB --file role=PATH ...` | after a preview, before the claim, `previews_left` > 0: `POST /jobs/:id/upload-urls {files:[{name,size}]}` → `{uploads, previews_left}` (the new list replaces the old one; the old files and preview are deleted; `409 preview_limit` / `status_<s>` → no more fixes), `PUT` each file, `POST /jobs/:id/uploaded` → `previewing`; updates the stored files and hashes |
| `status [JOB]` / `pending` | `GET /jobs/:id` for one job / every job not `downloaded` and not `expired`; updates `.job.json` |
| `wait JOB [--until preview\|ready] [--interval 15] [--timeout 900]` | polls `GET /jobs/:id` (every 5 s while `previewing`), prints each change; `preview` stops at `awaiting_payment` (with or without a preview); both stop at `ready`, `failed`, `expired`, `awaiting_upload`, or timeout |
| `preview JOB` | `GET /jobs/:id` → prints `preview` (trim, pages, `spine_in`, errors, warnings, `images`, `until`), `previews_left`, `pay_by`, then every `preview.preflight` line (icon, area, message, fix), errors first, then warnings, then ok. Never scrapes the preview page. `preview` null → prints the status and `reason` |
| `claim JOB [--email ADDRESS]` | `POST /jobs/:id/claim {email?}` → prints the status and `email_saved`; never stores the address |
| `open JOB preview\|checkout` | opens `preview_url` / `checkout_url` with `webbrowser` and prints it (no browser → just the link) |
| `download JOB` | `POST /jobs/:id/download-link`, downloads, unpacks into `kdp/` (rejecting absolute or `..` paths; earlier `print/`, `ebook/`, `CHECKLIST.md`, `metadata.json`, `report.json` moved to `kdp/pack-previous/` first, unless identical to the new ones), prints the report: every `report.json → preflight` line (icon, area, message, `fix`), errors first |
| `report [PATH]` | prints the report of an already unpacked pack (default `kdp/report.json`) |
| `render [--pages 1,3,7]` (default: 1, 3 and the first chapter's page) | optional (needs `pymupdf`): renders a few interior pages to PNG in `kdp/.build/render/` and prints their paths with `kdp/print/cover-preview.png`; without it, print the paths of the PDFs and the PNG to open in a viewer |
| `recover --email ADDRESS` | `POST /recover {email}` (no token) → prints `message`; never stores the address |

`JOB` can be the full id or its first 8 characters.

---

## Entry points (one line, never pushy)

- End of `/ghost-writer:manuscript-final` and `/ghost-writer:finish`: *"Ready for Amazon? `/ghost-writer:export-kdp` builds a free KDP Ready Pack: print-ready paperback, cover, Kindle eBook, checklist."*
- `/ghost-writer:resume` and `/ghost-writer:session-start`: if `kdp/.job.json` has a job not downloaded, one line from Step 0.
- `/ghost-writer:help` → PUBLISH.
