Now I have all the context needed. Let me generate the section content for `section-03-pipeline-stages`.

# Section 03: Pipeline Stages

## Overview

This section implements four data-transformation modules that are independent of the `ft_client` module. These modules operate on dict records after they have been loaded from the `ft` CLI. They can be implemented in parallel with `section-02-ft-client`.

**Depends on:** section-01-scaffold (package skeleton, pyproject.toml, uv sync)
**Blocks:** section-04-synthesis-and-cli

## Files to Create

- `/Users/aitestbed/projects/bookmarks/src/bookmarks_synth/cluster.py`
- `/Users/aitestbed/projects/bookmarks/src/bookmarks_synth/expand.py`
- `/Users/aitestbed/projects/bookmarks/src/bookmarks_synth/output.py`
- `/Users/aitestbed/projects/bookmarks/src/bookmarks_synth/prompt.py`

## Tests (E2E / Manual Verification)

No unit tests for v1 (explicit user decision). These are the manual spot-checks to run after each module is implemented.

These stubs below are for Phase 2 reference only — do NOT implement them now:

**`tests/test_cluster.py` (Phase 2 stubs, NOT for v1)**
- `normalize_url` strips UTM/fbclid/gclid params
- `normalize_url` strips trailing slash and fragment
- `normalize_url` removes AMP and m./mobile prefixes
- `normalize_url` lowercases host but preserves path case
- `cluster_bookmarks` groups by `conversationId` (strongest signal)
- `cluster_bookmarks` groups by normalized URL match
- `cluster_bookmarks` groups by word-bigram Jaccard >= 0.7
- `cluster_bookmarks` handles transitive merging (A-B URL, B-C text -> A-B-C)
- `cluster_bookmarks` picks highest-engagement member as canonical
- `cluster_bookmarks` creates singletons for records with no matches
- Jaccard 0.69 does NOT merge two records; Jaccard 0.71 DOES merge them

**`tests/test_expand.py` (Phase 2 stubs, NOT for v1)**
- `should_skip_url` matches x.com, twitter.com, t.co
- `should_skip_url` matches arxiv.org/pdf/ and binary extensions (.pdf, .mp4, .zip, .tar.gz, .dmg)
- `should_skip_url` allows arxiv.org/abs/, substack.com, general URLs
- `extract_link` returns cached content on second call for same URL
- `extract_link` falls through to r.jina.ai when defuddle output < 200 chars
- `extract_link` marks `source="failed"` when both sources return thin content
- `extract_link` uses `timeout=30` on r.jina.ai request
- Cache filename is deterministic: `sha256(normalized_url)[:16].md`
- `ensure_cache_dir` creates nested directories if missing

**`tests/test_output.py` (Phase 2 stubs, NOT for v1)**
- `write_synthesis` + `read_prior` round-trip preserves all frontmatter fields
- `read_prior` returns None when file doesn't exist
- `read_prior` raises `MalformedSynthesis` when frontmatter invalid
- `write_synthesis` is atomic — no partial file lands on disk if write fails
- `write_synthesis` creates output directory if missing
- `new_bookmark_ids` returns set difference correctly
- `new_bookmark_ids` returns all candidate IDs when prior is None

**`tests/test_prompt.py` (Phase 2 stubs, NOT for v1)**
- `build_prompt` marks canonicals with IDs in `new_cluster_ids` as `[NEW]`
- `build_prompt` omits "Also posted by" when cluster has single member
- `build_prompt` includes "(no videos)" line when no video attachments
- System prompt contains the required directives verbatim

### v1 Manual Verification Checklist

After each module:

- [ ] **cluster.py**: Open a Python REPL, import `normalize_url`, pass a few URLs with UTM params and trailing slashes, verify correct normalization. Then call `cluster_bookmarks` against a handful of hand-picked records from the real cache that you know are duplicates.
- [ ] **expand.py**: Call `extract_link` for 5 distinct URLs including one paywalled page and one JS-rendered page. Verify at least one cache file lands at `~/.ft-bookmarks/cache/links/`. Verify both failures are gracefully marked `source="failed"`.
- [ ] **output.py**: Call `write_synthesis` with a fake `SynthResult`, then `read_prior` on the written file. Confirm all frontmatter fields survive the round-trip.
- [ ] **prompt.py**: Call `build_prompt` with real data from the `perplexity-computer` topic, print the prompt to stdout, and eyeball it for correct structure.

## Implementation Details

### Module 1: `src/bookmarks_synth/cluster.py`

URL normalization, word-bigram Jaccard deduplication, and a naive O(N²) cluster builder with transitive merge sweeps.

**Data types:**

