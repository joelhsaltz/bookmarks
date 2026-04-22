# Section 4: Synthesis and CLI

## Overview

This section implements the final two modules of the pipeline that were not covered in prior sections, and ties everything together with the CLI orchestrator:

- `src/bookmarks_synth/synth.py` — Anthropic SDK call with token safety and cost computation
- `src/bookmarks_synth/cli.py` — argparse entry point orchestrating the complete 16-step pipeline

**Dependencies (must be complete before starting this section):**
- Section 01: Project scaffold, `pyproject.toml`, `topics.yaml`, `config.py`
- Section 02: `ft_client.py` (`ft_sync`, `ft_search`, `ft_list`, `ft_show`, `FTError`)
- Section 03: `cluster.py`, `expand.py`, `output.py`, `prompt.py` — all four transformation modules

**Blocks:** Section 05 (integration/slash commands + full E2E verification)

---

## Files to Create

| Path | Purpose |
|------|---------|
| `/Users/aitestbed/projects/bookmarks/src/bookmarks_synth/synth.py` | Anthropic SDK call, pricing constants, token guard |
| `/Users/aitestbed/projects/bookmarks/src/bookmarks_synth/cli.py` | argparse entry point, pipeline orchestration, RunReport |

---

## E2E Verification for This Section

These checks apply once both modules are implemented. They are a subset of the full E2E checklist (the complete checklist lives in Section 05).

**Smoke test: one topic end-to-end**

- [ ] `uv run python scripts/synthesize_topic.py perplexity-computer` runs without exception
- [ ] `ft sync` ran first and succeeded
- [ ] At least one article cached at `~/.ft-bookmarks/cache/links/<hash>.md`
- [ ] Output file exists at `~/.ft-bookmarks/md/concepts/perplexity-computer.md`
- [ ] Frontmatter contains: `topic`, `title`, `last_updated` (ISO-8601), `source_bookmark_ids` (non-empty list), `usage.input_tokens`
- [ ] Body contains a "Sources" section listing tweet URLs with `@handle` prefix
- [ ] `result.cost_usd` is under $1

**Idempotence check**

- [ ] Re-running `perplexity-computer` immediately prints `No new bookmarks for perplexity-computer. Last updated <date>.` with no API call

**CLI flags**

- [ ] `python scripts/synthesize_topic.py --list` prints topic slugs and last-updated timestamps (no API call)
- [ ] `python scripts/synthesize_topic.py --no-sync perplexity-computer` skips sync step and completes
- [ ] `python scripts/synthesize_topic.py --all` runs all 5 topics (some may skip if no new bookmarks)

**Note:** Do not write unit tests. v1 uses E2E-only verification per explicit user decision.

---

## `synth.py` — Anthropic SDK Call

**File:** `/Users/aitestbed/projects/bookmarks/src/bookmarks_synth/synth.py`

### Pricing constants

Place these at the top of the file, before any functions. They are named with a dated suffix so it is unambiguous when they were last verified:

```python
# Pricing per 1M tokens — Sonnet 4.6, as of 2026-04-21.
# Source: https://www.anthropic.com/pricing
# Rename these constants with a new date when model pricing changes.
SONNET_46_INPUT_PRICE_PER_1M_USD_AS_OF_20260421 = 3.00
SONNET_46_OUTPUT_PRICE_PER_1M_USD_AS_OF_20260421 = 15.00
```

These are for sanity-checking only, not billing-grade accuracy.

### `SynthResult` dataclass

```python
@dataclass
class SynthResult:
    text: str
    input_tokens: int
    output_tokens: int
    cost_usd: float
```

### `synthesize` function signature

```python
def synthesize(parts: PromptParts, model: str = "claude-sonnet-4-6") -> SynthResult:
    """Call the Anthropic messages API with the assembled prompt.

    Uses max_tokens=4096 for the response (sufficient for synthesis output).
    Computes cost_usd from usage counts and the pinned pricing constants above.

    Token guard:
      - Warns to stderr (via logging) if input_tokens > 50_000
      - Hard-fails (raises TokenLimitExceeded) if input_tokens > 80_000,
        unless the caller has set override=True

    NO cache_control anywhere in this function — deferred to Phase 2.
    The SDK handles internal retries for transient errors.
    """
```

Add a `TokenLimitExceeded` exception class in this module for the hard-fail case.

The `override` parameter for the 80k hard-fail should flow through from `cli.py`'s `--override-token-limit` flag. One clean approach: accept `override: bool = False` as a parameter on `synthesize`.

