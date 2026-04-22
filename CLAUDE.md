# bookmarks — project context for Claude Code

Personal knowledge workflow on top of the [`fieldtheory`](https://fieldtheory.dev/cli) CLI (`ft`), which syncs the user's X/Twitter bookmarks into a local cache. The pattern: `ft md` writes each bookmark as an individual markdown source note inside `~/.ft-bookmarks/md/`; that directory is used as an Obsidian vault; Claude Code reads the source notes on demand to produce Maps of Content (MOCs) and weekly reports.

See `planning/plan.md` for the current design. Background research on approaches (LLM Wiki, Claude + Obsidian, autoresearch) is at `personal-knowlege-distillation-system.md`.

## Slash commands

| Command | What it does |
|---|---|
| `/sync-vault` | `ft sync` then `ft md` — refreshes bookmarks and exports new ones as source notes |
| `/build-moc <topic>` | Searches bookmarks, reads matching source notes, writes a MOC to `~/.ft-bookmarks/md/MOCs/<slug>.md` |
| `/update-moc <slug>` | Incremental update to an existing MOC — adds a "What's new since last update" section at the top |
| `/weekly-report` | Dated report covering bookmarks added in the last 7 days, written to `~/.ft-bookmarks/md/Reports/YYYY-MM-DD-weekly.md` |

## `fieldtheory` (`ft`) reference

CLI lives at `/opt/homebrew/bin/fieldtheory`. Commands that matter for this workflow:

| Command | Purpose |
|---|---|
| `ft status` | Bookmark count, last sync, cache path |
| `ft sync` | Incremental pull of new X bookmarks |
| `ft search <query>` | Full-text search (text output only; no `--json` flag) |
| `ft list --query <q> [--category X --domain Y --after <date>] --json` | Filtered list with optional JSON output — this is the primary way to get JSON bookmark records |
| `ft show <id> --json` | Full bookmark record |
| `ft md` | Export bookmarks as individual markdown files into `~/.ft-bookmarks/md/` |

Run `ft --help` for the full surface.

## Data layout

```
~/.ft-bookmarks/                                       # ft's cache (outside this repo)
├── bookmarks.jsonl                                    # raw source of truth
├── bookmarks.db                                       # SQLite FTS5 index
└── md/                                                # the Obsidian vault root
    ├── bookmarks/<date>-<handle>-<slug>.md            # source notes (authored by `ft md`; never edit)
    ├── MOCs/<slug>.md                                 # Claude-authored Maps of Content
    └── Reports/YYYY-MM-DD-weekly.md                   # Claude-authored weekly reports
```

**Source notes are never edited by Claude.** They are `ft`'s output. All Claude-authored content lives under `MOCs/` or `Reports/`.

## Conventions

- When the user says "download" / "sync" / "pull" bookmarks, run `ft sync`.
- When asked to find bookmarks on a topic, prefer `ft search` / `ft list` over ad-hoc JSONL parsing — FTS5 is fast and accurate.
- When asked to synthesize, summarize, or build a MOC on a topic, invoke `/build-moc` or `/update-moc` rather than improvising a workflow.
- MOCs and reports cite every claim with `[[<id>-slug]]` wikilinks back to source notes. Never invent content — only synthesize what's in the sources.
- Distinguish hype (announcements, screenshots, unverified demos) from substance (working code, benchmarks, real usage) in MOCs and reports.

## Active plans

- **v2 Claude+Obsidian MOC workflow** — `planning/plan.md` (current)
- v1 Python pipeline archived at `planning/archive/v1-python-pipeline/` (superseded 2026-04-22)

## Git

Repo at https://github.com/joelhsaltz/bookmarks (public). Feature branches + PRs per global conventions; don't commit to `main` directly.
