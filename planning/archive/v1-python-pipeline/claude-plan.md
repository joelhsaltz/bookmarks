# Implementation Plan — Bookmarks Topic Synthesis System

*Generated 2026-04-21. Based on `claude-spec.md` (requirements), `claude-research.md` (operational research), and `claude-interview.md` (decisions). Implementers should read those three files if they need fuller context for any decision below.*

---

## 1. Overview

We are building a small Python pipeline that turns the user's locally-cached X/Twitter bookmarks into running topic-scoped syntheses, stored as markdown. The pipeline runs on demand via a slash command; each run syncs new bookmarks, selects bookmarks relevant to a declared topic, deduplicates hype and repetition, expands linked articles into real content, and asks Claude (via the Anthropic Python SDK) to write or update a markdown synthesis.

The key external tools are already installed: `fieldtheory` (`ft`) provides the bookmark cache, SQLite FTS5 search, and JSON-shaped record output; `defuddle` extracts clean markdown from HTML articles. The one new runtime dependency we add is Python 3.11+ and four pip packages.

The plan is deliberately boring. No web UI, no daemon, no scheduling, no LLM-based dedup, no transcript handling. Those are explicitly Phase 2.

## 2. Scope

### In scope (v1)

- A Python script `scripts/synthesize_topic.py` that takes a topic slug and produces one markdown synthesis.
- A YAML config `topics.yaml` with five topic definitions.
- Two slash commands in `.claude/commands/` that wrap the script.
- Project-local `.env` loading for `ANTHROPIC_API_KEY` (never leaked to shell).
- URL normalization + word-bigram Jaccard dedup + URL-shared clustering.
- `defuddle` primary + `r.jina.ai` fallback for link expansion, with on-disk cache.
- Frontmatter-based incremental updates ("What's new since last update").
- A "Videos worth watching" appendix (URLs only, no transcripts).

### Out of scope (v1)

- YouTube or X-native video transcription (Phase 2).
- Embedding-based semantic dedup (Phase 2).
- Unit/integration tests (spot-check E2E only).
- Scheduled automation, web UI, or daemon.
- X thread reconstruction via API.

## 3. Directory structure

```
/Users/aitestbed/projects/bookmarks/
├── .env                          # ANTHROPIC_API_KEY (gitignored)
├── .gitignore                    # +.env, +.venv, +__pycache__
├── .python-version               # 3.11
├── pyproject.toml                # uv/pip project metadata + deps
├── README.md                     # (optional, per user doc convention)
├── CLAUDE.md                     # (existing, append a "Synthesis system" section)
├── topics.yaml                   # topic definitions
├── scripts/
│   └── synthesize_topic.py       # pipeline entry point
├── src/
│   └── bookmarks_synth/
│       ├── __init__.py
│       ├── config.py             # load & validate topics.yaml
│       ├── ft_client.py          # thin wrapper around `ft` subcommands
│       ├── cluster.py            # URL normalization, Jaccard, cluster builder
│       ├── expand.py             # defuddle + r.jina.ai with disk cache
│       ├── prompt.py             # build synthesis prompt from clusters
│       ├── synth.py              # Anthropic SDK call with cache_control
│       ├── output.py             # frontmatter read/write, diff logic
│       └── cli.py                # argparse entry point (called by script)
└── .claude/commands/
    ├── update-topic.md           # /update-topic <slug>
    └── update-topics.md          # /update-topics
```

We put the main logic under `src/bookmarks_synth/` rather than inline in the script for clean module boundaries and easier future testing. The `scripts/synthesize_topic.py` file is a 4-line wrapper calling `bookmarks_synth.cli.main()`.

## 4. Dependencies

### Python runtime

