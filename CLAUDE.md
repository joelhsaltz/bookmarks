# bookmarks — project context for Claude Code

Local workspace for working with the user's X/Twitter bookmarks via the
[`fieldtheory`](https://fieldtheory.dev/cli) CLI (`ft`). The goal is a
"personal knowledge distillation system" — see
`personal-knowlege-distillation-system.md` for the current design exploration
(LLM Wiki, Claude + Obsidian, autoresearch, compounding CLAUDE.md).

## Key commands

The `fieldtheory` CLI is installed at `/opt/homebrew/bin/fieldtheory`
(aliased as `ft`). Common operations:

| Command | Purpose |
|---|---|
| `ft status` | Current bookmark count, last sync, cache path |
| `ft sync` | Incremental pull of new X bookmarks (this is what "download bookmarks" means in this project) |
| `ft search <query>` | Full-text search across bookmarks |
| `ft list` / `ft show <id>` | Browse the local cache |
| `ft classify` / `ft classify-domains` | LLM-based category/domain tagging |
| `ft md` | Export bookmarks as individual markdown files |
| `ft wiki` | Compile a Karpathy-style markdown wiki |
| `ft ask <question>` | RAG-style Q&A over the markdown knowledge base |

Run `ft --help` or `ft help <command>` for full options.

## Data locations

- **Bookmark cache (JSONL + SQLite index):** `~/.ft-bookmarks/`
- **Source of truth:** `~/.ft-bookmarks/bookmarks.jsonl`
- **Research / design notes:** `personal-knowlege-distillation-system.md`
- **Superpowers docs:** `docs/superpowers/`

The bookmarks themselves are NOT stored in this project directory — only
design notes and any exported markdown/wiki artifacts live here.

## Conventions

- No lock files or build artifacts to track — this project wraps an
  external CLI, not a codebase.
- When the user says "download bookmarks" / "sync bookmarks" / "pull the
  latest", run `ft sync`.
- When asked to search, query, or summarize their bookmarks, prefer the
  `ft` subcommands over ad-hoc parsing of the JSONL cache.
