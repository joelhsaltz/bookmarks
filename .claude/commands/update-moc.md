Update an existing Map of Content with new bookmarks since the last build. Argument: the MOC slug (e.g., `karpathy-second-brain`).

Arguments: `$ARGUMENTS`

Steps:

1. Read `~/.ft-bookmarks/md/MOCs/$ARGUMENTS.md`. If it doesn't exist, tell the user to run `/build-moc $ARGUMENTS` first and stop.

2. Extract the existing source list from the frontmatter `sources:` array (list of tweet-id strings). That's your "already-incorporated" set.

3. Run `fieldtheory sync` so the corpus is fresh.

4. Re-run the search queries for this topic. Use the frontmatter `title` field as the topic phrase, generate 2–3 variations:
   ```
   fieldtheory list --query "<query>" --json --limit 50
   ```
   Union and dedupe by `id`.

5. Compute `new_ids = current_matches - existing_sources`. If empty, report `no new bookmarks for <slug>; last built <date>` and exit without touching the file.

6. For each new id, find the source note by grepping `/Users/aitestbed/.ft-bookmarks/md/bookmarks/` for `tweet_id: "<id>"`. If the source note doesn't exist yet (new bookmark from this sync), run `fieldtheory md` and try again. Read each new source note.

7. Update the MOC:
   - **Prepend** immediately after the frontmatter:
     ```markdown
     ## What's new since last update (<YYYY-MM-DD>)
     - `[[<filename>]]` @handle — 1-line characterization: hype/substance, which existing theme it fits (or a new theme)
     - ...
     ```
   - **Update frontmatter:**
     - Set `last_updated: <today-YYYY-MM-DD>`
     - Append new ids to `sources`
     - Increment `total_bookmarks`
   - **Weave new bookmarks into existing themes** where they fit. Add a new theme section only if a new bookmark genuinely doesn't match any existing theme. Do NOT rewrite preserved body content — only extend.
   - **Append new entries to "All sources"** list.

8. Report a one-line summary: number of new bookmarks incorporated, themes touched, new themes added (if any).

Same discipline as `/build-moc`: cite via wikilink, distinguish hype vs substance, never edit source notes, never invent content.