```python
from dataclasses import dataclass, field

@dataclass
class Cluster:
    canonical: dict              # the highest-engagement bookmark record
    members: list[dict]          # all bookmarks in this cluster (includes canonical)
    cluster_reason: str          # "url" | "text" | "conversation" | "single"
    primary_link: str | None     # normalized URL of canonical's first link, if any
```

**Function signatures and docstrings:**

```python
def normalize_url(url: str) -> str:
    """Lowercase host, strip UTM/fbclid/gclid params, strip trailing slash,
    strip fragment, strip mobile/AMP prefixes (m., mobile., amp.).
    
    Example: 'https://M.Example.Com/article?utm_source=twitter#section'
             -> 'https://example.com/article'
    """

def cluster_bookmarks(records: list[dict]) -> list[Cluster]:
    """Group bookmarks into clusters using three signals in priority order:
      1. Same conversationId (strongest — multi-part thread)
      2. Same normalized primary link (from records' first links[] entry)
      3. Word-bigram Jaccard >= 0.7 on tweet text

    Algorithm:
      - Iterative naive O(N^2) grouping: for each record, find any existing
        cluster where share_signal(record, cluster.members) is True; if found,
        merge into that cluster; else start a new singleton cluster.
      - After initial pass, do ONE more sweep to merge clusters that transitively
        share signals (e.g., A-B by URL, B-C by text → A-B-C). Repeat until no
        merges happen. For 50 items this converges in 1-2 sweeps.
      - Each cluster's canonical is the member with max likeCount + repostCount.
      - Records with no clustering signal become singleton clusters with
        cluster_reason="single".

    cluster_reason is set to the strongest signal that triggered the merge:
    "conversation" > "url" > "text" > "single".
    """
```

**Word-bigram Jaccard — implementation notes:**

Tokenize by whitespace/punctuation, lowercase. Generate all consecutive 2-word pairs (bigrams). Jaccard = `|A ∩ B| / |A ∪ B|` over the bigram sets of two tweet texts. Threshold: **0.7** (sweet spot for "same core claim, different wording"; 0.5 is too permissive, 0.85 misses paraphrases).

Word bigrams are chosen over character 5-grams because 280-char social text is too short for character n-gram reliability.

**Primary link extraction:** use `records["links"][0]` if `records["links"]` is non-empty; pass through `normalize_url`. Be defensive — records may have an empty `links` list.

### Module 2: `src/bookmarks_synth/expand.py`

Disk-cached link content expansion with defuddle as primary and r.jina.ai as fallback.

**Constants and module-level setup:**

```python
import shutil, re, time, hashlib, subprocess, requests
from pathlib import Path
from dataclasses import dataclass

SKIP_URL_PATTERNS = [
    r"^https?://(www\.)?(x|twitter)\.com/",
    r"^https?://t\.co/",
    r"^https?://(www\.)?arxiv\.org/pdf/",
    r".*\.(pdf|mp4|zip|tar\.gz|dmg)$",
]

# Resolved at import-time; fast-fail if defuddle missing.
DEFUDDLE_PATH: str = shutil.which("defuddle") or (_ for _ in ()).throw(
    RuntimeError("defuddle not found on PATH. Install: npm install -g defuddle")
)
```

Note: the `raise` in a module-level expression requires a workaround like the generator trick above, or use a helper function called at import time. Either approach is acceptable.

**Data type:**

```python
@dataclass
class LinkExtraction:
    url: str
    content: str | None          # None if failed
    source: str                  # "cache" | "defuddle" | "jina" | "failed"
    char_count: int
```

**Function signatures and docstrings:**

```python
def ensure_cache_dir(cache_dir: Path) -> None:
    """Create cache_dir (and parents) if missing. Idempotent.
    Calls cache_dir.mkdir(parents=True, exist_ok=True).
    """

def should_skip_url(url: str) -> bool:
    """Return True if the URL matches any pattern in SKIP_URL_PATTERNS.
    These are URLs we know defuddle can't handle or that produce noise.
    """

def _cache_filename(url: str) -> str:
    """Return deterministic filename: sha256(url)[:16] + '.md'."""

def _is_substantive(content: str) -> bool:
    """Return True if content has >= 200 visible text characters after
    stripping boilerplate markers ("Read more", "Subscribe", lines of only
    '*' characters, whitespace-only lines).
    """

def extract_link(url: str, cache_dir: Path) -> LinkExtraction:
    """Extract clean markdown content for url.
    
    Steps:
      1. Cache lookup: if <cache_dir>/<_cache_filename(url)> exists, return
         its content with source="cache".
      2. defuddle: run `defuddle parse <url> --md` (subprocess, timeout=30s).
         If output is substantive (>= 200 chars after stripping boilerplate),
         write to cache and return with source="defuddle".
      3. r.jina.ai fallback: GET https://r.jina.ai/<url> with timeout=30.
         If response is substantive, write to cache and return with
         source="jina".
      4. If both fail: return LinkExtraction(url, None, "failed", 0).
    
    Rate-limit: sleep 1.5s between defuddle invocations and between jina calls.
    Cap content at 4000 words when loading from cache into a prompt (raw cache
    file retains full content; callers are responsible for truncation).
    IMPORTANT: requests.get() MUST pass timeout=30. Never call without timeout.
    """
```

