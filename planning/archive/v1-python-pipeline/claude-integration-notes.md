# Integration Notes — Opus Review

*Assessment of the 20 issues Opus surfaced in `reviews/iteration-1-opus.md` against the plan in `claude-plan.md`. Issues are grouped by accept/modify/reject.*

---

## Accepted as-is (integrate into plan)

### #1 — Specify intersection logic for queries + filters (HIGH)

**Integrated.** Clarify in §6.1 and §7 step 2: `candidates = union of ft_search(q)`, then `if filter_categories or filter_domains set: candidates = candidates INTERSECT union(ft_list(category=c) for c in filter_categories ∪ ft_list(domain=d) for d in filter_domains)`. Without filters, no `ft_list` call.

### #2 — Move `must_include_any` / `must_exclude` to post-expansion (HIGH)

**Integrated.** This is the highest-risk issue — `openclaw-security` relies entirely on this filter. Move the text filter to AFTER link expansion so keywords in article content are eligible. Specifically: expansion happens at step 7.9 (new), then filter at 7.10 (new), then cluster on the filtered set.

Wait — filtering after clustering would break clusters. Revised: expand FIRST, filter SECOND, cluster THIRD. I'll reorder the stage sequence.

Also add: when filter runs, it checks combined text = `tweet + expanded article content (if present)`. Document explicitly.

### #3, #4 — `mkdir(parents=True, exist_ok=True)` for cache + output dirs (HIGH)

**Integrated.** Add to `expand.py` and `output.py` contracts. Explicit `ensure_cache_dir()` and `ensure_output_dir()` utility or inline at module init.

### #5 — Verify ft show field names before coding cluster/prompt (HIGH)

**Integrated.** Add an explicit pre-implementation task to build sequence: "Step 3.5: Run `ft show <any-id> --json | jq` against real cache, pin the field names used in `ft_client.py` constants, reject any fields not confirmed." Also move `ft_client.py` implementation earlier and make it blocking for downstream stages.

### #6 — Token estimate inaccuracy (MEDIUM)

**Integrated with modification.** Don't use `anthropic.count_tokens()` — the Messages API `count_tokens` endpoint costs money per call and adds latency. Instead, change the heuristic to `/3.5` (more conservative) and raise the warn threshold from 40k to 50k to compensate. Document explicitly: "This is a conservative approximation; real token count may differ by ±15%."

### #9 — Add explicit timeout to r.jina.ai requests (HIGH)

**Integrated.** Change §6.3 contract to specify `requests.get(url, timeout=30)`. Zero ambiguity.

### #12 — Resolve `defuddle` via `shutil.which` at startup (MEDIUM)

**Integrated.** Add to `expand.py` module init: `DEFUDDLE_PATH = shutil.which("defuddle") or raise RuntimeError("defuddle not on PATH")`. Fails fast with clear message.

### #10 — Atomic write with tmp cleanup on failure (LOW)

**Integrated.** Specify `tempfile.NamedTemporaryFile(delete=False, dir=output_path.parent)` in a try/except/finally. 2-line change in the spec.

### #15 — `ft_list` no-op path explicit (LOW)

**Integrated.** Folded into #1. The pseudocode now says "if filter_categories or filter_domains" before any `ft_list` call.

### #16 — `.env.example` use placeholder not `sk-ant-...` prefix (LOW)

**Integrated.** Change §10 to `ANTHROPIC_API_KEY=your-key-here`. Also add a comment noting GitGuardian / secret-scanning behavior.

### #19 — Verify `$ARGUMENTS` slash command interpolation (LOW)

**Integrated.** Add a verification note to build step 10: "Before finalizing slash commands, verify `$ARGUMENTS` is still the active interpolation syntax by checking Claude Code docs."

---

## Accepted with modification

### #7 — Prompt cache partition is wrong

**Modified.** Opus is right that the "all clusters" block changes run-to-run so caching it doesn't help. Two realistic options:

