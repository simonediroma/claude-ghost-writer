---
description: KDP Ready Pack — a PAID service (the skill is free, the pack is paid; the price is shown before anything is uploaded). Turns the book, finished or not, or the author's own PDF / EPUB / front cover art into a pack ready for Amazon KDP — print-ready paperback interior, full wrap cover, optimised Kindle EPUB, eBook cover, listing metadata, preflight report with a fix for every problem and an upload checklist. Payment can come later; pending jobs are remembered. Never uploads to KDP, never generates cover art, never answers the AI disclosure for the author.
---

# Skill: Export KDP (KDP Ready Pack — paid service)

> **Language**: `book.config.json → language`. Author may write in any language; always reply in the configured one. Default: English. Messages, actions and fixes that come from the service are in English: show them **translated, complete, never summarised away**.

Usage:
- `/ghost-writer:export-kdp` — pending jobs first, then the full flow (sources → options → cover → listing → price and OK → upload → payment → pack)
- `/ghost-writer:export-kdp status` — pending jobs only: payment link, progress, download
- `/ghost-writer:export-kdp download` — download (again) the pack of a ready job

**This is a paid service.** The skill is part of the free plugin; building the pack runs on the Ghost Writer servers and costs the price returned by the service (one payment per pack). Say it in the first message, show the price **before** any upload, and send nothing without the author's explicit OK. Never present the pack as free.

