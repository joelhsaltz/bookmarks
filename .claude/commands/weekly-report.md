Generate a dated "what's new this week" report over the bookmark vault.

Steps:

1. Compute today's date and the date 7 days ago (both YYYY-MM-DD).

2. Run `fieldtheory sync` so the corpus is fresh.

3. Run `fieldtheory list --after <7-days-ago> --json --limit 100` — returns bookmarks with `bookmarkedAt` after that date. Dedupe by `id`.

4. If empty, report `no new bookmarks in the last 7 days` and exit without writing anything.

5. Run `fieldtheory md` to ensure source notes exist for all new bookmarks.

6. For each new id, find the source note via `Grep(pattern='tweet_id: "<id>"', path='/Users/aitestbed/.ft-bookmarks/md/bookmarks/', output_mode='files_with_matches')` and read it.

7. Cluster the bookmarks into 3–6 themes. Thin weeks (< 5 bookmarks) don't need clustering — just list them with brief framing. Use shared links, shared authors, and semantic proximity as clustering signals.

8. Distinguish hype vs substance per cluster (same rules as `/build-moc`).

9. Write the report to `~/.ft-bookmarks/md/Reports/<YYYY-MM-DD>-weekly.md` (filename uses today's date; create `Reports/` if missing):

```markdown
---
report: weekly
week_of: <YYYY-MM-DD>
generated: <YYYY-MM-DD>
bookmarks_count: <N>
sources: ["<id1>", "<id2>", ...]
---

# Week of <YYYY-MM-DD>

## TL;DR
- 2–4 bullets summarizing the week's signal

## <Theme 1 title>
*Character: substance* (or *hype* or *mixed*)

2–4 sentences of framing. Reference sources inline via `[[<source-note-filename>]]`.

## <Theme 2 title>
...

## Watch list
(include only if any source notes have video or unread linked articles)
- `[[<filename>]]` @handle — what to watch/read and why

## All new bookmarks
- `[[<filename>]]` @handle — first line of tweet text
- ...
```

**Wikilink format:** source note's filename without `.md`. Example `[[Mon Apr 20-aiedge-a-compilation-of-the-top-github-repos-from-the-pas]]`.

10. Report a one-line summary: report path, bookmark count, theme count.

Same discipline: cite everything via wikilink, distinguish hype/substance, never invent.
