<!-- PROJECT_CONFIG
runtime: python-uv
test_command: true
END_PROJECT_CONFIG -->

<!-- SECTION_MANIFEST
section-01-scaffold
section-02-ft-client
section-03-pipeline-stages
section-04-synthesis-and-cli
section-05-integration
END_MANIFEST -->

# Implementation Sections Index

**Project:** Bookmarks Topic Synthesis System
**Test strategy:** E2E verification only for v1 (per user decision). `test_command: true` is a no-op placeholder — the real verification steps are in `claude-plan-tdd.md` and run manually. If unit tests are added in Phase 2, update `test_command` to `uv run pytest`.

---

## Dependency Graph

| Section | Depends On | Blocks | Parallelizable |
|---------|------------|--------|----------------|
| section-01-scaffold | — | all | No (foundation) |
| section-02-ft-client | section-01 | section-04 | Yes (parallel with 03) |
| section-03-pipeline-stages | section-01 | section-04 | Yes (parallel with 02) |
| section-04-synthesis-and-cli | section-02, section-03 | section-05 | No |
| section-05-integration | section-04 | — | No |

## Execution Order

1. **section-01-scaffold** (no dependencies) — foundation
2. **section-02-ft-client** AND **section-03-pipeline-stages** (parallel) — independent modules
3. **section-04-synthesis-and-cli** (after 02 AND 03) — ties the pipeline together
4. **section-05-integration** (after 04) — slash commands + E2E verification

## Section Summaries

### section-01-scaffold

Foundation files. Create `pyproject.toml` (with deps: `anthropic`, `python-dotenv`, `PyYAML`, `requests`), `.python-version`, `.env.example` (placeholder `your-key-here`, NOT `sk-ant-...`), update `.gitignore` (add `.env`, `.venv/`), create the `src/bookmarks_synth/` package skeleton with empty `__init__.py`, create `scripts/synthesize_topic.py` as a thin wrapper, write `topics.yaml` with the 5 topic definitions, implement `src/bookmarks_synth/config.py` (TopicConfig dataclass, `load_topics`, `find_topic`, validation), append the "Synthesis pipeline" section to `CLAUDE.md`. Verify `uv sync` succeeds and `load_topics()` returns 5 topics.

### section-02-ft-client

`src/bookmarks_synth/ft_client.py` — subprocess wrapper for `ft` CLI. Implements `ft_sync()`, `ft_search(query)`, `ft_list(category=None, domain=None, author=None)`, `ft_show(bookmark_id)`. Each raises `FTError` on non-zero exit. **Blocking pre-implementation check:** run `ft show <any-id> --json | jq keys` against the real 534-bookmark cache to pin field names (`id`, `authorHandle`, `text`, `postedAt`, `bookmarkedAt`, `likeCount`, `repostCount`, `conversationId`, `links`, `mediaObjects`); update §6.1's contract if anything differs. Verify all four functions against the real local cache.

### section-03-pipeline-stages

The four data-transformation modules, all independent of `ft_client` (they operate on dict records after they've been loaded):

- `src/bookmarks_synth/cluster.py` — URL normalization, word-bigram Jaccard, naive O(N²) clustering with transitive merge sweeps. Cluster dataclass.
- `src/bookmarks_synth/expand.py` — defuddle + r.jina.ai fallback with disk cache. `ensure_cache_dir`, `should_skip_url`, `extract_link`. `DEFUDDLE_PATH` resolved via `shutil.which` at import. `timeout=30` on r.jina.ai.
- `src/bookmarks_synth/output.py` — frontmatter I/O. `PriorSynthesis` dataclass (NO `expanded_links` field), `ensure_output_dir`, `read_prior`, `write_synthesis` (atomic via tempfile+rename with try/except/finally), `new_bookmark_ids`.
- `src/bookmarks_synth/prompt.py` — `PromptParts` dataclass (system + user_message), `build_prompt` with `new_cluster_ids` param for `[NEW]` inline marking. System prompt is a fixed string per §6.4.

Verify each module in isolation: REPL round-trip for `normalize_url`, manual extraction of 5 sample URLs (including paywall/JS cases), round-trip frontmatter through `write_synthesis`/`read_prior`, print a sample prompt and eyeball.

### section-04-synthesis-and-cli

- `src/bookmarks_synth/synth.py` — `SynthResult` dataclass, `synthesize(parts, model)` using the Anthropic SDK. Pricing constants named with dated suffix. Warn > 50k input tokens, hard-fail > 80k unless override. NO `cache_control` (deferred per Opus review #7).
- `src/bookmarks_synth/cli.py` — argparse entry point, `load_env()` (fail fast if key missing), `main()`, `run_topic()`, `RunReport`. Orchestrates the §7 stage sequence exactly as specified (fetch → expand → filter → cluster → rank → synthesize → write). `ensure_cache_dir` + `ensure_output_dir` pre-flight. Error-handling policy per §6.7: per-topic errors don't abort `--all`; env/config/sync failures do.

Verify end-to-end against one topic (`perplexity-computer`).

### section-05-integration

- `.claude/commands/update-topic.md` — slash wrapper that invokes `uv run python scripts/synthesize_topic.py $ARGUMENTS`
- `.claude/commands/update-topics.md` — slash wrapper for `--all`

Then run the full E2E verification checklist from `claude-plan-tdd.md`:
- Pre-flight checks (env, PATH, ft field names)
- Smoke test on `perplexity-computer`
- Idempotence re-run
- Incremental update simulation
- `--all` run across 5 topics with spot-checks
- Slash-command wiring from inside Claude Code
- Security/key-hygiene checks

v1 is done when every checkbox passes.

---

## Notes for implementers

- **Do not write unit tests for v1.** The user explicitly chose E2E-only verification. If implementation reveals a bug that an E2E test doesn't catch, fix it and move on — don't invest in unit tests unless explicitly asked.
- **Run `ft show --json` against real data before writing cluster/prompt code.** Opus review flagged this as the single field-name mismatch that would silently break the pipeline.
- **Pipeline stage ORDER MATTERS.** Expand links BEFORE applying `must_include_any`/`must_exclude`, because `openclaw-security` needs security keywords to match against article content that was fetched. This is documented in §7 of the plan; the section-04 implementer should read that section carefully.
- **`.env` file handling.** The file is gitignored AND blocked from Claude's Edit/Write tools via global hook. The implementer must NOT attempt to write it directly; only document what the user should put in it. Instead, write `.env.example` and the CLAUDE.md instructions.
- **`cache_control` is explicitly deferred.** Do not add `cache_control={"type":"ephemeral"}` to any SDK call in v1. Phase 2 item.
