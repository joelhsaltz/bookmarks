# Bookmarks — Topic Synthesis System (Spec)

*Synthesized 2026-04-21 from `topic-synthesis-spec.md` (initial), `claude-research.md` (research findings), and `claude-interview.md` (Q&A). This is the authoritative specification for the implementation plan.*

---

## 1. Problem

The user has 534 X/Twitter bookmarks locally cached via `fieldtheory` (`ft`), with new ones arriving ~weekly. A lot of it is high-signal content, but the corpus is dominated by:

- Repetition (the same viral link posted by 4 different people)
- Hype (announcements, screenshots, unverified demos)
- Multi-part content that's meaningless without the linked article/video

The user wants to turn this into **topic-scoped syntheses** that they can read and act on, with updates as new bookmarks land — without reading every tweet themselves.

## 2. Goals (v1)

Generate durable, updatable markdown documents for five initial topics:

1. **Karpathy Second Brain** — running synthesis of LLM-wiki / second-brain approaches
2. **Claude Plugins & Skills** — tracking the Claude Code ecosystem
3. **Perplexity Computer** — learn what it is and capabilities
4. **Openclaw** — synthesis + best practices (literal project name)
5. **Openclaw — Security Issues** — same corpus as (4), security-filtered

Each synthesis must:

- Cite every claim with a link back to the source X post (`@handle`, URL)
- Collapse near-duplicates into "one take, also posted by X people"
- Distinguish hype (demos, announcements) from substance (working code, benchmarks)
- Expand linked articles into real content (not just URLs) where possible
- Surface videos as an appendix (no transcripts in v1 — see §9 Phase 2)
- Update incrementally: re-runs show a "What's new since last update" section at top, without rewriting the rest

## 3. Non-goals (v1)

- Web UI, daemon, or scheduled automation (manual invocation only)
- X thread reconstruction via API (use only bookmarks the user has saved; group by `conversationId` for bookmarks they already have)
- YouTube/X-native video transcription (deferred; videos appear as appendix URLs)
- Embedding-based dedup (Jaccard is sufficient at our scale)
- Obsidian vault integration beyond what `ft wiki` already provides
- A web/Ultraplan workflow (tried, abandoned; stuck with local plan + `/deep-plan`)
- Unit tests for v1 (personal-use tool; spot-check E2E only)

## 4. User-facing interface

**Primary entry point** — slash command inside Claude Code:

```
/update-topic <slug>        # update one topic (e.g., /update-topic karpathy-second-brain)
/update-topics              # update all topics with new matching bookmarks
```

The command invokes a Python script which:

1. Runs `ft sync` to pull new bookmarks (always; ~20–30s)
2. For each requested topic, runs the synthesis pipeline
3. Reports a short summary: topics updated, new clusters added, output paths

**Secondary entry point** — direct script:

```
python scripts/synthesize_topic.py <slug>         # update one topic
python scripts/synthesize_topic.py --all          # update any topic with new matches
python scripts/synthesize_topic.py --list         # topics + last-updated timestamps
python scripts/synthesize_topic.py <slug> --full  # ignore state, regenerate from scratch
```

## 5. Architecture

```
/Users/aitestbed/projects/bookmarks/
├── .env                               # ANTHROPIC_API_KEY, never in shell (gitignored)
├── .gitignore                         # +.env, +.venv
├── topics.yaml                        # declarative topic definitions
├── pyproject.toml                     # Python deps (anthropic, python-dotenv, PyYAML)
├── scripts/
│   └── synthesize_topic.py            # pipeline (see §6)
└── .claude/commands/
    ├── update-topic.md                # slash wrapper (one topic)
    └── update-topics.md               # slash wrapper (all topics)
```

**Syntheses live in** `~/.ft-bookmarks/md/concepts/<slug>.md` — the `ft` concepts folder. Reasons:
- Already Obsidian-compatible (wikilinks, frontmatter)
- Discoverable by `ft ask` (layered RAG retrieves from concepts)
- Separates "personal knowledge base" from "repo source code"

**Caches live in** `~/.ft-bookmarks/cache/`:
- `links/<sha256(url)>.md` — extracted article content (permanent)
- `videos/<video-id>.txt` — transcripts (Phase 2)
- `synth-state/<slug>.json` — prior synthesis state for incremental updates (if we ever separate from the frontmatter)

## 6. Pipeline (`synthesize_topic.py`)

Per-topic pipeline stages:

### 6.1 Gather candidates
- For each `queries[i]` in topic config, call `ft search --json <query>` and collect bookmark IDs.
- Apply any `filter_categories` / `filter_domains` via `ft list --json --category <c>`.
- Union + dedupe IDs.

### 6.2 Load full records
- For each candidate ID, `ft show <id> --json`.
- Record fields used downstream: `id`, `authorHandle`, `text`, `postedAt`, `bookmarkedAt`, `likeCount`, `repostCount`, `conversationId`, `links[]`, `mediaObjects[]` (for video URLs).

### 6.3 Apply must_include / must_exclude filters
- `must_include_any`: any keyword must appear in combined text (tweet + eventual expanded content)
- `must_exclude`: any match drops the bookmark

