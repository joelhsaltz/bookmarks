# Interview Transcript — Topic Synthesis System

*Conducted 2026-04-21 after research (`claude-research.md`). Questions focused on decisions the initial spec left open and on trade-offs surfaced by research.*

---

## Round 1: Research-driven decisions

### Q1: Which synthesis call — Anthropic SDK or `claude -p` CLI?

**Answer:** Anthropic Python SDK with `ANTHROPIC_API_KEY`.

**Rationale from research:** `claude -p` has three unfixable bugs in batch-script contexts (issues #7263, #9026, #12312 — all closed as "not planned" by Anthropic): empty output on stdin > ~7000 chars, hangs without TTY, hardcoded ~120k-char prompt ceiling. SDK avoids all three.

### Q2: Behavior when `defuddle` extraction is thin (< 200 chars)?

**Answer:** Try r.jina.ai as fallback, then give up.

**Rationale:** r.jina.ai runs a real headless browser, handles JS-rendered pages and some paywalls. Free tier ~200 req/day is plenty. Single HTTP GET, zero install.

### Q3: YouTube authentication for `yt-dlp`?

**Answer:** Defer YouTube transcription to Phase 2 entirely.

**Rationale:** User wants to see how the rest of the system behaves before investing in transcript handling. Keeps v1 scope tight. Videos still surface via the "Videos worth watching" appendix (see Q6).

### Q4: Cost ceiling per synthesis?

**Answer:** Soft cap $1 per topic.

**Rationale:** Sonnet 4.6 at ~60k input + 4k output tokens fits comfortably. ~$5/week to run all 5 topics weekly. Good quality/cost balance.

---

## Round 2: Clarifying follow-ups

### Q5: ANTHROPIC_API_KEY handling — how to avoid polluting shell env?

**User concern:** Having the API key in shell env causes some tools (including Claude Code itself under certain conditions) to silently switch from subscription billing to API billing. User wants the key visible *only* when this specific script is running.

**Recommended solution (accepted):**
- Store key in project-local `.env` at `/Users/aitestbed/projects/bookmarks/.env`
- Script loads via `python-dotenv` at runtime — key enters process env only for that invocation
- `.env` added to `.gitignore` (repo is public)
- Global CLAUDE.md hook already blocks Claude's Edit/Write on `.env*` files (safety net)
- Nothing added to `~/.zshrc` — shell stays clean

**Not taken:** `direnv` — defeats the "visible only during script execution" property by auto-loading on `cd`.

**User has an existing API key** — just needs a setup note on where to paste it.

### Q6: How should videos appear in syntheses (given YouTube transcription deferred)?

**Answer:** "Videos worth watching" appendix at the bottom of each synthesis.

**Behavior:**
- Collect video URLs from source bookmarks into a named appendix
- Tweet text containing the video is still cited in the body proper (synthesis prompt receives it)
- User watches videos themselves; synthesis doesn't fake transcript content

### Q7: Should `/update-topic` auto-run `ft sync` first?

**Answer:** Yes — always sync first.

**Rationale:** One command does everything, ~20–30s sync overhead is cheap insurance against "I forgot to sync" syntheses. Default: safe.

### Q8: v1 done-definition — how much testing upfront?

**Answer:** All 5 topics generate end-to-end, spot-check quality.

**Rationale:** Personal-use tool. Run each of the 5 topics once, confirm reasonable output, confirm "What's new" updates work on re-run. Ship. No unit tests for v1.

---

## Summary of decisions

| Area | Decision |
|---|---|
| Synthesis call | Anthropic Python SDK (not `claude -p`) |
| API key | Project-local `.env`, loaded by `python-dotenv` at runtime |
| `.gitignore` | Add `.env` |
| Link fallback | r.jina.ai after thin defuddle output |
| YouTube transcripts | Deferred to Phase 2 |
| Videos in v1 | "Videos worth watching" appendix |
| Auto-sync | `/update-topic` runs `ft sync` first |
| Cost cap | $1/topic soft cap (Sonnet 4.6) |
| Testing | End-to-end spot-check only for v1 |
| Dedup | Word bigram Jaccard, threshold 0.7 (changed from char 5-gram) |
| URL clustering | Add URL normalization as separate signal |
