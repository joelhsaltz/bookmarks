# TDD Plan — Bookmarks Topic Synthesis System

*v1 testing strategy. Companion to `claude-plan.md`. Reflects the user's stated done-definition: "5 topics generate end-to-end, spot-check quality." No unit tests for v1.*

---

## Testing Approach (recorded for `claude-research.md` §Testing)

**Chosen approach:** End-to-end smoke tests only, executed manually during implementation and before declaring v1 done.

**Framework (deferred to Phase 2):** `pytest` with fixtures is the recommended Python default if unit tests are added later.

**Rationale:**
- Personal tool; single user; no deployment pipeline
- External surface (CLI + slash commands) is tiny
- Bugs surface fast during spot-checking because output is human-read immediately
- Unit tests would cost ~2x implementation time for minimal correctness insurance at this scale

**Phase 2 trigger for unit tests:** if the pipeline is extended to transcribe videos, support semantic dedup, or serve >1 user, add the unit-test suite described below before extending.

---

## E2E verification (v1 done-criteria)

These are the authoritative tests for v1. Source: `claude-plan.md` §13. Reproduced here so implementers can track them as checkable items.

### Pre-flight (verify before any topic run)

- [ ] `uv sync` completes cleanly with no errors
- [ ] `python -c "from dotenv import load_dotenv; load_dotenv(); import os; assert os.getenv('ANTHROPIC_API_KEY')"` passes
- [ ] `echo $ANTHROPIC_API_KEY` in a fresh shell returns empty (key is NOT leaked into global env)
- [ ] `git ls-files` does NOT include `.env`
- [ ] `shutil.which("defuddle")` returns a valid path (expansion module imports successfully)
- [ ] `shutil.which("fieldtheory")` returns `/opt/homebrew/bin/fieldtheory`
- [ ] `ft show <any-id> --json | jq keys` shows all fields from §6.1's field-name contract

### Smoke test: smallest topic first

- [ ] `python scripts/synthesize_topic.py perplexity-computer` runs without exception
- [ ] `ft sync` ran first and succeeded (check `ft status` before/after)
- [ ] At least one article cached at `~/.ft-bookmarks/cache/links/<hash>.md`
- [ ] Output file exists at `~/.ft-bookmarks/md/concepts/perplexity-computer.md`
- [ ] Frontmatter contains: `topic`, `title`, `last_updated` (ISO-8601), `source_bookmark_ids` (non-empty list), `usage.input_tokens`
- [ ] Body contains a "Sources" section listing tweet URLs with `@handle` prefix
- [ ] If corpus had videos: "Videos worth watching" appendix lists them; if none: appendix says "(no videos)"
- [ ] `result.cost_usd` in the frontmatter is under $1

### Idempotence

- [ ] Re-running the same command immediately prints `No new bookmarks for perplexity-computer. Last updated <date>.`
- [ ] No API call fired (confirm via no new usage record in frontmatter)

### Incremental update

- [ ] Manually delete the two newest IDs from `source_bookmark_ids` in the frontmatter
- [ ] Re-run the command
- [ ] API IS called
- [ ] Output file has a "What's new since last update" section at the top
- [ ] Prior body content is preserved (not rewritten from scratch)
- [ ] New clusters appear marked `[NEW]` in the synthesis

### Full run

