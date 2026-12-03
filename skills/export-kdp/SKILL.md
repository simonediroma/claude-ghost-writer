---
description: KDP Ready Pack — a PAID service (the skill is free, the pack is paid; the price comes from the service and is shown before anything is sent). Turns the book, or the author's own PDF / EPUB / front cover art, into a pack ready for Amazon KDP — print-ready paperback interior, full wrap cover, optimised Kindle EPUB, eBook cover, listing metadata, preflight report with a fix for every problem and an upload checklist. Free watermarked preview before paying (fix and re-upload up to 3 times); payment can come later; pending jobs are remembered; packs are recoverable by email. Never uploads to KDP, never generates cover art, never answers the AI disclosure for the author.
---

# Skill: Export KDP (KDP Ready Pack — paid service)

> **Language**: `book.config.json → language`. Author may write in any language; always reply in the configured one. Default: English. Messages, actions and fixes that come from the service are in English: show them **translated, complete, never summarised away**.

Usage:
- `/ghost-writer:export-kdp` — pending jobs first, then the full flow (book check → price and OK → options, cover, listing, AI disclosure → upload → free preview → fix or pay → pack)
- `/ghost-writer:export-kdp status` — pending jobs only: preview, payment link, progress, download
- `/ghost-writer:export-kdp download` — download (again) the pack of a ready job
- `/ghost-writer:export-kdp recover` — get every paid pack back by email (lost project, new computer)

**This is a paid service.** The skill is part of the free plugin; building the pack runs on the Ghost Writer servers and costs the price returned by `GET /pricing` (one payment per pack, VAT included). Say it in the first message, show the price **before** anything is sent, and send nothing without the author's explicit OK. Never present the pack as free: only the **preview** is free.

