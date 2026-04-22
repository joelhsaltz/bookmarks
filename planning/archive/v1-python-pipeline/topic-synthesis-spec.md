# Bookmarks — Topic Synthesis System

> *Plan file auto-named by the system. Per your global convention, this should be renamed to `~/.claude/plans/bookmarks-topic-synthesis.md` after approval.*

## Context

You have 534 X bookmarks locally cached via `fieldtheory` (`ft`). You want to
generate **topic-scoped syntheses** that update over time, filter out hype and
repetition, and pull in linked articles and video transcripts rather than
relying on the tweet text alone.

`ft` already gives us most of the mechanical pieces (search, classify, wiki
compilation, RAG-style `ask`) but its wiki is grouped by fixed categories /
domains / authors — there's no user-defined topic tracking, no diff-since-last
synthesis, no content expansion for linked reports/videos, and no hype
filtering. This plan adds that thin layer on top of `ft`, reusing what's
already there.

## Use cases (from your message)

1. **Karpathy Second Brain** — running synthesis, updated as new bookmarks land
2. **New plugins and skills** — track the Claude Code ecosystem
3. **Perplexity Computer** — learn what it is and capabilities
4. **Openclaw** — synthesis + best practices *(literal project name — we search as-is)*
5. **Openclaw security** — same source corpus, security-filtered view

## Design overview

A minimal three-piece system, all under the `bookmarks/` project:

```
/Users/aitestbed/projects/bookmarks/
├── topics.yaml                    # declarative topic definitions
├── scripts/
│   └── synthesize_topic.py        # single script: fetch → expand → synthesize → write
└── .claude/commands/
    └── update-topic.md            # slash command wrapper
```

**Output lives in `ft`'s concepts folder** (per your choice):
`~/.ft-bookmarks/md/concepts/<topic>.md` — already Obsidian-compatible, shows
up in `ft ask` retrieval, doesn't clutter the project repo.

### `topics.yaml` — declarative topic config

One list of tracked topics. Easy to add/edit by hand. Shape:

```yaml
topics:
  - slug: karpathy-second-brain
    title: "Karpathy Second Brain"
    queries:
      - "karpathy second brain"
      - "LLM wiki"
      - "knowledge distillation"
    must_include_any: []
    must_exclude: []
    authors_boost: [karpathy, heynavtoor]
    max_bookmarks: 30            # cap corpus size to control LLM cost
    expand_links: true           # defuddle linked articles
    transcribe_videos: true      # pull captions/transcripts

  - slug: plugins-and-skills
    title: "Claude Plugins & Skills"
    queries: ["claude code skill", "claude plugin", "npx skills", "superpowers skill"]
    filter_categories: [tool, launch]

  - slug: perplexity-computer
    title: "Perplexity Computer"
    queries: ["perplexity computer", "comet browser", "perplexity agent"]

  - slug: openclaw
    title: "Openclaw"
    queries: ["openclaw"]            # literal project name

  - slug: openclaw-security
    title: "Openclaw — Security Issues"
    queries: ["openclaw"]
    must_include_any: [security, vulnerability, exploit, injection, attack, jailbreak, leak]
```

### `scripts/synthesize_topic.py` — the workhorse

One script, one job. Python for simplicity (no build step). Invocation:

```
python scripts/synthesize_topic.py <slug>       # update one topic
python scripts/synthesize_topic.py --all        # update any topic with new matches
python scripts/synthesize_topic.py --list       # show topics and last-updated timestamps
python scripts/synthesize_topic.py <slug> --full  # ignore cache, regenerate from scratch
```

Pipeline per topic:

1. **Gather candidates.** For each query, `ft search --json <query>` → collect
   bookmark IDs. Apply `filter_categories` / `filter_domains` via
   `ft list --category ... --json`. Union + dedupe.
2. **Load records.** `ft show <id> --json` for each candidate (has `links[]`,
   `mediaObjects[]` including `videoVariants[]`, `conversationId`,
   engagement counts — everything we need).
