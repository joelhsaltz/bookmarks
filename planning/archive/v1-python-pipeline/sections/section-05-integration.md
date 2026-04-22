# Section 05: Integration — Slash Commands and E2E Verification

## Overview

This is the final implementation section for the Bookmarks Topic Synthesis System. It depends on all four preceding sections being complete:

- **section-01-scaffold**: Project scaffold, `pyproject.toml`, `topics.yaml`, `config.py`
- **section-02-ft-client**: `src/bookmarks_synth/ft_client.py`
- **section-03-pipeline-stages**: `cluster.py`, `expand.py`, `output.py`, `prompt.py`
- **section-04-synthesis-and-cli**: `synth.py`, `cli.py`, and a verified single-topic end-to-end run

When you arrive here, `python scripts/synthesize_topic.py perplexity-computer` should already work. This section wires up the two slash commands and then executes the full E2E verification checklist.

---

## Files to Create

### `.claude/commands/update-topic.md`

Full path: `/Users/aitestbed/projects/bookmarks/.claude/commands/update-topic.md`

```markdown
Run the topic synthesis pipeline for the named topic.

Steps:
1. Run: `cd /Users/aitestbed/projects/bookmarks && uv run python scripts/synthesize_topic.py $ARGUMENTS`
2. Report the script output back to the user, formatted as a short summary.
3. If the output mentions an output path, surface it as a clickable link.
4. If the script returns non-zero, report the error clearly.

Arguments: single topic slug (e.g., `karpathy-second-brain`). List available slugs by running with `--list` if unsure.
```

### `.claude/commands/update-topics.md`

Full path: `/Users/aitestbed/projects/bookmarks/.claude/commands/update-topics.md`

```markdown
Run the topic synthesis pipeline for ALL configured topics that have new bookmarks.

Steps:
1. Run: `cd /Users/aitestbed/projects/bookmarks && uv run python scripts/synthesize_topic.py --all`
2. Report per-topic summary back, noting which topics were skipped (no new bookmarks) vs updated.
3. Show total cost.
```

Both commands use `cd /Users/aitestbed/projects/bookmarks &&` as a prefix to ensure the working directory is correct regardless of where Claude Code is launched from. The `$ARGUMENTS` variable in `update-topic.md` is passed through from whatever the user types after the slash command.

The `.claude/commands/` directory must exist before writing these files. Create it with `mkdir -p /Users/aitestbed/projects/bookmarks/.claude/commands/` if it doesn't already exist.

---

## E2E Verification Checklist

These checks represent the v1 done-definition. Work through them in order. Do not proceed to the next group if the previous group has a failing check — fix and re-run first.

### Group 1: Pre-flight

Run these before touching any topic:

- [ ] `cd /Users/aitestbed/projects/bookmarks && uv sync` completes cleanly with no errors
- [ ] `cd /Users/aitestbed/projects/bookmarks && python -c "from dotenv import load_dotenv; load_dotenv(); import os; assert os.getenv('ANTHROPIC_API_KEY')"` passes silently
- [ ] `echo $ANTHROPIC_API_KEY` in a fresh shell (new terminal window, not the one where you loaded `.env`) returns empty — the key is NOT leaked into the global shell environment
- [ ] `git ls-files /Users/aitestbed/projects/bookmarks` does NOT list `.env`
- [ ] `python -c "import shutil; print(shutil.which('defuddle'))"` returns a valid path (not `None`)
- [ ] `python -c "import shutil; print(shutil.which('fieldtheory'))"` returns `/opt/homebrew/bin/fieldtheory`
- [ ] `ft show <any-id> --json | jq keys` shows all fields from the contract: `id`, `authorHandle`, `text`, `postedAt`, `bookmarkedAt`, `likeCount`, `repostCount`, `conversationId`, `links`, `mediaObjects`

If field names do not match, stop here. Update `ft_client.py`, `cluster.py`, and `prompt.py` to match actual field names before proceeding.

### Group 2: Smoke test on `perplexity-computer`

- [ ] `python scripts/synthesize_topic.py perplexity-computer` runs without exception (exit code 0)
- [ ] During the run, `ft sync` ran first — verify by running `ft status` before and after to confirm the sync timestamp updated
- [ ] At least one article is cached at `~/.ft-bookmarks/cache/links/<hash>.md` (run `ls ~/.ft-bookmarks/cache/links/` to verify non-empty)
- [ ] Output file exists at `~/.ft-bookmarks/md/concepts/perplexity-computer.md`
- [ ] Frontmatter of that file contains all required fields: `topic`, `title`, `last_updated` (ISO-8601 format), `source_bookmark_ids` (non-empty list), `usage.input_tokens`
- [ ] Body contains a "Sources" section listing tweet URLs with `@handle` prefix
- [ ] If the corpus contained videos: a "Videos worth watching" appendix is present; if none: the appendix is either absent or says "(no videos)"
- [ ] `cost_usd` (from the `usage` frontmatter block) is under $1

To inspect the frontmatter, run: `head -30 ~/.ft-bookmarks/md/concepts/perplexity-computer.md`

### Group 3: Idempotence