**Cache directory:** `~/.ft-bookmarks/cache/links/`. Cache filename: `sha256(normalized_url)[:16].md`. Note: use the already-normalized URL (from `cluster.normalize_url`) as the cache key for consistency.

**Substantive content gating:** strip boilerplate before counting. 200 visible text characters is the empirical cutoff for "useful article vs paywall preview."

### Module 3: `src/bookmarks_synth/output.py`

Frontmatter I/O and state diffing for incremental synthesis updates.

**Data types:**

```python
from dataclasses import dataclass, field
from datetime import datetime
from pathlib import Path

@dataclass
class PriorSynthesis:
    body: str                              # body content only (post-frontmatter)
    source_bookmark_ids: set[int]
    last_updated: datetime

# NOTE: PriorSynthesis does NOT have an `expanded_links` field.
# The disk cache at ~/.ft-bookmarks/cache/links/ handles re-extraction avoidance.
# The field was removed per Opus review #18.
```

**Custom exceptions:**

```python
class MalformedSynthesis(Exception):
    """Raised when a synthesis file has a frontmatter block that cannot be parsed."""
```

**Function signatures and docstrings:**

```python
def ensure_output_dir(output_dir: Path) -> None:
    """Create output_dir (and parents) if missing. Idempotent."""

def read_prior(path: Path) -> PriorSynthesis | None:
    """Read existing synthesis file at path.
    
    Returns None if the file does not exist.
    Raises MalformedSynthesis if the file exists but its YAML frontmatter
    (between '---' delimiters) cannot be parsed or is missing required fields
    (source_bookmark_ids, last_updated).
    
    The 'body' field contains everything after the closing frontmatter '---'.
    """

def write_synthesis(
    path: Path,
    topic: "TopicConfig",       # from bookmarks_synth.config
    clusters: list["Cluster"],  # from bookmarks_synth.cluster
    result: "SynthResult",      # from bookmarks_synth.synth
) -> None:
    """Write synthesis to path with YAML frontmatter.
    
    Atomic write: write to a tempfile in the same directory, fsync the file
    handle, then call os.replace(tempfile, path). Wrap in try/except/finally
    so a crash or exception always unlinks the tempfile before propagating.
    This guarantees no partial output file ever lands at path.
    
    Frontmatter fields to write:
      - topic: <slug>
      - title: <title>
      - last_updated: <ISO-8601 UTC datetime>
      - source_bookmark_ids: [<int>, ...]   # canonical IDs from clusters
      - last_bookmark_bookmarked_at: <ISO-8601>  # max bookmarkedAt across clusters
      - usage:
          input_tokens: <int>
          output_tokens: <int>
          cost_usd: <float>
    """

def new_bookmark_ids(
    candidates: list[dict], prior: PriorSynthesis | None
) -> set[int]:
    """Return IDs present in candidates but not in prior.source_bookmark_ids.
    
    If prior is None (first run), return all candidate IDs.
    Each candidate dict must have an 'id' field (int).
    """
```

**Frontmatter format:** use `---` delimiters. Parse/write with `yaml.safe_load` / `yaml.dump` (PyYAML). Datetime stored as ISO-8601 UTC string.

**Atomicity detail:** write to `path.parent / (path.name + ".tmp")`. After `f.flush(); os.fsync(f.fileno())`, call `os.replace(tmppath, path)`. The `finally` block must `tmppath.unlink(missing_ok=True)` if the file still exists (i.e., `os.replace` was never reached).

### Module 4: `src/bookmarks_synth/prompt.py`

Assembles the synthesis prompt from clusters, extractions, and prior synthesis state.

**Data types:**

```python
from dataclasses import dataclass

@dataclass
class PromptParts:
    system: str           # fixed system instructions (same on every call)
    user_message: str     # topic definition + clusters + prior body
```

**Function signature and docstring:**