Python 3.11+ (for native `tomllib`, though we don't use TOML; mainly for mature type hints and `datetime.UTC`). Managed via `uv` — modern, fast, handles virtualenv + lockfile in one tool. User does not have a strong Python ecosystem preference on file; `uv` is the current best practice.

**Install command for user:** `brew install uv` (if not present).

### pip packages (via `pyproject.toml`)

| Package | Why |
|---|---|
| `anthropic` | Synthesis call. SDK chosen over `claude -p` CLI due to three unfixable bugs (see `claude-research.md` §4). |
| `python-dotenv` | Load `.env` into the process env at script runtime only. |
| `PyYAML` | Parse `topics.yaml` and frontmatter blocks in output markdown. |
| `requests` | HTTP client for `r.jina.ai` fallback. Stdlib `urllib` would work but `requests` is trivially small and nicer. |

No PyTorch, no sentence-transformers, no yt-dlp. Phase 2 only.

### System tools (already installed)

- `fieldtheory` / `ft` at `/opt/homebrew/bin/fieldtheory`
- `defuddle` (global npm install from obsidian-skills plugin)

## 5. Configuration

### 5.1 `topics.yaml`

Declarative, easy to edit by hand. Loaded and validated at script start via `bookmarks_synth.config`. Full field set:

```yaml
topics:
  - slug: <str>                    # unique identifier, used as filename
    title: <str>                   # human-readable title
    goal: <str>                    # one-line description of what the synthesis should emphasize
    queries: [<str>, ...]          # ft search queries (union'd)
    filter_categories: [<str>]?    # optional: restrict to ft categories
    filter_domains: [<str>]?       # optional: restrict to ft domains
    must_include_any: [<str>]?     # optional: at least one must appear in combined text
    must_exclude: [<str>]?         # optional: any match drops the bookmark
    max_bookmarks: <int>           # 5..100, default 30
```

`config.py` function signatures:

```python
@dataclass
class TopicConfig:
    slug: str
    title: str
    goal: str
    queries: list[str]
    filter_categories: list[str] = field(default_factory=list)
    filter_domains: list[str] = field(default_factory=list)
    must_include_any: list[str] = field(default_factory=list)
    must_exclude: list[str] = field(default_factory=list)
    max_bookmarks: int = 30

def load_topics(path: Path) -> list[TopicConfig]:
    """Parse and validate topics.yaml.

    Raises ConfigError on: duplicate slugs, empty queries list,
    max_bookmarks outside [5, 100].
    """

def find_topic(topics: list[TopicConfig], slug: str) -> TopicConfig:
    """Lookup by slug. Raises TopicNotFound with available slugs listed."""
```

### 5.2 `.env`

Stored at `/Users/aitestbed/projects/bookmarks/.env`. Added to `.gitignore`. Contains only:

```
ANTHROPIC_API_KEY=sk-ant-...
```

Loaded at script entry via `python-dotenv`:

```python
from dotenv import load_dotenv
from pathlib import Path

def load_env() -> None:
    """Load .env from project root. Errors with clear message if ANTHROPIC_API_KEY missing."""
```

The loader must **not** silently fall through — if `ANTHROPIC_API_KEY` is missing after load, print a specific message ("Add ANTHROPIC_API_KEY to .env at <path>") and exit with code 2.

## 6. Pipeline stages

Each stage is a module under `src/bookmarks_synth/`. Stages are pure functions where practical; I/O happens at well-defined boundaries.

### 6.1 `ft_client.py` — shell wrapper around `ft`

Thin Python wrapper that invokes `ft` subcommands as subprocess calls and parses JSON output. Signatures:

```python
def ft_sync() -> None:
    """Run `ft sync`. Raises FTError on non-zero exit."""

def ft_search(query: str) -> list[int]:
    """Run `ft search --json <query>`. Returns list of bookmark IDs."""

def ft_list(
    category: str | None = None,
    domain: str | None = None,
    author: str | None = None,
) -> list[int]:
    """Run `ft list --json ...`. Returns bookmark IDs after filters."""

def ft_show(bookmark_id: int) -> dict:
    """Run `ft show --json <id>`. Returns the full record dict."""
```

**Error handling:** any non-zero exit from `ft` raises `FTError` with stdout+stderr attached. No retries — `ft` is local and deterministic; a failure means something's wrong that the user should see.

**Concurrency:** don't parallelize `ft show` calls. `ft` is a single-binary CLI hitting a local SQLite DB; sequential calls are fine for 20–50 records. If it ever becomes a bottleneck, batch via `ft list` + manual JOIN.

**Query/filter composition (answering a real review issue):** `ft_search(q)` and `ft_list(category=c)` return separate ID lists. To combine in `cli.py`:

```
candidates = union(ft_search(q) for q in topic.queries)
if topic.filter_categories or topic.filter_domains:
    allowed = union(ft_list(category=c) for c in topic.filter_categories) \
            | union(ft_list(domain=d) for d in topic.filter_domains)
    candidates = candidates & allowed
```

Skip the `ft_list` calls entirely if no filters are configured — `ft_list()` with no args may return the full 534-bookmark universe.

**Field-name contract:** `ft show --json` record fields referenced by this pipeline are: `id`, `authorHandle`, `text`, `postedAt`, `bookmarkedAt`, `likeCount`, `repostCount`, `conversationId`, `links[]`, `mediaObjects[]` (containing `type`, `url`, `videoVariants[]`). These are from the explorer's investigation of the real JSONL data. **Verify before coding the cluster/prompt modules** (see build sequence step 3.5). If any field name differs from this list, update this contract and the downstream code together — do not silently accept `None` returns.

### 6.2 `cluster.py` — dedup and cluster

Two functions, one type:

```python
@dataclass
class Cluster:
    canonical: dict              # the highest-engagement bookmark record
    members: list[dict]          # all bookmarks in this cluster (includes canonical)
    cluster_reason: str          # "url" | "text" | "conversation" | "single"
    primary_link: str | None     # normalized URL of the canonical's first link, if any

def normalize_url(url: str) -> str:
    """Lowercase host, strip UTM/fbclid/gclid params, strip trailing slash,
    strip fragment, strip mobile/AMP prefixes."""

def cluster_bookmarks(records: list[dict]) -> list[Cluster]:
    """Group bookmarks into clusters using three signals:
      1. Same conversationId (strongest — multi-part post)
      2. Same normalized primary link
      3. Word-bigram Jaccard ≥ 0.7 on tweet text

    Iterative naive O(N²) grouping — acceptable at 20–50 records per topic:
      for each record:
        find any existing cluster where `share_signal(record, cluster.members)`
          returns True
        if found: merge record into that cluster and mark its reason
        else: start a new cluster

    After initial pass, do ONE more sweep to merge clusters that transitively
    share signals (e.g., A-B by URL, B-C by text → A-B-C). Continue until no
    merges happen. For 50 items this converges in 1–2 sweeps. If corpus grows
    beyond ~500, swap to explicit union-find (see Phase 2).

    Each cluster's `canonical` is the member with max `likeCount + repostCount`.
    Records with no clustering signal become singleton clusters.
    """
```

**Why word bigrams (n=2) and not character 5-grams:** for 280-char social text, word bigrams capture "same take, different wording" well. Character 5-grams are tuned for document-length text — overkill + noisy at this length. See `claude-research.md` §3.

**Jaccard threshold 0.7:** sweet spot for "same core claim, different wording." 0.5 is too permissive, 0.85 misses paraphrases.

### 6.3 `expand.py` — link content expansion

Cache-first disk I/O, two-step fallback, content-length gating. Cache directory: `~/.ft-bookmarks/cache/links/`. Filename: `sha256(normalized_url)[:16].md`.

```python
SKIP_URL_PATTERNS = [
    r"^https?://(www\.)?(x|twitter)\.com/",
    r"^https?://t\.co/",
    r"^https?://(www\.)?arxiv\.org/pdf/",
    r".*\.(pdf|mp4|zip|tar\.gz|dmg)$",
]

# Resolve defuddle at import-time; fail fast if missing from PATH.
DEFUDDLE_PATH: str = shutil.which("defuddle") or raise RuntimeError(
    "defuddle not found on PATH. Install with `npm install -g defuddle`."
)

def ensure_cache_dir(cache_dir: Path) -> None:
    """Create cache_dir (and parents) if missing. Idempotent."""
    cache_dir.mkdir(parents=True, exist_ok=True)

def should_skip_url(url: str) -> bool:
    """True if the URL matches any pattern we know defuddle can't handle."""

def extract_link(url: str, cache_dir: Path) -> LinkExtraction:
    """Extract clean markdown content for url, using:
      1. Cache lookup (return immediately if present)
      2. defuddle parse <url> --md  (via DEFUDDLE_PATH; subprocess timeout 30s)
      3. If < 200 chars substantive content, fall through to r.jina.ai
         (via `requests.get(f"https://r.jina.ai/{url}", timeout=30)`)
      4. If r.jina.ai also < 200 chars, mark as failed

    Writes to cache on first success. Caps content at 4000 words when loading
    from cache into a prompt (raw cache retains full content).
    """

@dataclass
class LinkExtraction:
    url: str
    content: str | None          # None if failed
    source: str                  # "cache" | "defuddle" | "jina" | "failed"
    char_count: int
```

**Rate-limit:** `time.sleep(1.5)` between defuddle invocations and between jina calls. Batch of 20 links = ~30s. Acceptable for this use case.

**Substantive content gating:** strip boilerplate markers ("Read more", "Subscribe", `*` separator lines) before counting length. Count visible text, not markup. 200 chars is the empirical cutoff from research for "useful article vs paywall preview."

**Required HTTP behavior:** the r.jina.ai fallback MUST pass `timeout=30` to every `requests.get()` call. `requests` has no default timeout and will hang indefinitely on a slow server otherwise.

### 6.4 `prompt.py` — synthesis prompt assembly

Single-piece prompt for v1 (prompt-caching deferred — see §6.5):

```python
@dataclass
class PromptParts:
    system: str                          # fixed system instructions
    user_message: str                    # topic definition + clusters + prior body

def build_prompt(
    topic: TopicConfig,
    clusters: list[Cluster],
    extractions: dict[str, LinkExtraction],  # url -> LinkExtraction
    prior_synthesis: PriorSynthesis | None,
    new_cluster_ids: set[int],           # canonical IDs new since last run
) -> PromptParts:
    """Assemble the prompt. New clusters are marked inline with [NEW]
    rather than being listed in a separate section (Opus review #14 —
    eliminates redundancy; keeps cluster context in one place).

    User message structure:
      # Topic: <title>
      # Goal: <goal>

      ## Prior synthesis
      <prior body, or "Fresh topic — no prior synthesis.">

      ## Clusters (N total, M new)
      For each cluster, rank-ordered:
        ### [NEW] Cluster K — engagement X, posted <date>   (if canonical is new)
        ### Cluster K — engagement X, posted <date>         (otherwise)
        - Canonical: @handle — <tweet text>
        - Tweet URL: <url>
        - Also posted by: @h1, @h2 (only if cluster has multiple members)
        - Linked article: <expanded content, capped at 4000 words, or "extraction failed">
        - Video attached: <url or "none">
    """
```

The system prompt is a fixed string that directs Claude to:
- Output clean markdown only
- Cite every claim as `[@handle](tweet-url)`
- Call out hype (demos, announcements, screenshots) vs substance (code, benchmarks, real usage)
- Collapse repeated takes; prefer the highest-engagement source
- Never invent information; if sources are thin, say so
- When `[NEW]` clusters are present AND a prior synthesis exists, open with a brief "What's new since last update" section summarizing the new material, then weave updates into the body without rewriting preserved sections
- Structure output in this order: optional "What's new since last update" → body → "Videos worth watching" appendix (list all `mediaObjects` videos; say "(no videos)" if none) → "Sources" (list every cited tweet URL with `@handle`)

### 6.5 `synth.py` — Anthropic SDK call

Single function, no retry logic (the SDK retries internally for transient errors):

```python
@dataclass
class SynthResult:
    text: str
    input_tokens: int
    output_tokens: int
    cost_usd: float

def synthesize(parts: PromptParts, model: str = "claude-sonnet-4-6") -> SynthResult:
    """Call Anthropic messages API.

    Uses max_tokens=4096 (sufficient for synthesis output).
    Computes cost_usd from usage and pinned Sonnet 4.6 pricing.
    Warns (via logger) if input_tokens > 50k; hard-fails if > 80k unless
    override flag set.
    """
```

**Prompt caching deferred to Phase 2.** Opus review #7 was right: our "stable" block (all clusters) actually changes on every meaningful run because new bookmarks shift the cluster list. Caching only the system prompt saves ~$0.01/run — not worth the code complexity. v1 uses a vanilla single-block message. If costs become painful, revisit with a smarter partition (e.g., cache just the system prompt + list of stable cluster IDs).

**Cost computation:** pinned constants at top of `synth.py`:

```python
# Pricing per 1M tokens — Sonnet 4.6, as of 2026-04-21.
# Source: https://www.anthropic.com/pricing
# Update these constants when model pricing changes and rename with new date.
SONNET_46_INPUT_PRICE_PER_1M_USD_AS_OF_20260421 = 3.00
SONNET_46_OUTPUT_PRICE_PER_1M_USD_AS_OF_20260421 = 15.00
```

Sanity-check only — not billing-grade.

### 6.6 `output.py` — frontmatter I/O, state diff

```python
@dataclass
class PriorSynthesis:
    body: str                              # body content only (post-frontmatter)
    source_bookmark_ids: set[int]
    last_updated: datetime

def ensure_output_dir(output_dir: Path) -> None:
    """Create output_dir (and parents) if missing. Idempotent."""
    output_dir.mkdir(parents=True, exist_ok=True)

def read_prior(path: Path) -> PriorSynthesis | None:
    """Read existing synthesis file. Returns None if file doesn't exist.
    Raises MalformedSynthesis if frontmatter is present but invalid."""

def write_synthesis(
    path: Path,
    topic: TopicConfig,
    clusters: list[Cluster],
    result: SynthResult,
) -> None:
    """Write synthesis with frontmatter. Atomic: write to tempfile in the
    same directory, fsync, then os.replace onto the target path. Wrapped
    in try/except so a crash unlinks the tempfile. Guarantees no partial
    output file ever lands at `path`.

    Frontmatter fields: topic, title, last_updated, source_bookmark_ids,
    last_bookmark_bookmarked_at, usage.
    """

def new_bookmark_ids(
    candidates: list[dict], prior: PriorSynthesis | None
) -> set[int]:
    """Compute IDs present in candidates but not in prior.source_bookmark_ids.
    Returns all candidate IDs if prior is None."""
```

**Removed from prior design:** `PriorSynthesis.expanded_links` (Opus review #18). The disk cache at `~/.ft-bookmarks/cache/links/` handles "don't re-extract" already; the frontmatter field was redundant.

### 6.7 `cli.py` — orchestration

This is the only stateful module — strings the above stages together and handles user-facing output.

```python
def main(argv: list[str] | None = None) -> int:
    """Argparse entry point. Flags:
      <slug>            Update one topic
      --all             Update every topic with new matching bookmarks
      --list            Print topic slugs and last-updated timestamps
      --full            Ignore state; regenerate the topic from scratch
      --no-sync         Skip the `ft sync` step (debugging only)
      --override-token-limit  Allow input > 80k tokens (dangerous)
    """

def run_topic(topic: TopicConfig, *, full: bool) -> RunReport:
    """Execute the pipeline for one topic. Returns summary stats."""

@dataclass
class RunReport:
    slug: str
    candidates_total: int
    candidates_new: int
    clusters: int
    expanded_links_ok: int
    expanded_links_failed: int
    output_path: Path
    cost_usd: float
    skipped: bool              # True if no new bookmarks
    skip_reason: str | None
```

Top-level flow in `main`:

1. `load_env()` — fail fast if API key missing
2. `topics = load_topics(project_root / "topics.yaml")`
3. If `--list`: print and exit
4. If not `--no-sync`: `ft_client.ft_sync()`
5. Select target topics: one slug, or all
6. For each topic: `run_topic()`, collect `RunReport`
7. Print summary line per topic, final total

**Error handling policy:** errors inside `run_topic` for one topic do NOT abort `--all`. They are logged to stderr and the topic is marked failed in the final summary. Errors in `load_env`, `load_topics`, or `ft_sync` abort immediately.

## 7. `run_topic()` stage sequence

Execution order inside `run_topic`. **The ordering was revised per Opus review #2**: link expansion MUST happen before `must_include_any`/`must_exclude` filtering, because `openclaw-security`'s security keywords often appear only in linked articles, not tweet text.

1. **Gather candidates.** `candidates = union(ft_search(q) for q in topic.queries)`. If `topic.filter_categories` or `topic.filter_domains` set, intersect with `ft_list` allow-set (see §6.1).
2. **Read prior state.** `prior = read_prior(concepts_dir / f"{slug}.md")` (None if file absent or `--full` set).
3. **Early exit.** If `not --full` AND `new_bookmark_ids(candidates, prior) == {}`: return `RunReport(skipped=True, skip_reason="no new bookmarks")`. No API call, no expansion, no cost.
4. **Load full records.** `records = [ft_show(id) for id in candidates]` (sequential).
5. **Normalize URLs.** For each record, compute `normalized_primary_link = normalize_url(r["links"][0])` if `r["links"]` non-empty.
6. **Collect URLs to expand** (from all candidate records, not just canonical — since we haven't clustered yet). Filter via `should_skip_url`.
7. **Expand content.** `extractions = {u: extract_link(u, cache_dir) for u in urls_to_expand}`. Sequential, 1.5s delay between external calls.
8. **Apply text filters** (`must_include_any`, `must_exclude`) against `tweet_text + expanded_article_text_if_any`. Drop records that fail.
9. **Cluster filtered records.** `clusters = cluster_bookmarks(filtered_records)`.
10. **Rank clusters.** Sort by `engagement × recency_decay` where `recency_decay = exp(-days_since_bookmarked / 60)`. Keep top `topic.max_bookmarks`.
11. **Compute new-cluster set.** `new_cluster_ids = {c.canonical["id"] for c in clusters if c.canonical["id"] not in prior.source_bookmark_ids}` (or all canonical IDs if `prior is None`).
12. **Build prompt.** `parts = build_prompt(topic, clusters, extractions, prior, new_cluster_ids)`.
13. **Token sanity check.** `estimated_tokens = len(parts.user_message) / 3.5`. If > 80k, refuse unless `--override-token-limit`. If > 50k, warn to stderr. (Conservative heuristic: real token count can differ by ±15%.)
14. **Synthesize.** `result = synthesize(parts, model="claude-sonnet-4-6")`.
15. **Write output.** `ensure_output_dir(concepts_dir)`; `write_synthesis(concepts_dir / f"{slug}.md", topic, clusters, result)`. Atomic — all-or-nothing; no partial outputs.
16. Return populated `RunReport`.

**Pre-flight (once, at `main()` entry):** `ensure_cache_dir(cache_dir)` so step 7 doesn't crash. Shared across all topics in a single `--all` run.

## 8. Slash commands

### 8.1 `.claude/commands/update-topic.md`

Thin wrapper. Body:

```
Run the topic synthesis pipeline for the named topic.

Steps:
1. Run: `cd /Users/aitestbed/projects/bookmarks && uv run python scripts/synthesize_topic.py $ARGUMENTS`
2. Report the script output back to the user, formatted as a short summary.
3. If the output mentions an output path, surface it as a clickable link.
4. If the script returns non-zero, report the error clearly.

Arguments: single topic slug (e.g., `karpathy-second-brain`). List available slugs by running with `--list` if unsure.
```

### 8.2 `.claude/commands/update-topics.md`

```
Run the topic synthesis pipeline for ALL configured topics that have new bookmarks.

Steps:
1. Run: `cd /Users/aitestbed/projects/bookmarks && uv run python scripts/synthesize_topic.py --all`
2. Report per-topic summary back, noting which topics were skipped (no new bookmarks) vs updated.
3. Show total cost.
```

Both wrappers assume the user invokes from within the repo or Claude Code auto-resolves the working directory. If not, the `cd` in the command handles it.

## 9. Docs and config updates to existing files

### `CLAUDE.md` (append)

Append a section at the bottom:

```markdown
## Synthesis pipeline

The `scripts/synthesize_topic.py` pipeline produces topic-scoped syntheses of X bookmarks at `~/.ft-bookmarks/md/concepts/<slug>.md`. Config: `topics.yaml`. See `planning/claude-plan.md` for architecture.

Invocation:
- `/update-topic <slug>` — update one topic
- `/update-topics` — update all topics with new matches
- `python scripts/synthesize_topic.py --list` — list topics and status

ANTHROPIC_API_KEY lives in `.env` (gitignored). Never set it in the shell environment — the Python script loads it via `python-dotenv` at runtime so that Claude Code and other API-aware tools keep using subscription auth when not running the pipeline.
```

### `.gitignore` (append)

```
.env
.venv/
```

(Already includes `.DS_Store`, `.claude/settings.local.json`, `.claude/sessions/`, `__pycache__/`, `*.pyc`.)

### `pyproject.toml` (create)

Project metadata + pinned-loose dep ranges:

```toml
[project]
name = "bookmarks-synth"
version = "0.1.0"
requires-python = ">=3.11"
dependencies = [
    "anthropic>=0.40",
    "python-dotenv>=1.0",
    "PyYAML>=6.0",
    "requests>=2.31",
]
```

No tool configs (no pytest, no ruff). Keep minimal.

## 10. Files to create

| Path | Purpose |
|---|---|
| `.env` | ANTHROPIC_API_KEY (user creates, per `.env.example`) |
| `.env.example` | Template committed to repo. Use the exact placeholder `ANTHROPIC_API_KEY=your-key-here` — avoid the literal `sk-ant-` prefix which triggers secret scanners (GitGuardian etc.) even in example files |
| `.python-version` | `3.11` |
| `pyproject.toml` | Project metadata + deps |
| `topics.yaml` | Five topic definitions per spec §7 |
| `scripts/synthesize_topic.py` | 4-line wrapper calling `bookmarks_synth.cli.main()` |
| `src/bookmarks_synth/__init__.py` | Package marker |
| `src/bookmarks_synth/config.py` | topics.yaml loader + TopicConfig |
| `src/bookmarks_synth/ft_client.py` | `ft` subcommand wrappers |
| `src/bookmarks_synth/cluster.py` | URL normalization + Jaccard + cluster builder |
| `src/bookmarks_synth/expand.py` | defuddle + r.jina.ai + cache |
| `src/bookmarks_synth/prompt.py` | Prompt assembly (three-piece) |
| `src/bookmarks_synth/synth.py` | Anthropic SDK call + cost computation |
| `src/bookmarks_synth/output.py` | Frontmatter I/O + state diff |
| `src/bookmarks_synth/cli.py` | argparse + orchestration |
| `.claude/commands/update-topic.md` | Slash command wrapper |
| `.claude/commands/update-topics.md` | Slash command wrapper |

## 11. Files to modify

| Path | Change |
|---|---|
| `.gitignore` | Add `.env`, `.venv/` |
| `CLAUDE.md` | Append "Synthesis pipeline" section |

## 12. Build sequence

Implementation order that minimizes rework and lets us validate mid-way:

1. **Scaffold:** `pyproject.toml`, `.python-version`, `.gitignore` update, `.env.example`, empty module skeleton. `uv sync` to install deps. Verify `python -c "import anthropic, dotenv, yaml, requests"` works.
2. **`config.py`:** implement + write `topics.yaml`. Verify by running a tiny `load_topics()` script and printing result. No LLM needed.
3. **`ft_client.py`:** implement `ft_sync`, `ft_search`, `ft_show`, `ft_list`. Verify by calling each from a REPL against the real local cache (534 bookmarks).
3.5. **Pin `ft show` field names.** Run `ft show <any-id> --json | jq keys` against a real bookmark. Confirm the fields listed in §6.1's field-name contract (`id`, `authorHandle`, `text`, `postedAt`, `bookmarkedAt`, `likeCount`, `repostCount`, `conversationId`, `links`, `mediaObjects`) all exist as written. If any field name differs (e.g., snake_case instead of camelCase), update the contract in §6.1 AND any downstream module that references it — do not let pipelines silently accept `None` values. Also verify `mediaObjects[i].videoVariants` for one bookmark that contains a video. This step is blocking for the cluster and prompt modules.
4. **`cluster.py`:** implement URL normalization and Jaccard. Verify with hand-picked duplicate bookmarks from the real cache.
5. **`expand.py`:** implement defuddle call, r.jina.ai fallback, cache logic. Verify by extracting content for 5 distinct URLs (including one paywalled and one JS-rendered as failure-mode check).
6. **`output.py`:** implement frontmatter read/write. Verify by round-tripping a fake synthesis file.
7. **`prompt.py`:** implement prompt assembly. Verify by printing a prompt for a real topic and eyeballing it. No API call yet.
8. **`synth.py`:** implement the SDK call. Verify end-to-end with ONE topic (e.g., `perplexity-computer` — smallest corpus).
9. **`cli.py`:** stitch together. Verify `--list`, single-slug run, `--all`.
10. **Slash commands:** write both `.md` files. Verify `/update-topic perplexity-computer` works in Claude Code.
11. **Run all 5 topics:** execute `/update-topics`. Spot-check output quality per §13.

## 13. Verification (v1 done-criteria)

Done-definition per user: "All 5 topics generate end-to-end, spot-check quality." No unit tests.

### Pre-flight checks
- `uv sync` completes cleanly
- `python -c "from dotenv import load_dotenv; from pathlib import Path; load_dotenv(Path('.env')); import os; assert os.getenv('ANTHROPIC_API_KEY')"` passes
- `echo $ANTHROPIC_API_KEY` in a fresh shell returns empty (confirms no leak)
- `git ls-files` does NOT include `.env`

### Smallest-topic smoke test
- `python scripts/synthesize_topic.py perplexity-computer` runs without exception
- `ft sync` ran first (check `ft status` before/after)
- At least one link cached in `~/.ft-bookmarks/cache/links/`
- Output at `~/.ft-bookmarks/md/concepts/perplexity-computer.md` exists
- Frontmatter has: `topic`, `title`, `last_updated` (ISO-8601), `source_bookmark_ids` (non-empty list), `usage.input_tokens`
- Body has: "Sources" section listing tweet URLs with `@handle` prefix
- If corpus had videos: "Videos worth watching" appendix; else: absent
- Total cost in usage < $1

### Idempotence
- Re-run the same command immediately
- Expected: `No new bookmarks for perplexity-computer. Last updated <date>.` and no API call (cost == 0)

### Incremental update
- Manually delete the two newest IDs from `source_bookmark_ids` in the frontmatter
- Re-run the command
- Expected: API is called; output file has a new "What's new since last update" section at top; prior body content is preserved

### Full run
- `python scripts/synthesize_topic.py --all`
- Each of 5 topics produces a file under `~/.ft-bookmarks/md/concepts/`
- Spot-check each for: citations resolve to real X URLs, dedup-driven "also posted by" lines present where appropriate, hype/substance distinction visible in language

### Slash command
- From Claude Code: `/update-topic perplexity-computer` executes the script and reports results
- From Claude Code: `/update-topics` executes and summarizes

### Security / key hygiene
- Confirm no key in git history: `git log --all -p | grep -i anthropic` returns nothing
- Confirm key is not in `.gitignore` ignore-miss (i.e., `.env` is actually ignored — `git status` after editing `.env` should show no change)

## 14. Open items for reviewer

(Not blockers — can be resolved during implementation or deferred.)

1. **`ft sync` failure policy in `--all`.** Current plan: abort the whole run if sync fails. Alternative: warn and continue with stale cache. Leaning toward abort for clarity.
2. **Cache invalidation for extracted articles.** Current plan: never invalidate. User re-runs with `--full` to force re-extraction. Alternative: TTL-based (30 days?). Leaning toward never — articles rarely change and the user always has escape hatch.
3. **Token warning / hard-block thresholds.** Current plan: warn at 40k input tokens, hard-block at 80k. The 80k hard-block is roughly half the Sonnet 200k window — leaves headroom for output and cache overhead. Override flag exists.
4. **Prior synthesis inclusion in prompt.** We pass the full prior body so Claude can "update in place." For topics that grow large, this bloats input cost. Possible: truncate prior body to last N sections, or summarize it first. Leaning toward no pre-processing for v1 — measure cost, optimize later if needed.

## 15. Phase 2 roadmap (explicitly deferred from v1)

Captured here so nothing is lost:

1. **YouTube transcripts via `yt-dlp`.** Add `--write-auto-subs --skip-download` pipeline, VTT dedup (stdlib regex from research), optional `--cookies-from-browser chrome` for 403/429 mitigation. Integrates into §7 after `extract_link`: for each mediaObjects[] video URL, fetch caption. New cache dir `~/.ft-bookmarks/cache/videos/`. Append per-video transcript snippet under the cluster in the prompt.
2. **X-native video transcription.** `yt-dlp` to fetch MP4 (videoVariants already present in records), then local Whisper for transcript. Slow and compute-heavy — opt-in via `topic.transcribe_xnative: true`.
3. **Embedding-based dedup.** Add `sentence-transformers/all-MiniLM-L6-v2` as an optional pass for Jaccard-ambiguous pairs (0.3 ≤ j < 0.65). Cosine threshold 0.87. Gated by `topic.semantic_dedup: true` to avoid loading PyTorch on every run.
4. **Scheduling.** `/loop 7d /update-topics` or cron. No code changes to the pipeline itself.
5. **Shared-corpus caching.** When multiple topics share queries (openclaw + openclaw-security), cache the fetched records per query-hash within a single `--all` run.
6. **Obsidian vault handoff.** If user sets up a dedicated Obsidian vault, offer a `--output-dir <path>` flag (or symlink `~/.ft-bookmarks/md/concepts/` into the vault).
7. **Prompt caching revisit.** Deferred from v1 per Opus review #7. If costs become painful, partition the prompt so that the system block + a stable slice of "old" clusters get `cache_control`; new clusters and prior synthesis body remain uncached. Requires cluster-stability tracking across runs (the cluster-of-a-bookmark isn't stable when new neighbors join).
8. **Recency in canonical selection.** Currently canonical = max engagement. Consider `engagement × recency_decay` to prefer newer high-engagement posts when an old post and a recent post cover the same link.
9. **Formal union-find clustering.** Replace the naive O(N²)-with-sweeps implementation when corpus grows beyond ~500 records per topic.
10. **`[project.scripts]` entry.** Add `synthesize-topic = "bookmarks_synth.cli:main"` to `pyproject.toml` so slash commands can invoke `uv run synthesize-topic` instead of `uv run python scripts/synthesize_topic.py`. Minor robustness win.