What the skill **never** does:
- upload anything to Amazon KDP (the pack's `CHECKLIST.md` tells the author what to upload, field by field);
- generate, edit or draw on cover art (the author supplies front art **with the title already on it**);
- answer the AI disclosure for the author (it recommends; the author decides);
- pay, or fill in the checkout for the author (it opens the link; the author pays);
- modify chapters, the manuscript or the author's own files;
- print the job token in the chat or write it in a tracked file.

---

## Service address

`API` = first of:
1. `book.config.json → kdp.api_url`
2. environment variable `GHOST_WRITER_KDP_API`
3. default `https://api.claudeghostwriter.com`

`kdp.api_url` is for testing (e.g. a local `wrangler dev`); authors normally never set it.

All calls are HTTPS JSON. If the service doesn't answer (connection refused, DNS error, timeout, 5xx):
> The KDP Ready Pack service isn't reachable right now ([short reason]). Nothing was sent and nothing was charged. Try again later.

and stop. Never fall back to building the pack locally.

---

## Files and privacy

| Path | Tracked by git | Content |
|---|---|---|
| `kdp/.job.json` | **no** | jobs: id, token, checkout link, status, preview link, the sources sent (paths + sha256) |
| `kdp/.build/` | **no** | temporary manuscript, request options, downloaded zip |
| `kdp/print/`, `kdp/ebook/`, `kdp/CHECKLIST.md`, `kdp/metadata.json`, `kdp/report.json` | author's choice | the unpacked KDP Ready Pack |
| `kdp/` (anything else) | yes | the author's own files: `interior.pdf`, `book.epub`, `cover-front.jpg`… |
| `book.config.json → kdp` | yes | preferences (trim, paper, font…) — **never** the token |

On first run make sure the project `.gitignore` contains these two lines (append them if missing, say so in one line):
```
kdp/.job.json
kdp/.build/
```
Then run `git check-ignore -q kdp/.job.json` (in a git repository): if it isn't ignored, stop and fix `.gitignore` before writing the file.

Before the first upload, tell the author once what leaves the computer:
> The files listed above are sent to the Ghost Writer servers only to build your preview and your pack. Your files and the preview are deleted 7 days after the upload; if you don't buy, nothing is kept. A paid pack is kept for 12 months. Payment is handled by Stripe, which gives us your email address: we use it only to send you the pack and to let you recover it.

---

## Step 0 — Pending jobs (always first)

If `kdp/.job.json` exists, run `python3 kdp_client.py pending` (see **Script**). For each job not yet downloaded, show the service's `message` and `action` (translated) and offer the one useful thing:

| Status (+ reason) | Tell the author | Offer |
|---|---|---|
| `awaiting_upload` | files not (fully) uploaded | upload them now: `python3 kdp_client.py upload JOB` |
| `awaiting_upload` + `sources_expired` | paid, but the files were deleted before payment arrived — **no extra cost** | re-upload: `python3 kdp_client.py reupload JOB` (checks the files are the same, asks for new links, confirms) |
| `previewing` | the free preview is being built (a minute or two) | wait: `python3 kdp_client.py wait JOB` → Step 6 |
| `awaiting_payment` with `preview` | preview ready until `pay_by` | Step 6: open `preview_url`, read out the problems, fix (if `previews_left` > 0) or pay |
| `awaiting_payment` + `preview_failed` / `preview_limit` / `preview_rate_limited`, or no preview | files received, payment pending (no preview this time; the pack is not affected) | the `checkout_url` again (Step 7) |
| `queued` / `processing` | paid, being built (a few minutes) | wait: `python3 kdp_client.py wait JOB --until ready` |
| `ready` | pack ready, available until the date in `message` | download now (Step 8) |
| `failed` | problem on the service's side, not the author's; **no extra cost** | the support action with the job id, word for word |
| `expired` | per `reason`: `unpaid`, `never_uploaded`, `pack_expired` | the `action` (for `unpaid` it includes a link to pay anyway) |

`/ghost-writer:export-kdp status` stops here. With no argument, if a job is pending ask whether to continue with it or start a new pack (a new pack is a new payment: say so).

A job missing from `kdp/.job.json` (other computer, deleted project) can't be resumed from here: point to `/ghost-writer:export-kdp recover` for paid packs.

---

## Step 1 — Is the book finished?

Read `outline.md` (chapter statuses) and look for `manuscript/[title]-final.md`.

- **Finished** — every chapter `complete` and the final manuscript exists and is newer than every chapter file → say it in one line and go on.
- **Final manuscript missing or older than a chapter** → recommend `/ghost-writer:finish` (or `/ghost-writer:manuscript-final`) first: the pack is built from what is sent, and a corrected pack is a new payment.
- **Chapters not `complete`** → name them once (*"Chapters 3 and 5 are still draft"*) and recommend finishing first.

The author may go on anyway (the free preview shows the result before paying): warn, never block. Skip this step when the author brings their own interior PDF (Step 3).

---

## Step 2 — What it is, what it costs (OK before anything else)

Call `python3 kdp_client.py pricing` (`GET {API}/pricing`). Show:
> **KDP Ready Pack — paid service: [price_now.label] per book**, VAT included, one-time payment.
> You get: [includes, translated, as a short list].
> First you get a **free preview** (watermarked pages, cover and the list of problems with how to fix them); you can fix your files and preview again up to 3 times. You pay only if you want the pack, on a Stripe page, now or later.
> Shall we prepare it? (yes / no)

`price_now.label` reads e.g. *"launch price 23 USD, then 29 USD"*: show it as it is (translated). Never call it a discount and never invent a "was" price.

If pricing fails (service unreachable, error, or no price): stop — never upload without showing the price.

Anything but a yes: point to the free path in one line — `/ghost-writer:export-epub`, `/ghost-writer:export-pdf` and the free manual guide at claudeghostwriter.com/guides/publish-on-amazon-kdp/ — and stop.

---

## Step 3 — Sources

Look for, in this order, and propose a plan the author confirms:

1. **The author's own files.** Search the project (skip `.git/`, `kdp/.build/`, `kdp/print/`, `kdp/ebook/`, `podcast/`, `docs/`, `node_modules/`) for `*.pdf`, `*.epub`, `*.jpg`, `*.jpeg`, `*.png`, `*.tif`, `*.tiff`; `kdp/` first. Ignore the plugin's own exports unless the author picks them (`manuscript/*.pdf` from export-pdf is a reading copy, **not** a print interior). For each candidate, ask what it is:
   - **print interior PDF** (sent *instead of* the manuscript): read its page size with `python3 kdp_client.py pdfinfo FILE` and say it: *"6.00 × 9.00 in = KDP 6x9, 212 pages"*. That sets `trim` (and `bleed` if it's trim + 0.125 × 0.25 in). Not a KDP size → say so and that the preview will report it with the fix. Skip the font, size, running-head and TOC questions: they don't apply.
   - **EPUB** for Kindle;
   - **front cover art** (title already on it);
   - or *not for KDP* (ignore).
2. **Ghost Writer files**: `manuscript/[title]-final.md` and `manuscript/[title]-final.epub` (from `/ghost-writer:export-epub`). If the EPUB is older than the manuscript, say so and offer to re-export it first.
3. **Unfinished book** (the author chose to go on in Step 1): assemble a temporary manuscript with `python3 kdp_client.py assemble`, in the same format as `manuscript-final` (`# Title`, `### Subtitle`, `*Author*`, `---`, `## Chapter` sections separated by `---`), chapters in **outline order**, frontmatter and `## Demolition Log` sections removed, into `kdp/.build/[slug]-final.md`. No EPUB in this case → "eBook skipped this time" unless the author has their own.

Rules: **one** interior source (own PDF *or* manuscript, never both: the service ignores the PDF when a manuscript is sent); at most one EPUB and one front art. Formats decide what is needed: eBook → EPUB + front art; paperback → interior + front art. Missing pieces are allowed: the service delivers the rest and lists what's missing with its fix — tell the author beforehand what will be missing.

Files are sent under fixed names: manuscript `[slug]-final.md`, `interior.pdf`, `book.epub`, `cover-front.[ext]`. Front art: show its size in pixels and the DPI it gives at the trim size (300 needed; e.g. 6 × 9 needs ≥ 1838 × 2775 px; under 200 DPI is an error). Say it now so the author can swap the file before the preview.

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
- **back cover text** — offer to draft 100–150 words from the description (Step 5), in the author's voice; the author edits and approves it;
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
| Keywords | up to 7 phrases, ≤ 50 characters each — phrases readers type, not single words, not title words, no author names, no "Kindle", no "free" |
| Categories | 3 Amazon browse paths (e.g. *Literature & Fiction › Literary Fiction*), one line each on why |
| Language | `book.config.json → language` |

### AI disclosure — the author's decision, never yours
KDP asks it separately for **text**, **images** and **translations**:
- **AI-generated**: created by an AI tool, even if edited heavily afterwards → must be disclosed.
- **AI-assisted**: the author created it and used AI to brainstorm, edit, check or improve → no disclosure.

Look for evidence in `project-state.md`, `sessions/`, `demolition-history.md` and chapter history: text drafted with `/ghost-writer:write`, `write-opening`, `write-closing` or `chapter` is **AI-generated**; text the author wrote and ran through `demolish` / `integrate` / `revise` is **AI-assisted**. Use the author's answer about the cover art; ask about any translation. Recommend one answer per category with the reason, then **ask**:
> The disclosure isn't shown to readers, but a wrong answer can get the book removed. The decision is yours: what do you answer for text, images and translations?

Record **only the author's own answers**: `ai_disclosure: {"text": "...", "images": "...", "translations": "..."}`. If they haven't decided, send `"to confirm"` — never fill it in for them, not even with your recommendation.

### Price on Amazon (estimates, only if asked)
Royalties on amazon.com — eBook 70% for list prices $2.99–$12.99 (minus ≈ $0.15/MB delivery), else 35%; paperback 60% at $9.99 and above (50% below) of list price minus printing (black ink, regular trim: $2.30 flat for 24–110 pages, else $1.00 + $0.012/page; large trim: $2.84 flat, else $1.00 + $0.017/page). Add: *KDP shows the exact numbers; check the current values in the KDP Help pages.*

---

## Step 6 — Summary, upload, free preview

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
             kdp/cover-front.jpg  (1838 × 2775 px → 300 DPI at 6 × 9)
  Missing:   —
  AI disclosure (your answers): text [..] · images [..] · translations [..]
  Now:       upload + free preview (nothing to pay)
  Pack:      [price_now.label] — paid on Stripe only if you want it, now or later
  Upload?    (yes / no)
```
Before the yes, say clearly: *"After the upload you can still replace the **files** (up to 3 free previews), but not the options or the listing: a different trim, paper, font, cover text, description or AI-disclosure answer means a new job."* Anything but a clear yes → stop, nothing sent. On yes, the privacy line (see **Files and privacy**) if not said before, then:

```bash
python3 kdp_client.py create --options kdp/.build/options.json \
  --file manuscript=kdp/.build/my-book-final.md --file epub=manuscript/my-book-final.epub \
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
   and the count of checks passed (✅) in one line. The preview page is in the book's language, but `message` / `fix` are in English: always translate them.
3. Ask what to do:
   - **Fix and preview again** (only while `previews_left` > 0; say how many are left): help the author fix **their** files (never the pack's files; the manuscript through the normal Ghost Writer skills, then re-assemble or re-export), then `python3 kdp_client.py fix JOB --file ...` (the full list of files, sent again) and `wait JOB --until preview` → back to point 1. Options and listing stay as sent: a different trim, paper, font or listing text means a new job (with its own free previews) — remind the author before they fix.
   - **Get the pack** → Step 7.
   - **Later** → the job is saved; the preview and the files stay until `pay_by`.

`previews_left` = 0 → no more fixes on this job: pay as it is, or start a new job (a new job is a new payment if paid).
No `preview` → say the `message` and go to Step 7, the pack is built as usual: `preview_failed` (preview couldn't be built), `preview_limit` (3 previews used), `preview_rate_limited` (too many previews from this connection today: no preview this time, payment still works).

---

## Step 7 — Pay

`python3 kdp_client.py open JOB checkout` opens `checkout_url` (Stripe; the launch code, if any, is already applied) and prints it:
> **Pay here to get the pack: [checkout_url]** ([price_now.label]). You can pay now or later — until [pay_by] the pack starts right away; after that I'll ask you to upload the same files again, at no extra cost. Your job is saved: `/ghost-writer:export-kdp status` (or `resume` / `session-start`) will remind you.

Never pay or fill in the checkout for the author. Then `python3 kdp_client.py wait JOB --until ready` (polls every 15 s for up to 15 minutes). If the time runs out while `awaiting_payment`: *"Pay whenever you like; `/ghost-writer:export-kdp status` picks it up."*

---

## Step 8 — Download, report, checklist

When `ready`: `python3 kdp_client.py download JOB` — gets a fresh 24 h link (`POST /jobs/:id/download-link`), saves the zip in `kdp/.build/`, unpacks it into `kdp/` (an earlier pack there is first moved to `kdp/pack-previous/`), marks the job `downloaded`, and prints the report. Then show:

1. **Every** preflight problem from `kdp/report.json → preflight`, errors first, each with its fix, translated (same format as the preview).
2. The count of checks passed (✅), in one line.
3. `kdp/CHECKLIST.md` (translated): the upload steps, field by field, including the AI disclosure lines **as the author answered them**.
4. Where things are: `kdp/print/interior.pdf`, `kdp/print/cover-paperback.pdf`, `kdp/ebook/book-kindle.epub`, `kdp/ebook/cover-ebook.jpg`, `kdp/metadata.json`. Offer to render `kdp/print/cover-preview.png` and a couple of interior pages so the author can look at them.

If there are ❌: say which ones the author fixes in their files and that a corrected pack is a new job (new payment). Never "fix" the pack's files by hand.

`failed` → the service's message and action word for word (support + job id, no extra cost).

Close:
> The pack is also in your inbox: Stripe gave us the email you paid with, and we sent it a **download link that works on any computer for 12 months**. Keep that email. Lost everything? `/ghost-writer:export-kdp recover` sends the links again.
> Upload on KDP is up to you: `kdp/CHECKLIST.md` has every field. Review takes up to 72 hours. Optional final checks (Kindle Previewer, epubcheck) are in the checklist.

---

## Recover — `/ghost-writer:export-kdp recover`

For packs the author paid for but can't download from here (new computer, project deleted, `kdp/.job.json` lost).

1. Say what happens: *"Enter the email you paid with. The service sends it the download links of every pack paid with that address. The same answer comes back whether or not there are packs."*
2. Ask for the email. Send it only after the author types it (it is sent to the service; never saved in the project).
3. `python3 kdp_client.py recover --email ADDRESS` (`POST {API}/recover {email}`) → show the service's `message` (translated): check the inbox and the spam folder.
4. `400 bad_email` → ask again. `429 rate_limited` → try again in an hour.
5. Also give the web page: `{API}/recover` (works without Claude Code).

Each link in that email works on any computer while the pack exists. A pack older than 12 months is deleted: build a new one.

---

## Script: kdp_client.py

If `kdp_client.py` doesn't exist in the project root, generate it now: **standard library only** (`urllib.request`, `json`, `hashlib`, `zipfile`, `argparse`, `re`, `shutil`, `time`, `webbrowser`), Python 3.9+. `pypdf` or `pymupdf` optional, only for `pdfinfo`. It must:

- Resolve `API` as in **Service address**; send `Accept: application/json`, `User-Agent: ghost-writer-export-kdp`, and the job token as `Authorization: Bearer <token>` on job calls. Never print the token. Timeout 60 s (600 s for uploads).
- Store jobs in `kdp/.job.json` (`{"jobs": [{job_id, token, created, title, status, reason, checkout_url, pay_by, preview_url, previews_left, downloaded, files: [{role, name, path, sha256, size}]}]}`), written atomically (temp file + rename), refusing to write if git doesn't ignore it.
- On HTTP errors print `ERROR <status> <error>` with a plain explanation and exit 1: connection errors → service unreachable; `404 not_found` on a job → unknown job or wrong token (the local record may be from another server); `409 status_<s>` → the job is now `<s>`, run `status`; `409 preview_limit` → no free previews left, pay or start a new job; `400 missing_upload:<name>` → that file didn't arrive, run `upload`; `400 bad_file_size:<name>` → empty or over 5 GB; `400 bad_email` → not an email address; `429 rate_limited` → too many requests from this connection (new jobs: 10 per hour; recovery: per hour), try again later — print the service's `message`.
- Print, for every status it receives, `status`, `reason`, `message`, `action`, and when present `checkout_url`, `pay_by`, `preview_url`, `previews_left`, `preview` (and `error` when `failed`, as a detail for support) — never hide them.
- `pending` shows each `expired` job once, then leaves it out; downloaded jobs are left out too.

Subcommands:
| Command | Does |
|---|---|
| `pricing` | `GET /pricing` → prints `price_now.label`, `price_now.amount` + currency, `vat_included`, `includes` |
| `assemble [--out PATH]` | temporary manuscript from `chapters/` in outline order (see Step 3); prints the path and the chapters whose `status` isn't `complete`. Order: the `**File**:` lines of `outline.md`, then `00-*` first and `99-*` last, any other chapter files sorted by name at the end. Title/subtitle from `book.config.json`, author from `author_profile.name`. Chapter heading: frontmatter `title`, else the file's first `# ` heading, else the file name. Drop frontmatter and everything from `## Demolition Log` on; demote headings inside chapters by one level below `##` |
| `pdfinfo FILE` | page size in inches, page count, matching KDP trim (± 0.01 in; with or without bleed) |
| `create --options F --file role=PATH ...` | roles `manuscript`, `pdf`, `epub`, `cover`; refuses `manuscript` + `pdf` together; renames to the fixed names; `POST /jobs {options, files:[{name,size}]}`; saves the job (incl. `checkout_url`) **before** uploading; `PUT` each file to its `uploads[].url` (body = bytes, `Content-Length`); `POST /jobs/:id/uploaded` |
| `upload JOB` | `POST /jobs/:id/upload-urls`, `PUT` each file, then `POST /jobs/:id/uploaded` |
| `reupload JOB [--accept-changes]` | like `upload`, for `sources_expired`; checks each stored `sha256` first and, if a file changed or is missing, lists them and exits 2 without sending: the author decides (restore the original, send the current one with `--accept-changes`, or stop) |
| `fix JOB --file role=PATH ...` | after a preview, unpaid, `previews_left` > 0: `POST /jobs/:id/upload-urls {files:[{name,size}]}` → `{uploads, previews_left}` (the new list replaces the old one; the old files and preview are deleted; `409 preview_limit` / `status_<s>` → no more fixes), `PUT` each file, `POST /jobs/:id/uploaded` → `previewing`; updates the stored files and hashes |
| `status [JOB]` / `pending` | `GET /jobs/:id` for one job / every job not `downloaded` and not `expired`; updates `.job.json` |
| `wait JOB [--until preview\|ready] [--interval 15] [--timeout 900]` | polls `GET /jobs/:id` (every 5 s while `previewing`), prints each change; `preview` stops at `awaiting_payment` (with or without a preview); both stop at `ready`, `failed`, `expired`, `awaiting_upload`, or timeout |
| `preview JOB` | `GET /jobs/:id` → prints `preview` (trim, pages, `spine_in`, errors, warnings, `images`, `until`), `previews_left`, `pay_by`, then every `preview.preflight` line (icon, area, message, fix), errors first, then warnings, then ok. Never scrapes the preview page. `preview` null → prints the status and `reason` |
| `open JOB preview\|checkout` | opens `preview_url` / `checkout_url` with `webbrowser` and prints it (no browser → just the link) |
| `download JOB` | `POST /jobs/:id/download-link`, downloads, unpacks into `kdp/` (rejecting absolute or `..` paths; earlier `print/`, `ebook/`, `CHECKLIST.md`, `metadata.json`, `report.json` moved to `kdp/pack-previous/` first), prints the report: every `report.json → preflight` line (icon, area, message, `fix`), errors first |
| `report [PATH]` | prints the report of an already unpacked pack (default `kdp/report.json`) |
| `recover --email ADDRESS` | `POST /recover {email}` (no token) → prints `message`; never stores the address |

`JOB` can be the full id or its first 8 characters.

---

## Entry points (one line, never pushy)

- End of `/ghost-writer:manuscript-final` and `/ghost-writer:finish`: *"Ready for Amazon? `/ghost-writer:export-kdp` builds a KDP Ready Pack (paid service, price shown before anything is sent, free preview first)."*
- `/ghost-writer:resume` and `/ghost-writer:session-start`: if `kdp/.job.json` has a job not downloaded, one line from Step 0.
- `/ghost-writer:help` → PUBLISH.