```python
def build_prompt(
    topic: "TopicConfig",
    clusters: list["Cluster"],
    extractions: dict[str, "LinkExtraction"],  # normalized_url -> LinkExtraction
    prior_synthesis: "PriorSynthesis | None",
    new_cluster_ids: set[int],           # canonical IDs new since last run
) -> PromptParts:
    """Assemble the full synthesis prompt.
    
    System prompt is a fixed string (see below). Always identical across calls.
    
    User message structure:
      # Topic: <title>
      # Goal: <goal>

      ## Prior synthesis
      <prior body text, or "Fresh topic — no prior synthesis." if prior is None>

      ## Clusters (N total, M new)
      For each cluster, in rank order (highest first):
        ### [NEW] Cluster K — engagement X, posted <date>   (if canonical["id"] in new_cluster_ids)
        ### Cluster K — engagement X, posted <date>         (otherwise)
        - Canonical: @<authorHandle> — <text>
        - Tweet URL: https://x.com/<authorHandle>/status/<id>
        - Also posted by: @h1, @h2  (omit this line if cluster has only one member)
        - Linked article: <content capped at 4000 words, or "extraction failed" or "no link">
        - Video attached: <url>  (one line per video; omit section if no videos)

    New clusters are marked [NEW] inline — NOT in a separate section.
    This avoids redundancy (Opus review #14).
    
    Engagement = likeCount + repostCount for the canonical member.
    Date = canonical["bookmarkedAt"] (ISO format, truncated to date part).
    Content cap: truncate article content at 4000 words before inserting.
    """
```

**System prompt content (fixed string):**

The system prompt must direct Claude to:
- Output clean markdown only (no commentary, no preamble, no "Sure, here is...")
- Cite every claim as `[@handle](tweet-url)` inline
- Distinguish hype (demos, announcements, screenshots) from substance (code, benchmarks, real usage) — label these explicitly
- Collapse repeated takes; prefer the highest-engagement source
- Never invent information; if sources are thin, say so explicitly
- When `[NEW]` clusters are present AND a prior synthesis exists: open with a brief "What's new since last update" section summarizing only the new material, then weave updates into the body without rewriting preserved sections
- Structure output in this exact order:
  1. "What's new since last update" (only if prior exists and new clusters are present)
  2. Main synthesis body
  3. "Videos worth watching" appendix (list all video URLs from `mediaObjects`; write "(no videos)" if none)
  4. "Sources" section listing every cited tweet URL with `@handle` prefix

## Implementation Notes

### Dependencies Between These Modules

These four modules are independent of each other and of `ft_client.py`. They only depend on the package skeleton from section-01. You can implement them in any order.

The only coupling is type annotation: `prompt.py` imports `TopicConfig` from `config.py`, `Cluster` from `cluster.py`, `LinkExtraction` from `expand.py`, `PriorSynthesis` from `output.py`, and `SynthResult` from `synth.py`. Use `from __future__ import annotations` or string-quoted type hints to avoid circular imports if needed.

### Field Name Contract

These modules reference bookmark record fields by name. The authoritative list (to be confirmed in section-02 step 3.5):

| Field | Type | Used by |
|---|---|---|
| `id` | int | cluster.py (canonical selection), output.py |
| `authorHandle` | str | prompt.py |
| `text` | str | cluster.py (Jaccard), prompt.py |
| `postedAt` | str (ISO-8601) | prompt.py |
| `bookmarkedAt` | str (ISO-8601) | output.py, prompt.py |
| `likeCount` | int | cluster.py (canonical selection), prompt.py |
| `repostCount` | int | cluster.py (canonical selection), prompt.py |
| `conversationId` | str | cluster.py |
| `links` | list[str] | cluster.py, expand.py |
| `mediaObjects` | list[dict] | prompt.py |

`mediaObjects[i]` contains at minimum `type` and `url`. Video records also have `videoVariants`.

**If section-02 reveals that any field name differs from this list, update the field name in ALL four modules in this section together.** Do not silently accept `None` values from wrong field names.

### Rate Limiting in `expand.py`

A batch of 20 links takes approximately 30 seconds due to 1.5s sleeps between calls. This is intentional and acceptable for this use case. Do not parallelize.

### Token Cap in `prompt.py`

Cap linked article content at 4000 words when inserting into the prompt. The raw cache file may be larger; callers of `extract_link` are responsible for truncation before passing to `build_prompt`. A simple approach: `" ".join(content.split()[:4000])`.

### Atomic Write Pattern in `output.py`

```python
import os, tempfile

def write_synthesis(path, topic, clusters, result):
    tmp_path = path.parent / (path.name + ".tmp")
    try:
        with open(tmp_path, "w", encoding="utf-8") as f:
            f.write(rendered_content)
            f.flush()
            os.fsync(f.fileno())
        os.replace(tmp_path, path)
    except Exception:
        tmp_path.unlink(missing_ok=True)
        raise
```

This guarantees that either the full new file lands at `path`, or the old file (if any) is preserved intact.