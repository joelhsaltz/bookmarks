# Bookmarks MCP Server — Design Spec

## Context

The user maintains 494+ X/Twitter bookmarks synced locally via the `fieldtheory` CLI (`ft`). The CLI provides sync, full-text search, filtering, LLM-based classification, markdown export, and wiki generation. However, the user interacts with bookmarks infrequently (every 1-2 weeks) and doesn't want to remember CLI syntax. The goal is a natural-language interface through Claude Code so the user can say things like "sync my bookmarks", "what did I save about MCP servers?", or "export the AI posts to Obsidian" without knowing any `ft` commands.

## Approach

A lightweight MCP server that wraps the `ft` CLI. Each MCP tool maps to one `ft` command, passing through parameters and returning output. Claude Code translates natural language to the appropriate tool call.

This is the simplest viable approach: `ft` already handles all the complexity (sync, FTS5 search, classification, export). The MCP server is just a thin adapter layer.

## Architecture

```
User (natural language) -> Claude Code -> MCP Server -> ft CLI -> ~/.ft-bookmarks/
```

- **Single file:** `server.js` (Node.js, MCP SDK)
- **No database access:** All queries go through `ft` CLI
- **Registered in:** Claude Code MCP settings (project-level)

## Tools

| Tool | ft command | Parameters | Description |
|------|-----------|------------|-------------|
| `search_bookmarks` | `ft search` | `query` (required), `author`, `after`, `before`, `limit` | Full-text search (FTS5, supports AND/OR/NOT/"exact") |
| `list_bookmarks` | `ft list --json` | `query`, `author`, `after`, `before`, `category`, `domain`, `limit`, `offset` | List/filter bookmarks, returns JSON |
| `show_bookmark` | `ft show` | `id` (required) | Full detail for one bookmark |
| `get_stats` | `ft stats` | (none) | Aggregate stats: count, top authors, date range |
| `get_categories` | `ft categories` | (none) | Category distribution |
| `get_domains` | `ft domains` | (none) | Domain distribution |
| `sync_bookmarks` | `ft sync` | (none) | Pull latest bookmarks from X |
| `classify_bookmarks` | `ft classify` | (none) | LLM classification of unclassified bookmarks |
| `classify_domains` | `ft classify-domains` | (none) | Domain classification of unclassified bookmarks |
| `export_markdown` | `ft md` | (none) | Export bookmarks as individual markdown files |
| `generate_wiki` | `ft wiki` | (none) | Generate Karpathy-style wiki from bookmarks |

## Implementation Details

- **Runtime:** Node.js (MCP SDK `@modelcontextprotocol/sdk`)
- **CLI execution:** `child_process.execSync` with timeout (30s for reads, 120s for sync/classify)
- **Error handling:** Capture stderr, return it as tool error text so Claude can explain what went wrong
- **Output:** Return `ft` output as-is (text for human-readable commands, JSON where `--json` is available)
- **No state:** Server is stateless; all state lives in `~/.ft-bookmarks/`

## File Structure

```
/Users/aitestbed/projects/bookmarks/
  server.js           # MCP server (single file)
  package.json        # Dependencies: @modelcontextprotocol/sdk
  CLAUDE.md           # Project context for Claude Code
```

## Registration

Add to Claude Code project settings (`.claude/settings.local.json`):

```json
{
  "mcpServers": {
    "bookmarks": {
      "command": "node",
      "args": ["/Users/aitestbed/projects/bookmarks/server.js"]
    }
  }
}
```

## Future Extensions (not in scope now)

- Obsidian vault export with custom organization (when the user is ready to set up vaults)
- Raw SQL tool for ad-hoc complex queries if `ft` search proves insufficient
- Scheduled auto-sync via cron

## Verification

1. Start the MCP server and confirm it registers in Claude Code
2. Test each tool:
   - `search_bookmarks` with query "obsidian" — should return results
   - `list_bookmarks` with author filter "karpathy" — should return results
   - `get_stats` — should show 494+ bookmarks
   - `get_categories` — should show current classification state
   - `sync_bookmarks` — should run without error (may add 0 new bookmarks)
3. Confirm natural language works end-to-end: ask "what did I bookmark about Karpathy?" and verify Claude calls the right tool
