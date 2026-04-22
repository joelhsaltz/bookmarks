# Bookmarks — v2 Plan: Claude + Obsidian MOC Workflow

*Supersedes the v1 Python-pipeline plan (archived under `planning/archive/v1-python-pipeline/`). Created 2026-04-22 after a scope pullback: at 500–3000 bookmarks we don't need a Python pipeline, we need Claude reading source notes in a vault.*

## What we build

1. **Vault = `~/.ft-bookmarks/md/`** with source notes under `bookmarks/` subdir. `fieldtheory md` exports each bookmark as an individual markdown source note (filename pattern: `<date>-<handle>-<slug>.md`) with YAML frontmatter (including `tweet_id` string). The directory is Obsidian-compatible as-is.
2. **Knowledge outputs = MOCs and Reports.** Subdirectories `MOCs/` and `Reports/` inside the vault hold Claude-authored notes.
3. **Four slash commands** in `.claude/commands/` of this repo drive the work:
   - `/sync-vault` — `fieldtheory sync && fieldtheory md`
   - `/build-moc <topic>` — searches bookmarks, reads source notes, writes a MOC
   - `/update-moc <topic>` — incremental update with "What's new since last update" section
   - `/weekly-report` — "what's new in the last 7 days" output report

No Python. No API key. No dedup algorithm. No defuddle pipeline. Claude Code runs on your subscription.

## How retrieval works

Claude uses `fieldtheory search` and `fieldtheory list` to find matching bookmarks (FTS5 index), then reads the corresponding source notes in `~/.ft-bookmarks/md/` via the Read tool.

## MOC structure (per `/build-moc` output)

```markdown
---
topic: <slug>
built: YYYY-MM-DD
sources: [12345, 67890, ...]
---

# <Title>

## Key takeaways
- 3–5 bullets synthesizing the most actionable insights

## <Theme 1>
Brief framing. [[12345-slug]] makes the case that X. [[67890-slug]] adds Y.
Hype callout: announcements and screenshots appear as `[HYPE]`, substance as `[SUBSTANCE]`.

## <Theme 2>
...

## Videos worth watching
- [[98765-slug]] — video URL from the source note's mediaObjects

## All sources
- [[12345-slug]] @handle — tweet text (first line)
- ...
```

## Non-goals

No Python scaffolding. No API-key management. No dedup code. No defuddle. No video transcription. No scheduling. No incremental-update state tracking beyond reading the existing MOC body.

## Archived artifacts

`planning/archive/v1-python-pipeline/` contains the full v1 plan, spec, TDD plan, section docs, review, and integration notes. Preserved as historical context for the scope decision and the ft/defuddle/yt-dlp research. `claude-research.md` and `claude-interview.md` remain at the `planning/` root because they document decisions that informed both v1 and v2.
