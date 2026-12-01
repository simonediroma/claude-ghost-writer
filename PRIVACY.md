# Privacy Policy — Ghost Writer

_Last updated: December 1, 2026_

Ghost Writer is an open-source plugin for Claude Code. This policy explains what data the plugin handles.

## Data collection

The plugin itself does **not** collect, store, transmit or sell any personal data. It has no analytics, telemetry, tracking or accounts. The only server involved is the optional, paid KDP Ready Pack service described below, used only when you ask for it.

## Where your data lives

Everything the plugin creates — author profile, book configuration, voice sample, chapters, memory files, session notes and exports — is saved as plain files **in your local project folder**. You own these files and can edit or delete them at any time.

## Claude and Anthropic

The plugin runs inside Claude Code. The text you write and the files the plugin reads are processed by Claude, under [Anthropic's Privacy Policy](https://www.anthropic.com/legal/privacy) and the terms of your Claude plan. The plugin does not send your data anywhere else, except to the optional KDP Ready Pack service when you choose to use it (see below).

## Optional downloads and publishing

- **Podcast** (`/ghost-writer:podcast`): text-to-speech runs offline (Piper). On first use, some optional music features download free sample libraries (e.g. VCSL, Growlybass) from GitHub. These downloads contain no data about you.
- **Website and podcast feed** (`/ghost-writer:site`, `/ghost-writer:podcast`): content is published only if you choose to push it to a host you choose (e.g. GitHub Pages). That host's privacy policy then applies.

## Optional paid service: KDP Ready Pack

`/ghost-writer:export-kdp` is the only feature that sends your files to a server run by the Ghost Writer author, and only after you see the price and say yes. It sends the files listed on screen (manuscript or interior PDF, EPUB, front cover art) and the options and listing texts you approved, to build your KDP Ready Pack. Sources are deleted after 7 days; the pack is kept for 12 months so you can download it again. Payment is handled by Lemon Squeezy, which receives your payment details and email under its own privacy policy. The job token that gives access to your pack is stored only in `kdp/.jobs.json` in your project, which is excluded from git.

## Third-party services

Apart from the optional KDP Ready Pack above, the plugin needs no API keys and no paid services. Any third-party tool you install yourself (e.g. ffmpeg, Pandoc, ACE-Step) is covered by its own license and policy.

## Changes

Changes to this policy are published in this file and tracked in the repository history.

## Contact

Questions or requests: open an issue at https://github.com/simonediroma/claude-ghost-writer/issues