- [ ] `python scripts/synthesize_topic.py --all` completes
- [ ] Each of 5 topics produces a file under `~/.ft-bookmarks/md/concepts/`
- [ ] Spot-check each for quality:
  - Citations resolve to real X URLs
  - Dedup-driven "also posted by" lines present where appropriate
  - Hype/substance distinction visible in language
  - `openclaw-security` actually filtered to security content (high-risk filter — see Opus review #2)

### Slash-command wiring

- [ ] From Claude Code: `/update-topic perplexity-computer` executes the script and reports results
- [ ] From Claude Code: `/update-topics` executes and shows a per-topic summary with total cost

### Security / key hygiene

- [ ] `git log --all -p | grep -i 'sk-ant-'` returns nothing (no key in git history)
- [ ] `.env` edit shows no git diff (confirms `.gitignore` excludes it)
- [ ] Running any `claude` CLI command from within this project does NOT log "switched to API billing" or similar — it uses subscription auth as expected

---

## Phase 2 unit-test stubs (DEFERRED — do not write for v1)

If v1 scope expands and unit tests become worthwhile, these are the specific stubs to implement under `tests/`. They are documented here so the investment is clear, not to be written now.

### `tests/test_config.py`

- Test: `load_topics` accepts a valid YAML file with all fields
- Test: `load_topics` rejects duplicate slugs (raises `ConfigError`)
- Test: `load_topics` rejects empty queries list
- Test: `load_topics` rejects `max_bookmarks` outside [5, 100]
- Test: `load_topics` applies default values (max_bookmarks=30) when fields missing
- Test: `find_topic` raises `TopicNotFound` with available slugs listed when not found

### `tests/test_cluster.py`

- Test: `normalize_url` strips UTM/fbclid/gclid params
- Test: `normalize_url` strips trailing slash and fragment
- Test: `normalize_url` removes AMP and m./mobile prefixes
- Test: `normalize_url` lowercases host but preserves path case
- Test: `cluster_bookmarks` groups by conversationId (strongest signal)
- Test: `cluster_bookmarks` groups by normalized URL match
- Test: `cluster_bookmarks` groups by word-bigram Jaccard ≥ 0.7
- Test: `cluster_bookmarks` handles transitive merging (A-B URL, B-C text → A-B-C)
- Test: `cluster_bookmarks` picks highest-engagement member as canonical
- Test: `cluster_bookmarks` creates singletons for records with no matches
- Test: Jaccard 0.69 on two records does NOT merge them
- Test: Jaccard 0.71 on two records DOES merge them

### `tests/test_expand.py`

- Test: `should_skip_url` matches x.com, twitter.com, t.co
- Test: `should_skip_url` matches arxiv.org/pdf/ and binary extensions
- Test: `should_skip_url` allows arxiv.org/abs/, substack.com, general URLs
- Test: `extract_link` returns cached content on second call for same URL
- Test: `extract_link` falls through to r.jina.ai when defuddle output < 200 chars
- Test: `extract_link` marks `source="failed"` when both sources return thin content
- Test: `extract_link` uses `timeout=30` on r.jina.ai request (verify via mock)
- Test: Cache filename is deterministic: `sha256(normalized_url)[:16].md`
- Test: `ensure_cache_dir` creates nested directories if missing

### `tests/test_output.py`

- Test: `write_synthesis` + `read_prior` round-trip preserves all frontmatter fields
- Test: `read_prior` returns None when file doesn't exist
- Test: `read_prior` raises `MalformedSynthesis` when frontmatter invalid
- Test: `write_synthesis` is atomic — no partial file lands on disk if write fails
- Test: `write_synthesis` creates output directory if missing
- Test: `new_bookmark_ids` returns set difference correctly
- Test: `new_bookmark_ids` returns all candidate IDs when prior is None

### `tests/test_ft_client.py` (mocked subprocess)

- Test: `ft_sync` raises `FTError` on non-zero subprocess exit
- Test: `ft_search` parses JSON output to list[int]
- Test: `ft_show` returns full record dict
- Test: `ft_list` includes category/domain args correctly

### `tests/test_prompt.py`

- Test: `build_prompt` marks canonicals with IDs in `new_cluster_ids` as `[NEW]`
- Test: `build_prompt` omits "Also posted by" when cluster has single member
- Test: `build_prompt` includes "(no videos)" line when no video attachments
- Test: System prompt contains the required directives verbatim

---

## Test data fixtures (Phase 2)

If unit tests are added:
- `tests/fixtures/topics.yaml` — a valid topics config for `load_topics` tests
- `tests/fixtures/bookmark_records.json` — real `ft show` output samples, anonymized if needed
- `tests/fixtures/defuddle_outputs/` — saved markdown from real URLs (paywalled, JS-rendered, successful)
- `tests/fixtures/synthesis_file.md` — a valid output file for `read_prior` round-trip tests