### Important constraints

- Do NOT add `cache_control={"type":"ephemeral"}` or any `cache_control` parameter anywhere in this file. It is explicitly deferred (Opus review #7).
- The SDK handles its own retries for transient HTTP errors. Do not add retry logic in this module.
- Use `max_tokens=4096`. Do not let the caller override this in v1.
- The model default `"claude-sonnet-4-6"` should match the constant name in the pricing variables. If the model name ever changes, rename the constants together.

---

## `cli.py` — Orchestration and Entry Point

**File:** `/Users/aitestbed/projects/bookmarks/src/bookmarks_synth/cli.py`

### Imports needed

This module imports from all other pipeline modules:

- `config.py`: `load_topics`, `find_topic`, `TopicConfig`, `ConfigError`, `TopicNotFound`
- `ft_client.py`: `ft_sync`, `ft_search`, `ft_list`, `ft_show`, `FTError`
- `cluster.py`: `cluster_bookmarks`, `normalize_url`
- `expand.py`: `extract_link`, `should_skip_url`, `ensure_cache_dir`
- `output.py`: `read_prior`, `write_synthesis`, `new_bookmark_ids`, `ensure_output_dir`, `PriorSynthesis`
- `prompt.py`: `build_prompt`
- `synth.py`: `synthesize`, `TokenLimitExceeded`

### `load_env` function

```python
def load_env() -> None:
    """Load .env from project root using python-dotenv.

    Determines project root as the directory containing this package
    (i.e., two levels up from this file: src/bookmarks_synth/cli.py → project root).

    If ANTHROPIC_API_KEY is missing after loading, prints a specific message:
      'Add ANTHROPIC_API_KEY to .env at <resolved path>'
    and calls sys.exit(2). Never silently falls through.
    """
```

### `RunReport` dataclass

```python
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
    skipped: bool           # True if no new bookmarks (no API call was made)
    skip_reason: str | None
```

### `main` function

```python
def main(argv: list[str] | None = None) -> int:
    """Argparse entry point. Returns exit code (0 on success).

    CLI flags:
      <slug>                    Update one named topic
      --all                     Update every topic that has new bookmarks
      --list                    Print topic slugs and last-updated timestamps, then exit
      --full                    Ignore prior state; regenerate from scratch
      --no-sync                 Skip `ft sync` (for debugging)
      --override-token-limit    Allow input > 80k tokens (dangerous, use with care)

    Top-level flow:
      1. load_env()                         — fail fast if API key missing
      2. load_topics(project_root/topics.yaml)
      3. If --list: print slugs + last_updated and return 0
      4. If not --no-sync: ft_sync()        — abort on FTError
      5. Select topics: single slug or all
      6. ensure_cache_dir(cache_dir)        — once, before the topic loop
      7. ensure_output_dir(output_dir)      — once, before the topic loop
      8. For each topic: run_topic(), collect RunReport
      9. Print per-topic summary line; print final total cost

    Error handling:
      - load_env, load_topics, ft_sync errors: print to stderr and sys.exit(1)
      - run_topic errors for individual topics: log to stderr, mark as failed
        in summary, continue to next topic (--all must not abort on one failure)
    """
```

### `run_topic` function

```python
def run_topic(
    topic: TopicConfig,
    *,
    full: bool,
    override_token_limit: bool,
    cache_dir: Path,
    output_dir: Path,
) -> RunReport:
    """Execute the full pipeline for one topic. Returns RunReport.

    Stage sequence (order is critical — do not reorder):

    1.  Gather candidates: union of ft_search(q) for q in topic.queries.
        If topic.filter_categories or topic.filter_domains set, intersect
        with ft_list allow-set. See §6.1 for the union/intersect logic.
        IMPORTANT: if neither filter is set, do NOT call ft_list() — it
        returns all 534 bookmarks and is slow.

    2.  Read prior state: read_prior(output_dir / f"{topic.slug}.md").
        If --full, treat as None regardless of what the file says.

    3.  Early exit check: if not full AND new_bookmark_ids(candidates_records, prior) == {}:
        return RunReport(skipped=True, skip_reason='no new bookmarks', cost_usd=0.0, ...).
        No API call, no expansion, no cost.

    4.  Load full records: [ft_show(id) for id in candidates] — sequential.

    5.  Normalize URLs: for each record, compute normalized primary link
        from record['links'][0] if links is non-empty.

    6.  Collect URLs to expand: gather all links from all candidate records
        (not just canonical — clustering hasn't happened yet). Filter via
        should_skip_url.

    7.  Expand content: {url: extract_link(url, cache_dir) for url in urls}.
        Sequential, with the 1.5s delay built into expand.py.

    8.  Apply text filters: for each record, combine tweet text + any
        successfully extracted article text. Drop records failing
        must_include_any or must_exclude. These filters use expanded
        content — this is why expansion MUST happen before filtering.
        (openclaw-security relies on this ordering.)

    9.  Cluster filtered records: cluster_bookmarks(filtered_records).

    10. Rank clusters: sort by engagement × recency_decay where
        recency_decay = exp(-days_since_bookmarked / 60). Keep top
        topic.max_bookmarks clusters.

    11. Compute new-cluster IDs: canonical IDs in clusters but not in
        prior.source_bookmark_ids (or all canonical IDs if prior is None).

    12. Build prompt: build_prompt(topic, clusters, extractions, prior,
        new_cluster_ids).

    13. Token estimate: len(parts.user_message) / 3.5 as a heuristic
        (±15% accuracy). Warn stderr if > 50_000. Raise or refuse if
        > 80_000 unless override_token_limit.

    14. Synthesize: synthesize(parts, model='claude-sonnet-4-6',
        override=override_token_limit).

    15. Write output: write_synthesis(output_dir / f'{topic.slug}.md',
        topic, clusters, result).

    16. Return populated RunReport.
    """
```

### Path conventions

The pipeline writes to and reads from these locations. Resolve them relative to a known anchor, not hardcoded absolute paths, so the code works if the user clones to a different location:

- **Output directory:** `~/.ft-bookmarks/md/concepts/` — use `Path.home() / ".ft-bookmarks" / "md" / "concepts"`
- **Cache directory:** `~/.ft-bookmarks/cache/links/` — use `Path.home() / ".ft-bookmarks" / "cache" / "links"`
- **Project root** (for `topics.yaml` and `.env`): resolve from `__file__` as `Path(__file__).resolve().parents[2]` (from `src/bookmarks_synth/cli.py`, going up two levels lands at the project root)

### Error handling policy

This is important for `--all` correctness:

- `load_env()` failure → `sys.exit(2)` (not caught)
- `load_topics()` failure → print to stderr + `sys.exit(1)` (not caught)
- `ft_sync()` failure (`FTError`) → print to stderr + `sys.exit(1)` (not caught)
- `run_topic()` failure for one topic in `--all` → catch `Exception`, log to stderr, mark that topic as failed in the summary, continue with remaining topics
- Single-slug invocation failure → let it propagate, exit nonzero

### Summary output format

After all topics complete, print one line per topic:

```
perplexity-computer  updated  3 new / 12 total  8 clusters  $0.04
karpathy-second-brain  skipped  no new bookmarks
openclaw-security  updated  1 new / 23 total  15 clusters  $0.09
...
Total cost: $0.13
```

For failed topics:
```
some-topic  FAILED  <short error message>
```

---

## `ft_client.py` filter composition reminder

The union/intersect logic for gather-candidates step (step 1 of `run_topic`) is:

```python
candidates = set()
for q in topic.queries:
    candidates |= set(ft_search(q))

if topic.filter_categories or topic.filter_domains:
    allowed = set()
    for c in topic.filter_categories:
        allowed |= set(ft_list(category=c))
    for d in topic.filter_domains:
        allowed |= set(ft_list(domain=d))
    candidates &= allowed
# If neither filter_categories nor filter_domains is set,
# do NOT call ft_list() at all.
```

This logic belongs in `run_topic`, not in `ft_client.py`.

---

## Dependencies on Other Sections (reference only)

The following are provided by earlier sections; do not re-implement them:

- `PromptParts` dataclass — from `prompt.py` (Section 03)
- `PriorSynthesis` dataclass — from `output.py` (Section 03)
- `Cluster` dataclass — from `cluster.py` (Section 03)
- `TopicConfig` dataclass, `ConfigError`, `TopicNotFound` — from `config.py` (Section 01)
- `FTError` — from `ft_client.py` (Section 02)
- All four `ft_*` functions — from `ft_client.py` (Section 02)
- `cluster_bookmarks`, `normalize_url` — from `cluster.py` (Section 03)
- `extract_link`, `should_skip_url`, `ensure_cache_dir` — from `expand.py` (Section 03)
- `read_prior`, `write_synthesis`, `new_bookmark_ids`, `ensure_output_dir` — from `output.py` (Section 03)
- `build_prompt` — from `prompt.py` (Section 03)