### 6.4 Normalize URLs and cluster
- URL normalization: strip UTM/tracking params, trailing slash, AMP/mobile prefixes, fragment.
- **Cluster signal 1:** same normalized primary link → same cluster.
- **Cluster signal 2:** word bigram Jaccard ≥ 0.7 on tweet text → same cluster.
- **Cluster signal 3:** shared `conversationId` → same cluster (multi-part post).
- Each cluster's canonical member = highest-engagement bookmark (`likeCount + repostCount`). Others become "also posted by @h1, @h2, …"

### 6.5 Expand linked articles (defuddle + r.jina.ai fallback)
For each cluster's top link (`links[0]` after normalization):

1. **Skip** if URL matches: `x.com/`, `twitter.com/`, `t.co/`, `arxiv.org/pdf/`, `.pdf$`, `.mp4$`, `.zip$`, non-http scheme.
2. Check cache `~/.ft-bookmarks/cache/links/<sha256(url)>.md`. If present, use it.
3. Run `defuddle parse <url> --md`. Collect stdout.
4. **Gate on content length:** if < 200 chars of substantive text, treat as failure.
5. On failure, call `curl -sL https://r.jina.ai/<url>` with 30s timeout.
6. If r.jina.ai also fails (< 200 chars or timeout), mark link as "extraction failed" and fall back to tweet text only.
7. Write successful extraction to cache. Cap content at 4000 words per link when feeding synthesis (content truncation preserves first 4000 words + "… [truncated]" marker).

**Rate-limiting:** 1–2s delay between defuddle/jina calls in batch.

### 6.6 Rank and cap corpus
- Rank clusters by `engagement × recency_decay` where `recency_decay = exp(-days_since_bookmarked / 60)`.
- Keep top `max_bookmarks` (default 30) clusters.

### 6.7 Build prompt
Prompt structure:
```
[System]
  You are a synthesis engine for a personal knowledge base. Output clean markdown.
  Call out hype (demos, screenshots, announcements) vs substance (code, benchmarks, real usage).
  Collapse repeated takes; cite each claim with [@handle](tweet-url).
  Do not invent information. If sources are thin, say so.

[User]
  # Topic: <title>
  # Goal: <one-line goal from config>

  ## Prior synthesis (for incremental updates)
  <content of existing concepts/<slug>.md body if present, ELSE: "Fresh topic — no prior synthesis.">

  ## New clusters since last update
  <only clusters with IDs not in source_bookmark_ids of prior synthesis>

  ## All clusters (full corpus)
  For each cluster:
    ### Cluster N (engagement: X, posted: date)
    - Canonical: @handle — <tweet text>
    - Tweet URL: <url>
    - Also posted by: @h1, @h2 (if any)
    - Linked article: <expanded content or "extraction failed">
    - Video attached: <url or "none">

  ## Task
  1. Write a "What's new since last update" section at the top (bullets, one per new cluster).
  2. Update the synthesis body to incorporate new clusters without rewriting preserved sections verbatim.
  3. End with a "Videos worth watching" appendix listing all video URLs from this corpus.
  4. End with a "Sources" list of all cited tweet URLs with @handles.
```

**Prompt caching:** Use the Anthropic SDK's cache_control to mark the system prompt + "all clusters" block as cacheable. Prior synthesis and "new clusters" change on each run; everything else is stable.

### 6.8 Invoke Anthropic SDK

```python
from anthropic import Anthropic
client = Anthropic()  # reads ANTHROPIC_API_KEY from env (populated by python-dotenv)

response = client.messages.create(
    model="claude-sonnet-4-6",
    max_tokens=4096,
    system=[
        {"type": "text", "text": system_prompt, "cache_control": {"type": "ephemeral"}},
    ],
    messages=[
        {"role": "user", "content": [
            {"type": "text", "text": stable_context, "cache_control": {"type": "ephemeral"}},
            {"type": "text", "text": changing_context},
        ]},
    ],
)
```

Soft budget: $1/topic (log total token usage; warn if input > 60k tokens).

### 6.9 Write output
Output at `~/.ft-bookmarks/md/concepts/<slug>.md` with frontmatter:

```yaml
---
topic: <slug>
title: "<title>"
last_updated: <ISO-8601>
source_bookmark_ids: [12345, 67890, ...]
last_bookmark_bookmarked_at: <ISO-8601>
expanded_links: ["url1", "url2"]
usage:
  input_tokens: N
  output_tokens: M
  cache_read_tokens: K
  cache_creation_tokens: L
---
<body from SDK response>
```

Frontmatter is parsed on next run (via PyYAML) to determine `source_bookmark_ids` → drives the "new clusters since last update" section.

### 6.10 State diff for incremental updates
On next run:
- Read `source_bookmark_ids` from prior frontmatter.
- Candidates not in that set → "new" clusters.
- If 0 new clusters, script prints `No new bookmarks for <slug>. Last updated <date>.` and exits without calling the API.

## 7. Configuration (`topics.yaml`)