What the skill **never** does:
- upload anything to KDP (the pack's `CHECKLIST.md` tells the author what to upload, field by field);
- generate, edit or draw on cover art (the author supplies front art **with the title already on it**);
- answer the AI disclosure for the author (it recommends; the author decides);
- modify chapters, the manuscript or the author's own files (everything it makes lives in `kdp/`);
- print the job token in the chat or write it in a tracked file.

---

## Service address

`API` = first of:
1. `book.config.json → kdp.api_url`
2. environment variable `GHOST_WRITER_KDP_API`
3. default `https://api.claudeghostwriter.com`

`kdp.api_url` is for testing (e.g. a local server); authors normally never set it.

All calls are HTTPS JSON. If the service doesn't answer (connection refused, DNS error, timeout, 5xx):
> The KDP Ready Pack service isn't reachable right now ([short reason]). Nothing was sent and nothing was charged. Try again later.

and stop. Never fall back to building the pack locally.

---

## Files and privacy

| Path | Tracked by git | Content |
|---|---|---|
| `kdp/.jobs.json` | **no** | jobs: id, token, checkout link, status, the sources sent (paths + sha256) |
| `kdp/.build/` | **no** | temporary manuscript, request options, downloaded zip |
| `kdp/pack/` | your choice | the unpacked KDP Ready Pack |
| `kdp/` (anything else) | yes | the author's own files: `interior.pdf`, `book.epub`, `cover-front.jpg`… |
| `book.config.json → kdp` | yes | preferences (trim, paper, font…) — **never** the token |

On first run make sure the project `.gitignore` contains these two lines (append them if missing, say so in one line):
```
kdp/.jobs.json
kdp/.build/
```
Then run `git check-ignore -q kdp/.jobs.json` (in a git repository): if it isn't ignored, stop and fix `.gitignore` before writing the file.

Before the first upload, tell the author once what leaves the computer:
> The files listed above are sent to the Ghost Writer servers only to build your pack. Your sources are deleted after 7 days; the pack is kept for 12 months so you can download it again. Payment is handled by Lemon Squeezy.

---

## Step 0 — Pending jobs (always first)

If `kdp/.jobs.json` exists, run `python3 kdp_client.py pending` (see **Script**). For each job not yet downloaded, show the service's `message` and `action` (translated) and offer the one useful thing:

| Status | Tell the author | Offer |
|---|---|---|
| `awaiting_payment` | payment pending, pay by `pay_by` | the `checkout_url` again; after paying, `/ghost-writer:export-kdp status` |
| `awaiting_upload` (no reason) | files not (fully) uploaded | upload them now: `python3 kdp_client.py upload JOB` |
| `awaiting_upload` + `sources_expired` | paid, but the files were deleted before payment arrived — **no extra cost** | re-upload: `python3 kdp_client.py reupload JOB` (asks for new links, sends the same files, confirms) |
| `queued` / `processing` | paid, being built (a few minutes) | wait: `python3 kdp_client.py wait JOB` |
| `ready` | pack ready, available until the date in `message` | download now (Step 8) |
| `failed` | problem on the service's side, not the author's; **no extra cost** | the support action with the job id, word for word |
| `expired` | per `reason`: `unpaid`, `never_uploaded`, `pack_expired` | the `action` (for `unpaid` it includes a link to pay anyway) |

`/ghost-writer:export-kdp status` stops here. With no argument, if a job is pending ask whether to continue with it or start a new pack (a new pack is a new payment: say so).

---

## Step 1 — What it is, what it costs

Call `python3 kdp_client.py pricing` (`GET {API}/pricing`). Show:
> **KDP Ready Pack — paid service: [display] per pack.**
> You get: [includes, translated, as a short list].
> Nothing is uploaded and nothing is charged until you say so. You pay on a Lemon Squeezy page (now or later: the job waits for you).

If pricing fails (service unreachable, or `503 price_not_configured`): stop — never upload without showing the price.

If the author doesn't want to proceed, point to the free path in one line: `/ghost-writer:export-epub`, `/ghost-writer:export-pdf` and the free manual guide at claudeghostwriter.com/guides/publish-on-amazon-kdp/.

---

## Step 2 — Sources

Look for, in this order, and propose a plan the author confirms:

1. **The author's own files.** Search the project (skip `.git/`, `kdp/.build/`, `kdp/pack/`, `podcast/`, `docs/`, `node_modules/`) for `*.pdf`, `*.epub`, `*.jpg`, `*.jpeg`, `*.png`, `*.tif`, `*.tiff`; `kdp/` first. Ignore the plugin's own exports unless the author picks them (`manuscript/*.pdf` from export-pdf is a reading copy, **not** a print interior). For each candidate, ask what it is:
   - **print interior PDF** (sent *instead of* the manuscript): read its page size with `python3 kdp_client.py pdfinfo FILE` and say it: *"6.00 × 9.00 in = KDP 6x9, 212 pages"*. That sets `trim` (and `bleed` if it's trim + 0.125 × 0.25 in). Not a KDP size → say so and that the service will report it with the fix. Skip the font, size, running-head and TOC questions: they don't apply.
   - **EPUB** for Kindle;
   - **front cover art** (title already on it);
   - or *not for KDP* (ignore).
2. **Ghost Writer files**: `manuscript/[title]-final.md` (from `/ghost-writer:finish` / `manuscript-final`) and `manuscript/[title]-final.epub` (from `/ghost-writer:export-epub`). If the EPUB is older than the manuscript, say so and offer to re-export it first.
3. **Unfinished book** — no final manuscript: assemble a temporary one with `python3 kdp_client.py assemble`, in the same format as `manuscript-final` (`# Title`, `### Subtitle`, `*Author*`, `---`, `## Chapter` sections separated by `---`), chapters in **outline order**, frontmatter and `## Demolition Log` sections removed, into `kdp/.build/[slug]-final.md`. Say **once** which chapters are not `complete` (e.g. *"Chapters 3 and 5 are still draft: the pack will show them as they are now."*). Warn, never block. No EPUB in this case → offer `/ghost-writer:export-epub` (it needs `manuscript-final`, so usually: "eBook skipped this time").

Rules: **one** interior source (own PDF *or* manuscript, never both: the service ignores the PDF when a manuscript is sent); at most one EPUB and one front art. Formats decide what is needed: eBook → EPUB + front art; paperback → interior + front art. Missing pieces are allowed: the service delivers the rest and lists what's missing with its fix — tell the author beforehand what will be missing.

Files are sent under fixed names: manuscript `[slug]-final.md`, `interior.pdf`, `book.epub`, `cover-front.[ext]`. Front art: show its size in pixels and the DPI it gives at the trim size (300 needed; e.g. 6 × 9 needs ≥ 1838 × 2775 px). Low DPI is reported by the service as an error with the fix; say it now so the author can swap the file.

---

## Step 3 — Options

Defaults from `book.config.json → kdp` if present; ask only what's missing, one short block. Save the answers in `book.config.json → kdp` (create it):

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
- **Trim**: recommend by preset — fiction, biography, essay → `6x9` (`5.5x8.5` under ~200 pages); manual → `6x9` or `7x10`; fable, children's book → `8.5x8.5` or `8.25x8.25`. Allowed: `5x8`, `5.25x8`, `5.5x8.5`, `6x9`, `6.14x9.21`, `7x10`, `8.25x8.25`, `8.5x8.5`, `8.5x11`, `8.27x11.69`.
- **Paper**: `cream` for fiction and narrative, `white` for non-fiction and anything with images, `color` only for colour interiors.
- **Bleed**: `false` unless images reach the page edge.
- **Finish**: `matte` or `glossy` (chosen on KDP; written in the checklist).
- **Font**: `EB Garamond` (default), `Crimson Pro` or `Libre Baskerville`; size 11/15 by default.
- **Print table of contents**: default on for essay, manual, biography; off for fiction, fable, children's book.
- **Running heads** (author left, chapter right): default on. **Dedication**: optional.
- **ISBN**: free KDP ISBN (`isbn_source: "kdp"`, "Independently published", usable only on KDP) or their own (`isbn_source: "own"` + the number, it goes on the copyright page).

---

## Step 4 — Cover

Only the author's art. Ask for the front art file (title already on it) if Step 2 didn't find one; copy it to `kdp/cover-front.[ext]` if it lives elsewhere. No art → the pack contains the exact cover sizes (`print/cover-spec.json`) for a designer or KDP Cover Creator: say so and go on.

For the paperback wrap ask for:
- **back cover text** — offer to draft 100–150 words from the description (Step 5), in the author's voice; the author edits and approves it;
- **author line** or a short **bio** (optional);
- **background colour** of back and spine (`#rrggbb`; default: sampled by the service from the left edge of the front art).

If the art was made with an AI tool, note it for the AI disclosure.

---

## Step 5 — Listing and AI disclosure

Draft each field from `book.config.json`, `outline.md`, `book-memory.md` and the manuscript; present one at a time; the author edits and approves:

| Field | Rule |
|---|---|
| Title, subtitle | From `book.config.json` / the manuscript. Warn: hard to change after publishing |
| Author | As on the cover. Series only if the author says so |
| Description | 150–300 words, ≤ 4,000 characters. Hook, stakes or promise, who it's for. No spoilers, reviews, price, "best-seller". Tags allowed: `<b> <i> <u> <br> <p> <h4> <h5> <h6> <ul> <ol> <li>` |
| Keywords | 7 phrases, ≤ 50 characters each — phrases readers type, not single words, not title words, no author names, no "Kindle", no "free" |
| Categories | 3 Amazon browse paths (e.g. *Literature & Fiction › Literary Fiction*), one line each on why |
| Language | `book.config.json → language` |

### AI disclosure (the author's decision)
KDP asks it separately for **text**, **images** and **translations**:
- **AI-generated**: created by an AI tool, even if edited heavily afterwards → must be disclosed.
- **AI-assisted**: the author created it and used AI to brainstorm, edit, check or improve → no disclosure.

Look for evidence in `project-state.md`, `sessions/`, `demolition-history.md` and chapter history: text drafted with `/ghost-writer:write`, `write-opening`, `write-closing` or `chapter` is **AI-generated**; text the author wrote and ran through `demolish` / `integrate` / `revise` is **AI-assisted**. Ask about the cover art and any translation. Recommend one answer per category with the reason, then:
> The disclosure isn't shown to readers, but a wrong answer can get the book removed. The decision is yours.

Record **only the author's words**: `ai_disclosure: {"text": "...", "images": "...", "translations": "..."}`. If they haven't decided, send `"to confirm"` — never fill it for them.

### Price on Amazon (estimates)
Optional: if the author asks, show royalties for amazon.com — eBook 70% for $2.99–$9.99 (minus ≈ $0.15/MB delivery), else 35%; paperback 60% (50% below $9.99) of list price minus printing (black ink ≈ $2.30 for 24–108 pages, ≈ $1.00 + $0.012/page for 110–828). Add: *KDP shows the exact numbers; check the current values in the KDP Help pages.*

---

## Step 6 — Summary and OK

Write the request to `kdp/.build/options.json` (keys exactly as below; omit empty ones):
```json
{
  "formats": [...], "trim": "...", "paper": "...", "bleed": false, "finish": "...",
  "font": "...", "font_size": 11, "leading": 15, "running_heads": true, "print_toc": false,
  "dedication": "...", "isbn": null, "isbn_source": "kdp", "year": 2026, "edition": "...",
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
             manuscript/my-book-final.epub
             kdp/cover-front.jpg  (1800 × 2700 px → 300 DPI at 6 × 9)
  Missing:   —
  Price:     [display] — paid on Lemon Squeezy, now or later
  Proceed?   (yes / no)
```
Anything but a clear yes → stop, nothing sent.

---

## Step 7 — Send and pay

```bash
python3 kdp_client.py create --options kdp/.build/options.json \
  --file manuscript=kdp/.build/my-book-final.md --file epub=manuscript/my-book-final.epub \
  --file cover=kdp/cover-front.jpg
```
It creates the job, saves it in `kdp/.jobs.json` **before** uploading, uploads, confirms, and prints the job id, status, `message`, `action`, `checkout_url` and `pay_by`. Then:
> Files received. **Pay here to start the pack: [checkout_url]** ([display]). You can pay now or later — until [pay_by] the pack starts right away; after that I'll ask you to upload the files again, at no extra cost. Your job is saved: `/ghost-writer:export-kdp status` (or `resume` / `session-start`) will remind you.

Upload interrupted or links expired (1 h) → `python3 kdp_client.py upload JOB` asks for new links and resumes.

---

## Step 8 — Wait, download, report

`python3 kdp_client.py wait JOB` polls every 15 s for up to 15 minutes and prints each status change with its `message` and `action`. While `awaiting_payment`, remind the author of the link once; if the time runs out, stop politely: *"Pay whenever you like; `/ghost-writer:export-kdp status` picks it up."*

When `ready`: `python3 kdp_client.py download JOB` — gets a fresh 24 h link (`POST /jobs/:id/download-link`), saves the zip in `kdp/.build/`, unpacks it into `kdp/pack/` (an existing `kdp/pack/` is first moved to `kdp/pack-previous/`), marks the job `downloaded`, and prints the report. Then show:

1. **Every** preflight problem from `report.json → preflight`, errors first, each with its fix, translated — never dropped or merged:
   ```
   ❌ Cover — Front art is 180 DPI at 6 × 9 in (minimum 200).
      How to fix: export the art at 1838 × 2775 px or larger and regenerate.
   ⚠️ eBook cover — Art is 1.5:1, cropped to 1.6:1.
      How to fix: …
   ```
2. The count of checks passed (✅), in one line.
3. The upload steps from `kdp/pack/CHECKLIST.md` (translated), including the AI disclosure lines **as the author answered them**.
4. Where things are: `kdp/pack/print/interior.pdf`, `print/cover-paperback.pdf`, `ebook/book-kindle.epub`, `ebook/cover-ebook.jpg`, `metadata.json`. Offer to render `print/cover-preview.png` and a couple of interior pages so the author can look at them.

If there are ❌: say which ones the author fixes in their files and that a corrected pack is a new job (new payment), so it's worth fixing everything first. Never "fix" the pack's files by hand.

`failed` → the service's message and action word for word (support + job id, no extra cost).

Close:
> Upload on KDP is up to you: `kdp/pack/CHECKLIST.md` has every field. Review takes up to 72 hours. Optional final checks (Kindle Previewer, epubcheck) are in the checklist. The download link can be renewed any time for 12 months: `/ghost-writer:export-kdp download`.

---

## Script: kdp_client.py

If `kdp_client.py` doesn't exist in the project root, generate it now: **standard library only** (`urllib.request`, `json`, `hashlib`, `zipfile`, `argparse`, `re`, `shutil`, `time`), Python 3.9+. `pypdf` or `pymupdf` optional, only for `pdfinfo`. It must:

- Resolve `API` as in **Service address**; send `Accept: application/json`, a `User-Agent: ghost-writer-export-kdp`, and the job token as `Authorization: Bearer <token>` on job calls. Never print the token. Timeout 60 s (600 s for uploads).
- Store jobs in `kdp/.jobs.json` (`{"jobs": [{job_id, token, created, title, status, reason, checkout_url, pay_by, downloaded, files: [{role, name, path, sha256, size}]}]}`), written atomically (temp file + rename), refusing to write if git doesn't ignore it.
- On HTTP errors print `ERROR <status> <error>` with a plain explanation and exit 1: connection errors → service unreachable; `404 not_found` on a job → unknown job or wrong token (the local record may be from another server); `409 status_<s>` → the job is now `<s>`, run `status`; `400 missing_upload:<name>` → that file didn't arrive, run `upload`; `400 bad_file_size:<name>` → empty or over 5 GB; `503 price_not_configured` → service not open yet.
- Print, for every status it receives, `status`, `reason`, `message`, `action` (and `checkout_url`, `pay_by` while unpaid; `error` when `failed`, as a detail for support) — never hide them.
- `pending` shows each `expired` job once, then leaves it out; downloaded jobs are left out too.

Subcommands:
| Command | Does |
|---|---|
| `pricing` | `GET /pricing` → prints `display` and `includes` |
| `assemble [--out PATH]` | temporary manuscript from `chapters/` in outline order (see Step 2); prints the path and the chapters whose `status` isn't `complete`. Order: the `**File**:` lines of `outline.md`, then `00-*` first and `99-*` last, any other chapter files sorted by name at the end. Title/subtitle from `book.config.json`, author from `author_profile.name`. Chapter heading: frontmatter `title`, else the file's first `# ` heading, else the file name. Drop frontmatter and everything from `## Demolition Log` on; demote headings inside chapters by one level below `##` |
| `pdfinfo FILE` | page size in inches, page count, matching KDP trim (± 0.01 in; with or without bleed) |
| `create --options F --file role=PATH ...` | roles `manuscript`, `pdf`, `epub`, `cover`; refuses `manuscript` + `pdf` together; renames to the fixed names; `POST /jobs {options, files:[{name,size}]}`; saves the job; uploads; `POST /jobs/:id/uploaded` |
| `upload JOB` | `POST /jobs/:id/upload-urls`, `PUT` each file (body = bytes, `Content-Length`), then `POST /jobs/:id/uploaded` |
| `reupload JOB [--accept-changes]` | like `upload`, for `sources_expired`; checks each stored `sha256` first and, if a file changed or is missing, lists them and exits 2 without sending: the author decides (restore the original, send the current one with `--accept-changes`, or stop) |
| `status [JOB]` / `pending` | `GET /jobs/:id` for one job / every job not `downloaded` and not `expired`; updates `.jobs.json` |
| `wait JOB [--interval 15] [--timeout 900]` | polls `GET /jobs/:id`, prints each change; exits on `ready`, `failed`, `expired`, `awaiting_upload`, or timeout |
| `download JOB` | `POST /jobs/:id/download-link`, downloads, unpacks into `kdp/pack/` (rejecting absolute or `..` paths), prints the report: every `report.json → preflight` line (icon, area, message, `fix`), errors first |
| `report [PATH]` | prints the report of an already unpacked pack (default `kdp/pack/report.json`) |

`JOB` can be the full id or its first 8 characters.

---

## Entry points (one line, never pushy)

- End of `/ghost-writer:manuscript-final` and `/ghost-writer:finish`: *"Ready for Amazon? `/ghost-writer:export-kdp` builds a KDP Ready Pack (paid service, price shown before anything is sent)."*
- `/ghost-writer:resume` and `/ghost-writer:session-start`: if `kdp/.jobs.json` has a job not downloaded, one line from Step 0.
- `/ghost-writer:help` → PUBLISH.