- A) Cache only the system prompt (truly stable)
- B) Don't cache at all

For v1, do (B) — drop `cache_control` entirely. Rationale: with $1/topic budget and incremental updates producing 10-40k input tokens, the cost savings from cache_control on system prompt alone (~2k tokens) are negligible (< $0.01/run). Simplifies the code. Document it as "cache_control deferred; revisit in Phase 2 if costs matter."

Update §6.4 and §6.5.

### #11 — Partial output on `--all` failure (LOW)

**Integrated with clarification.** The atomic write pattern (tmp + rename) already prevents this IF the implementation is correct. Add explicit text: "atomic write guarantees `write_synthesis` is all-or-nothing; no partial output files will appear on failure."

### #13 — Union-find specification

**Accept with modification.** Opus is right that "or equivalent" is sloppy. But the corpus is 20–50 items. A naive N² clustering loop that re-checks membership each time is 2500 operations max — trivially fast. Plan will just specify the approach explicitly: "for each record, check if it shares any cluster signal with any existing cluster. If yes, merge. If no, new cluster. O(N²) is fine at this scale." Explicitly reject the more formal union-find for v1 as overkill; document it as a Phase 2 optimization if corpus grows.

### #14 — "All clusters" + "new clusters" redundancy in prompt

**Modified approach.** Rather than list "new clusters" separately AND include them in "all clusters," mark new clusters inline with `[NEW]` tag in the all-clusters section. Update the prompt instructions accordingly — this also eliminates the redundant section entirely. Update §6.4.

### #17 — Cost constants go stale

**Integrated.** Rename constants with dated suffix, add top-of-file comment with pricing URL.

### #18 — `PriorSynthesis.expanded_links` unused

**Integrated — remove.** Review is right: the field is redundant with disk cache. Delete from `PriorSynthesis` and from the frontmatter spec. Simpler.

---

## Rejected or deferred

### #8 — Canonical selection ignores recency

**Rejected for v1.** Opus notes this is a minor inconsistency. For personal use at this scale, "max engagement" is a reasonable proxy for "most authoritative source." Adding recency to canonical selection adds complexity for minimal benefit. Document as Phase 2 item.

### #20 — `[project.scripts]` entry for cleaner invocation

**Deferred.** Fine improvement but not blocking. Current `uv run python scripts/synthesize_topic.py` works reliably. Adding `[project.scripts]` later takes 2 minutes without breaking anything.

---

## Summary of plan updates

The plan will be edited to:

1. §6.1 / §7: Specify intersection logic for queries vs filters (no `ft_list` call when no filters)
2. §6.2 / §7: **Reorder pipeline**: fetch → expand → filter → cluster → rank (was: fetch → filter → cluster → rank → expand)
3. §6.3: `mkdir(parents=True, exist_ok=True)` for cache dir; `shutil.which("defuddle")` at init; `timeout=30` on r.jina.ai requests
4. §6.3: Specify the "naive N² clustering" approach explicitly; reject union-find for v1
5. §6.4: Drop separate "New clusters" section; mark new clusters with `[NEW]` inline
6. §6.5: Drop `cache_control` entirely; note as Phase 2
7. §6.5: Pricing constants renamed with dated suffix + URL comment
8. §6.6: `mkdir(parents=True, exist_ok=True)` for output dir; atomic write with try/except/finally; remove `expanded_links` from `PriorSynthesis`
9. §7: Token estimate change from `/4` to `/3.5`; warn 50k, hard-block 80k
10. §10: `.env.example` uses `your-key-here` placeholder
11. §12: Add build step 3.5 — pin `ft show` field names from real data before writing cluster/prompt code
12. §15: Add "Phase 2: union-find clustering, cache_control, canonical recency, project.scripts entry"

The user is the authority on whether to ship this v1 — the changes above are what I'd ship if it were my call.