```yaml
topics:
  - slug: karpathy-second-brain
    title: "Karpathy Second Brain"
    goal: "Running synthesis of LLM-wiki / second-brain approaches with best practices"
    queries:
      - "karpathy second brain"
      - "LLM wiki"
      - "knowledge distillation"
    max_bookmarks: 30

  - slug: plugins-and-skills
    title: "Claude Plugins & Skills"
    goal: "Track the Claude Code ecosystem and emerging skills"
    queries: ["claude code skill", "claude plugin", "npx skills", "superpowers skill"]
    filter_categories: [tool, launch]
    max_bookmarks: 30

  - slug: perplexity-computer
    title: "Perplexity Computer"
    goal: "Learn what Perplexity Computer is and its capabilities"
    queries: ["perplexity computer", "comet browser", "perplexity agent"]
    max_bookmarks: 20

  - slug: openclaw
    title: "Openclaw"
    goal: "Synthesis + best practices for Openclaw"
    queries: ["openclaw"]
    max_bookmarks: 30

  - slug: openclaw-security
    title: "Openclaw — Security Issues"
    goal: "Security-focused view of Openclaw discussion"
    queries: ["openclaw"]
    must_include_any: [security, vulnerability, exploit, injection, attack, jailbreak, leak]
    max_bookmarks: 20
```

**Validation on load:**
- Unique `slug`s
- At least one query per topic
- `max_bookmarks` in [5, 100]

## 8. Dependencies

**System (one-time install):**
- `fieldtheory` — already installed (`/opt/homebrew/bin/fieldtheory`)
- `defuddle` — installed globally (via obsidian skills bundle)
- Python 3.11+ with `pip`

**Python (via `pyproject.toml`):**
- `anthropic` (SDK)
- `python-dotenv` (load `.env`)
- `PyYAML` (topics.yaml + frontmatter I/O)
- `requests` (r.jina.ai fallback)

No PyTorch, no yt-dlp (Phase 2), no whisper (Phase 2).

## 9. Phase 2 (explicitly deferred)

1. **YouTube transcript extraction** via `yt-dlp --write-auto-subs --skip-download`. Includes `--cookies-from-browser chrome` support for 403/429 mitigation. Includes VTT rolling-caption dedup (stdlib regex).
2. **X-native video transcription** via `yt-dlp` (MP4 fetch) + local Whisper.
3. **Embedding-based semantic dedup** (`sentence-transformers/all-MiniLM-L6-v2`, cosine ≥ 0.87) as an optional pass over Jaccard-ambiguous pairs.
4. **Scheduled auto-runs** via `/loop` or cron (e.g., every Monday morning synthesize all topics).
5. **Shared-corpus optimization** (e.g., openclaw + openclaw-security hit same queries; cache fetched bookmarks per query-hash).

## 10. Verification plan (v1 done-criteria)

1. **Install deps:** `uv sync` (or `pip install -e .`); confirm `python -c "from anthropic import Anthropic; Anthropic()"` works with `.env` loaded; confirm `defuddle --version` works.
2. **Confirm `.env` setup:** key present, `.gitignore` includes `.env`, shell env has no `ANTHROPIC_API_KEY` leak (`echo $ANTHROPIC_API_KEY` → empty).
3. **Run smallest topic first:** `python scripts/synthesize_topic.py perplexity-computer`. Confirm:
   - `ft sync` ran without error
   - Script completed without exception
   - At least one linked article expanded (check `~/.ft-bookmarks/cache/links/`)
   - Output file at `~/.ft-bookmarks/md/concepts/perplexity-computer.md`
   - Frontmatter has `source_bookmark_ids`, `usage.input_tokens`
   - Body has sections with cited tweet URLs
   - "Videos worth watching" appendix (or explicit "(no videos)" note)
4. **Idempotence:** Re-run same command. Should print `No new bookmarks for perplexity-computer.` and not call the API.
5. **Incremental update:** Manually edit frontmatter to remove the newest 2–3 IDs from `source_bookmark_ids`. Re-run. Confirm:
   - API is called
   - "What's new since last update" section appears at top
   - Prior body content is preserved (not rewritten from scratch)
6. **Run all 5 topics:** `python scripts/synthesize_topic.py --all`. Spot-check each output for:
   - Hype/substance distinction is actually being made
   - Dup posts collapsed with "also posted by" lines
   - Citations link to real X URLs
7. **Slash command wiring:** From inside Claude Code, run `/update-topic perplexity-computer`. Confirm the command invokes the script and reports results.
8. **Budget sanity:** Check usage field in frontmatter — should be well under $1/topic on Sonnet 4.6 pricing.

## 11. Open questions (for reviewer)

- Should `ft sync` failures abort `/update-topics`, or continue with stale cache? (Leaning: abort with clear error.)
- Is 30 clusters the right default for `max_bookmarks`? (Rough: typical topic has 20–40 matches; 30 feels right.)
- Should we version cached link extractions (invalidate after N days)? (Leaning: no — articles don't change often, user can `--full` to force re-expansion.)
- Cost warning threshold — at what input token count do we warn vs refuse? (Leaning: warn at 40k, hard-block at 80k with override flag.)