3. **Cluster near-duplicates.** Same expanded link OR near-identical text
   (simple 5-gram Jaccard ≥ 0.7) → collapse to one cluster. Represent each
   cluster by its highest-engagement bookmark plus a "also posted by" list.
   This is our hype-filtering floor.
4. **Group by `conversationId`.** When multiple bookmarks share a
   conversation, treat them as one multi-part post. *(Does not fetch missing
   sibling tweets from X — deferred; see Open items.)*
5. **Apply must_include / must_exclude** on the combined text
   (tweet + cluster members + expanded content from next step).
6. **Content expansion:**
   - **Links:** for each cluster's top URLs (skip x.com/twitter.com and
     non-http), run `defuddle parse <url> --md`. Cache to
     `~/.ft-bookmarks/cache/links/<url-hash>.md` so re-runs are fast.
     Cap expanded content per link (e.g., 4000 words).
   - **Videos:**
     - YouTube: `yt-dlp --write-auto-subs --skip-download --sub-format vtt`
       → parse captions. Cache to
       `~/.ft-bookmarks/cache/videos/<video-id>.txt`. Free and fast.
     - X-native (videoVariants present): `yt-dlp` to fetch MP4 →
       `whisper` local (if available; fall back to "not transcribed, see
       URL"). Cap to N per run (e.g. 5) to bound time/cost.
7. **Cap corpus.** Rank by engagement × recency, keep top `max_bookmarks`.
8. **Synthesize.** Build a structured prompt containing:
   - The topic title and goal ("synthesis with best practices",
     "security-focused view", etc.)
   - Per cluster: source handle, posted date, engagement counts, tweet text,
     expanded article text (if any), video transcript excerpt (if any),
     "also posted by" handles
   - Prior synthesis content (if it exists) as context, so the model can
     update-in-place instead of rewriting from zero
   - Explicit instructions: call out hype vs substance, collapse repeated
     takes, cite each claim with `[@handle](url)`, put a **"What's new since
     last update"** section at the top
   - Invoke via `claude -p` (non-interactive, pipe prompt, collect response).
9. **Write output.** `~/.ft-bookmarks/md/concepts/<slug>.md` with YAML
   frontmatter:

   ```yaml
   ---
   topic: karpathy-second-brain
   title: "Karpathy Second Brain"
   last_updated: 2026-04-21T12:00:00Z
   source_bookmark_ids: [1234, 5678, ...]   # everything incorporated so far
   last_bookmark_bookmarked_at: 2026-04-20T...
   expanded_links: [url1, url2]
   transcribed_videos: [video_id1, ...]
   ---
   ```

10. **State diff.** On next run, `source_bookmark_ids` tells us what's
    already in the synthesis; anything in `ft search` results not in that
    list is "new" and feeds the "What's new" section of the prompt.

### `.claude/commands/update-topic.md` — slash command

Thin wrapper so you can run `/update-topic karpathy-second-brain` from inside
Claude Code. Body is a short instruction that invokes the Python script and
reports back results. Also a `/update-topics` for the all-topics run.

### Hype / repetition filtering — concrete rules

- **De-dup by link:** if 4 bookmarks all link to the same GitHub repo,
  represent as one cluster with an "also posted by" list
- **De-dup by near-identical text:** 5-gram Jaccard ≥ 0.7 → same cluster
- **Prompt discipline:** synthesis prompt explicitly says *"collapse
  repeated takes; for each claim, cite the highest-signal source (first
  posted, or highest engagement); call out when a claim is hype
  (announcements, screenshots, unverified demos) vs substance (working
  code, published benchmarks, real usage)"*
- **Engagement floor:** optional `min_engagement` per topic to drop
  single-like bookmarks; default off

## Files to create

| Path | Purpose |
|---|---|
| `/Users/aitestbed/projects/bookmarks/topics.yaml` | Topic definitions (5 initial topics) |
| `/Users/aitestbed/projects/bookmarks/scripts/synthesize_topic.py` | Pipeline script |
| `/Users/aitestbed/projects/bookmarks/.claude/commands/update-topic.md` | `/update-topic <slug>` command |
| `/Users/aitestbed/projects/bookmarks/.claude/commands/update-topics.md` | `/update-topics` (all) |
| `/Users/aitestbed/projects/bookmarks/CLAUDE.md` | Append a section describing the workflow |
| `/Users/aitestbed/projects/bookmarks/README.md` | Create per your 6-file doc convention (optional, can defer) |

## Dependencies

**Already installed:** `fieldtheory` (`ft`), `claude` CLI, `defuddle` (via
obsidian skills bundle).

**New (need to install):**
- `yt-dlp` (Homebrew: `brew install yt-dlp`) — fetches YouTube captions, X
  video MP4s
- `openai-whisper` OR `whisper.cpp` — local transcription for X-native
  video. *Can defer — start without, document as phase 2.*
- Python deps (stdlib only is achievable; `PyYAML` for topics.yaml — already
  common, stdlib `tomllib` is an option too if we switch to TOML)

## Existing functions / tools to reuse

- `ft search --json <query>` — FTS5 search, JSON output
- `ft list --json --category <c> --domain <d> --author <a> --after <t>` —
  pre-filtered lists
- `ft show <id> --json` — full record with `links[]`, `mediaObjects[]`,
  conversation IDs, engagement
- `defuddle parse <url> --md` — clean article extraction (skill at
  `~/.claude/plugins/cache/obsidian-skills/obsidian/1.0.1/skills/defuddle/SKILL.md`)
- `claude -p "<prompt>"` — non-interactive Claude invocation
- `ft`'s SQLite DB at `~/.ft-bookmarks/bookmarks.db` for ad-hoc SQL if
  needed (tables documented in explorer report)

## Verification

Before declaring done, run end-to-end for at least one topic:

1. **Install deps:** `brew install yt-dlp`, confirm `defuddle --version`
   works, confirm `claude -p "hello"` responds.
2. **Run on a small topic first:** `python scripts/synthesize_topic.py
   perplexity-computer` (likely smallest candidate set). Confirm:
   - Script runs without error
   - Linked articles are fetched and cached
   - At least one YouTube transcript (if any videos in corpus) gets pulled
   - Output file appears at `~/.ft-bookmarks/md/concepts/perplexity-computer.md`
   - Frontmatter has `source_bookmark_ids`, `last_updated`
   - Body has sections; citations link back to X posts
3. **Run a second time with no new data:** confirms idempotence — should
   either skip or no-op cleanly. Output should say "no new bookmarks".
4. **Simulate an update:** run `ft sync`; if new bookmarks match, re-run;
   confirm "What's new since last update" section is populated and previous
   content is preserved, not rewritten from scratch.
5. **Run `/update-topic <slug>`** from Claude Code — confirms the slash
   command wiring.
6. **Spot-check hype filtering** — if a heavily-posted link (e.g., Karpathy's
   viral thread) appears in multiple bookmarks, confirm it shows up once
   with an "also posted by" list.

## Open items / deferred

- **Thread reconstruction from X API.** `ft auth` supports OAuth, but we
  opted not to fetch missing sibling tweets. We do group by
  `conversationId` for bookmarks we already have — good enough for now.
  Revisit if syntheses feel incomplete.
- **X-native video transcription.** Requires Whisper install. Start without;
  add in a follow-up if the video topics feel thin.
- **Scheduling.** You chose manual invocation. Can later wrap with `/loop`
  or a cron trigger without touching core.
- **Shared topic across multiple slugs** (e.g., `openclaw` and
  `openclaw-security` share source corpus). The pipeline re-fetches for
  each; we could share a fetched-bookmark cache keyed by query-hash. Small
  perf win, skip for v1.
- **Obsidian vault integration.** Output goes to `ft`'s concepts folder;
  if you later set up the Obsidian vault from the distillation doc, we can
  point this there or symlink.

## Scope boundary

Explicitly NOT in this plan: a web UI, a daemon, a multi-vault system,
agent-based autoresearch, or anything in the distillation doc beyond
"Approach 1/2" applied to the 5 topics above. Keep v1 boring and working.
