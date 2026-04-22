Build or rebuild a Map of Content (MOC) for a topic. Argument: the topic as a phrase (e.g., `karpathy second brain`, `openclaw security`, `perplexity computer`). Infer a url-safe slug from the phrase (lowercase, hyphens).

Arguments: `$ARGUMENTS`

Steps:

1. Run `fieldtheory sync` first so the corpus is fresh. Report new-bookmark count.

2. Run `fieldtheory md` to make sure every bookmark has a source note in `~/.ft-bookmarks/md/bookmarks/`.

3. Generate 2–3 query variations for the topic covering obvious synonyms and phrasings. For each variation, run:
   ```
   fieldtheory list --query "<query>" --json --limit 50
   ```
   Each returns a JSON array of bookmark records (fields: `id`, `authorHandle`, `text`, `postedAt`, `bookmarkedAt`, `likeCount`, `repostCount`, `links`, `mediaCount`, `primaryCategory`, `primaryDomain`). Union results by `id`, dedupe.

4. If the topic implies a filter (e.g., "security"), also run `fieldtheory list --query "<topic>" --category security --json --limit 50` and prefer those results. Use judgment — only apply obvious filters.

5. For each candidate, find its source note file by grepping for the tweet_id in the filename-agnostic way:
   ```
   Grep(pattern='tweet_id: "<id>"', path='/Users/aitestbed/.ft-bookmarks/md/bookmarks/', output_mode='files_with_matches')
   ```
   This returns the full path to the source note. Read it.

6. **Cap at 30 bookmarks.** If more candidates, keep the 30 with highest `likeCount + repostCount` and recency.

7. Cluster the bookmarks into 3–5 themes. Strong signals: shared linked URL (compare `links` arrays), shared quoted tweet, near-identical phrasing. Weaker: semantic proximity you identify while reading.

8. Within each theme, distinguish hype vs substance:
   - **Hype:** announcements, screenshots, "check out this thread", unverified demos, "shipping soon", hot takes without code or data
   - **Substance:** working code, benchmarks, published research, real usage reports, technical deep-dives

9. Write the MOC to `~/.ft-bookmarks/md/MOCs/<slug>.md` (create `MOCs/` if missing). Overwrite if it exists. Structure:

```markdown
---
topic: <slug>
title: "<Topic in title case>"
built: <YYYY-MM-DD>
sources: ["<id1>", "<id2>", ...]
total_bookmarks: <N>
---

# <Title>

## Key takeaways
- 3–5 bullets with the most actionable insights, citing sources inline via `[[<source-note-filename-without-.md>]]`

## <Theme 1 title>
*Character: mostly substance* (or *mostly hype* or *mixed*)

2–4 sentences framing the theme. Reference sources inline: `[[Mon Apr 20-aiedge-a-compilation-...]]` made the case that X. Call out hype vs substance where relevant.

## <Theme 2 title>
...

## Videos worth watching
(include only if any source note has `mediaCount > 0` with video)
- `[[<filename>]]` @handle — brief description based on tweet text

## All sources
- `[[<filename>]]` @handle — first line of tweet text
- ...
```

**Wikilink format:** use the source note's filename without the `.md` extension. Example: for the file `~/.ft-bookmarks/md/bookmarks/Mon Apr 20-aiedge-a-compilation-of-the-top-github-repos-from-the-pas.md`, the wikilink is `[[Mon Apr 20-aiedge-a-compilation-of-the-top-github-repos-from-the-pas]]`.

10. Report a one-line summary: MOC path, theme count, source count, hype/substance ratio.

**Discipline:**
- Never invent content. Every claim traces to a source note.
- Never edit source notes — they are `ft`-authored ground truth.
- If a cluster is thin, say so in the framing. Don't pad.
