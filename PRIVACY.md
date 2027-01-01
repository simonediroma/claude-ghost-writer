# Privacy Policy — Ghost Writer

_Last updated: December 15, 2026_

Ghost Writer is an open-source plugin for Claude Code. This policy explains what data the plugin handles.

## Data collection

The plugin itself does **not** collect, store, transmit or sell any personal data. It has no analytics, telemetry, tracking or accounts. The only server involved is the optional KDP Ready Pack service described below, used only when you ask for it.

## Where your data lives

Everything the plugin creates — author profile, book configuration, voice sample, chapters, memory files, session notes and exports — is saved as plain files **in your local project folder**. You own these files and can edit or delete them at any time.

## Claude and Anthropic

The plugin runs inside Claude Code. The text you write and the files the plugin reads are processed by Claude, under [Anthropic's Privacy Policy](https://www.anthropic.com/legal/privacy) and the terms of your Claude plan. The plugin does not send your data anywhere else, except to the optional KDP Ready Pack service when you choose to use it (see below).

## Optional downloads and publishing

- **Podcast** (`/ghost-writer:podcast`): text-to-speech runs offline (Piper). On first use, some optional music features download free sample libraries (e.g. VCSL, Growlybass) from GitHub. These downloads contain no data about you.
- **Website and podcast feed** (`/ghost-writer:site`, `/ghost-writer:podcast`): content is published only if you choose to push it to a host you choose (e.g. GitHub Pages). That host's privacy policy then applies.

## Optional online service: KDP Ready Pack

`/ghost-writer:export-kdp` is the only feature that sends your files to a server run by the Ghost Writer author, and only after you say yes. It sends the files listed on screen (manuscript or interior PDF, EPUB, front cover art) and the options and listing texts you approved, to build a preview and, when you ask for it, your KDP Ready Pack. Your files and the preview are deleted 7 days after the upload. If you don't ask for the pack, the job record (options and listing texts, no files) is deleted after 30 days. The pack is kept for 12 months so you can download it again. An email address is optional: it is used only to send you the pack's download link, to remind you before the pack is deleted, and to send your links again when you ask (`/ghost-writer:export-kdp recover`), and it is deleted when the pack expires. For statistics the service keeps, without titles, names or addresses, the country, language, trim size, formats and dates of each job. Packs bought before 2027 were paid through Stripe; their order record is kept until you ask for its deletion. The job token that gives access to your pack is stored only in `kdp/.job.json` in your project, which is excluded from git.

## Other requests to the Ghost Writer servers

- **KDP job status**: if a KDP job exists in `kdp/.job.json`, `/ghost-writer:resume`, `/ghost-writer:session-start` and `/ghost-writer:export-kdp status` send its job id and job token to `api.claudeghostwriter.com` to read the job's status. No book content is sent. Without a KDP job, nothing is sent.
- **Website badge**: `/ghost-writer:site` downloads the "Written with Ghost Writer" badge image once from `claudeghostwriter.com` (only if the badge is on: `site.yaml → badge`). The request carries nothing about the book.
- Like any web request, these and the KDP Ready Pack requests carry your IP address and a User-Agent header (`ghost-writer-export-kdp` for the KDP service).

## Third-party services

Apart from the optional KDP Ready Pack above, the plugin needs no API keys. Any third-party tool you install yourself (e.g. ffmpeg, Pandoc, ACE-Step) is covered by its own license and policy.

## Changes

Changes to this policy are published in this file and tracked in the repository history.

## Contact

Questions or requests: open an issue at https://github.com/simonediroma/claude-ghost-writer/issues