- [ ] Re-run `python scripts/synthesize_topic.py perplexity-computer` immediately after Group 2 passes
- [ ] Expected output: a message like `No new bookmarks for perplexity-computer. Last updated <date>.` — no API call, no new synthesis written
- [ ] Confirm no API call fired by checking that `last_updated` in the frontmatter is unchanged and no new usage tokens were logged

### Group 4: Incremental update simulation

- [ ] Open `~/.ft-bookmarks/md/concepts/perplexity-computer.md` in an editor
- [ ] In the `source_bookmark_ids` frontmatter list, manually delete the two numerically largest IDs (the most recently bookmarked)
- [ ] Save the file
- [ ] Re-run `python scripts/synthesize_topic.py perplexity-computer`
- [ ] Confirm: the script makes an API call (cost > 0, or log shows synthesis running)
- [ ] Confirm: the output file contains a "What's new since last update" section near the top of the body
- [ ] Confirm: the prior body content is preserved — bulk of the synthesis text is not rewritten from scratch
- [ ] Confirm: the new clusters are marked `[NEW]` inline within the synthesis

### Group 5: Full `--all` run

- [ ] Run `python scripts/synthesize_topic.py --all` from the project root
- [ ] All 5 topics produce output files under `~/.ft-bookmarks/md/concepts/`:
  - `perplexity-computer.md`
  - `karpathy-second-brain.md`
  - `local-inference.md`
  - `openclaw.md`
  - `openclaw-security.md`
- [ ] No topic hard-errors (all either updated or correctly skipped with "no new bookmarks")
- [ ] Final summary line shows per-topic status and total cost

Spot-check quality for each topic:
- Citations use the `[@handle](tweet-url)` format and the URLs resolve to real X posts
- Where multiple bookmarks covered the same content, "Also posted by: @handle" lines appear in the cluster
- Language distinguishes hype (demos, announcements) from substance (code, benchmarks, real usage)
- `openclaw-security.md` is filtered to security content — if it contains non-security openclaw posts, the `must_include_any` filter in `topics.yaml` is misconfigured. This is the highest-risk filter check (flagged as Opus review #2).

### Group 6: Slash command wiring

Both commands must be tested from inside Claude Code (not from the terminal).

- [ ] Type `/update-topic perplexity-computer` in Claude Code — the script runs, and Claude Code reports a summary of results (not raw output)
- [ ] Type `/update-topics` in Claude Code — the script runs with `--all`, and Claude Code reports a per-topic summary and total cost

If the slash commands do not appear in autocomplete, verify that `.claude/commands/` exists and the two `.md` files are present. Claude Code auto-discovers command files in that directory.

### Group 7: Security and key hygiene

- [ ] `git log --all -p | grep -i 'sk-ant-'` returns nothing — no API key exists anywhere in git history
- [ ] `git status` after editing `.env` shows no tracked changes — confirms `.gitignore` is correctly excluding it
- [ ] Running any `claude` CLI command from within the project directory does NOT show "switched to API billing" or similar — it continues using subscription auth. This confirms that `ANTHROPIC_API_KEY` set in `.env` is loaded only by the Python script (via `python-dotenv`) and does not bleed into the shell environment that `claude` reads.

---

## Troubleshooting Common Failures

**`uv sync` fails with "No Python 3.11 found"**
Run `uv python install 3.11` and retry.

**`defuddle` not found on PATH**
Run `npm install -g defuddle` and verify `which defuddle` returns a path. The `expand.py` module raises `RuntimeError` at import time if defuddle is missing, so this will surface immediately on first run.

**`ft show` field name mismatch (fields return `None` unexpectedly)**
Run `ft show <id> --json | python3 -m json.tool | head -40` to inspect actual field names. Update `ft_client.py` field references and the §6.1 contract comment in `claude-plan.md` to match what you observe. Downstream callers in `cluster.py` and `prompt.py` use field names from `ft_client.py`'s docstring — update those too.

**Idempotence test fails (API is called again)**
The `new_bookmark_ids()` function in `output.py` returned a non-empty set. Most likely cause: the frontmatter `source_bookmark_ids` field is being parsed as strings but compared against integers (or vice versa). Ensure both sides of the comparison in `new_bookmark_ids()` are `int`.

**`openclaw-security` contains non-security posts**
The `must_include_any` filter runs against `tweet_text + expanded_article_text`. If no article was successfully extracted for a bookmark, only the tweet text is checked. A tweet about `openclaw` legal tools without security keywords would then pass the filter incorrectly. Verify that `expand.py` is being called before the `must_include_any` check (step 8 in the `run_topic` stage sequence requires expansion at step 7, before filtering at step 8).

**Slash command not found in Claude Code**
Verify: `ls /Users/aitestbed/projects/bookmarks/.claude/commands/` shows both `.md` files. If the directory is missing, create it and re-write the command files.

**API call produces malformed synthesis (no "Sources" section)**
The system prompt in `prompt.py` must include explicit instructions to end the output with a "Sources" section listing every cited tweet URL with `@handle`. Re-read the system prompt string to verify those instructions are present verbatim.

---

## Completion Criteria

v1 is done when every checkbox in Groups 1 through 7 passes with no workarounds. Do not mark any group done if you accepted a degraded substitute (e.g., mocked API call, stub synthesis file). The verification must run against the real `ft` local cache, real article extraction, and the real Anthropic API.