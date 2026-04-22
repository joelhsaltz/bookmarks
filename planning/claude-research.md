# Research — Topic Synthesis System

*Research conducted 2026-04-21. Codebase research skipped (greenfield project; relevant `ft` facts already established). Web research covered four operational topics that drive the pipeline's external tool choices.*

---

## Topic 1: `defuddle` CLI (article extraction)

### Install & invocation

`defuddle` and `defuddle-cli` have merged into the main package ([kepano/defuddle](https://github.com/kepano/defuddle)).

```bash
npm install -g defuddle        # or: npx defuddle parse <url>
npx defuddle parse "<url>" --md
```

Flags: `--markdown`/`--md`, `--json`, `--property <name>` (title/description/domain/author/published), `--output <file>`, `--lang <bcp47>`, `--debug`.

**No** `--timeout`, **no** `--user-agent`, **no** headless-browser mode. Defuddle is a pure static-HTML parser — it does not execute JavaScript.

### Failure modes (important for us)

- **No exit-code signal for failure.** Defuddle returns exit 0 even when the page is a paywall, Cloudflare challenge, or JS shell. You **must** gate on output length/content. Practical rule: `< 200 chars of content → treat as failure`.
- **Paywalls (NYT, Bloomberg, WSJ):** returns only the teaser/lede that's in the static HTML.
- **Cloudflare bot pages:** extracted as normal content — you get Cloudflare challenge text. Issue [#249](https://github.com/kepano/defuddle/issues) notes default user-agent is often silently blocked.
- **JS-rendered pages (SPAs, many Substack paid posts):** extracts only the shell.
- **x.com / twitter.com / t.co URLs:** defuddle cannot read these (login walls, rate limits). Issue [#123](https://github.com/kepano/defuddle/issues/123) confirms X Article URLs return only banner images, no text. **Skip these URL patterns before invoking.**

### Site-specific behavior

| Site | Behavior |
|---|---|
| Substack (free) | Static preview usually extracts |
| Substack (paid) | Thin/empty — no reliable error |
| arxiv.org/abs/... | Extracts cleanly |
| arxiv.org/pdf/... | Fails (binary) |
| GitHub README | Works; moderate quality (nav bleeds through) |
| YouTube page | Title/description only, no transcript |
| X / Twitter | Unusable — skip entirely |

### Fallback chain

1. **[r.jina.ai](https://jina.ai/reader/)** — `curl https://r.jina.ai/<url>`. Runs a real headless browser. Free tier ~200 req/day. Zero install, handles JS/SPAs. **Our recommended first fallback when defuddle output is thin.**
2. **[trafilatura](https://github.com/adbar/trafilatura)** (Python, active v2.0.0 in 2024–2025). Returns `None` on failure (not empty string) — proper error signal. Cleanest Python option.
3. **Firecrawl / Crawl4AI** — Playwright-based. For JS-heavy pages. Heavier dependency.
4. **Mercury / @postlight/parser** — older but functional.

**Anti-patterns:** `newspaper3k` (unmaintained), raw `readability.js` CLI (prefer trafilatura which wraps readability-lxml).

### Implications for our plan

- **Add a URL-skip list** before invoking defuddle (match `x.com`, `twitter.com`, `t.co`, `arxiv.org/pdf`, `.pdf`, `.mp4`, `.zip`).
- **Add content-length gating** after extraction — if output < 200 chars of substantive text, mark as "extraction failed" and optionally fall through to r.jina.ai.
- **Add 1–3s inter-request delay** in batch mode (defuddle has no internal rate-limiting).

---

## Topic 2: `yt-dlp` auto-subs / caption extraction

### Recommended invocation (2025/2026)

```bash
yt-dlp \
  --skip-download \
  --write-auto-subs \
  --sub-langs "en" \
  --sub-format "vtt" \
  "<youtube-url>"
```

- `--write-subs` alone = human captions only (rare). Use `--write-auto-subs` for YouTube's auto-generated captions.
- Prefer-human-fall-back-auto: `--write-subs --write-auto-subs --sub-langs "en"`.
- Wider match: `--sub-langs "en.*"` catches `en-US`, `en-GB`.

### No-captions behavior

- **Exit code 0** with warning: `There are no subtitles for the requested languages`. No `.vtt` file written. **Must detect by file existence, not exit code.**
- Pre-check alternative: `yt-dlp --dump-json "URL"` and inspect `automatic_captions` dict keys.

### VTT parsing gotcha: rolling-caption duplication

YouTube auto-sub VTT files have massive line duplication from rolling display. `--convert-subs srt` reduces but does **not eliminate** it (open issue [#1734](https://github.com/yt-dlp/yt-dlp/issues/1734), PR-needed).

**Standard dedup approach** (stdlib-only, from [this gist](https://gist.github.com/glasslion/b2fcad16bc8a9630dbd7a945ab5ebf5e)):

```python
import re

def vtt_to_text(vtt_path):
    with open(vtt_path) as f:
        text = f.read()
    text = re.sub(r'</c>', '', text)
    text = re.sub(r'<c[\w.]*?>', '', text)
    text = re.sub(r'<\d{2}:\d{2}:\d{2}\.\d{3}>', '', text)
    text = re.sub(r'\d{2}:\d{2}:\d{2}\.\d{3} --> .*', '', text)
    lines = [l.strip() for l in text.splitlines()
             if l and not l.startswith(('WEBVTT','Kind:','Language:'))]
    out, prev = [], None
    for line in lines:
        if line != prev:
            out.append(line); prev = line
    return ' '.join(out)
```

Heavier option: `pip install webvtt-py` — still needs adjacent-line dedup.

### YouTube anti-bot (2025+)

- **HTTP 403** when detected as bot. Release 2025.04.30 added captcha-challenge warnings.
- **Cookies from browser** is the primary mitigation:
  ```bash
  yt-dlp --cookies-from-browser chrome --skip-download --write-auto-subs --sub-langs en "<url>"
  ```
  Requires Chrome logged into YouTube on the same machine.
- **HTTP 429** mitigations: `--sleep-interval 2 --max-sleep-interval 5`, stay under ~30–50 caption fetches/hour without cookies.
- **PO Token** not typically required for caption-only (subtitle API is lightweight). Required for format/video downloads.

### Access restrictions

| Video type | Without cookies | With cookies |
|---|---|---|
| Public | ✓ | ✓ |
| Unlisted (URL known) | ✓ | ✓ |
| Age-restricted (post Oct 2024) | `Sign in to confirm your age` (exit 1) | ✓ |
| Member-only | ✗ | Requires channel-member account |
| Private | ✗ | Requires owner account |

Exit code 1 with `ERROR:` prefix on stderr for most auth failures.

### Non-YouTube platforms

- **Vimeo:** supported, but Cloudflare 403s are common in 2025 ([issue #12198](https://github.com/yt-dlp/yt-dlp/issues/12198)). Spotty.
- **Loom:** fixed in 2025.12.08 release. Caption extraction works when captions exist.
- **LinkedIn video:** not reliable (auth-walled).
- **X/Twitter native video:** extractor exists but caption extraction is **not supported** — Twitter embeds don't expose captions via yt-dlp.

### Install (macOS 2026)

```bash
pip install "yt-dlp[default]"     # recommended for Python projects
# or
brew install yt-dlp                # simpler, slightly behind latest
# or
curl -L https://github.com/yt-dlp/yt-dlp/releases/latest/download/yt-dlp -o /usr/local/bin/yt-dlp && chmod a+rx /usr/local/bin/yt-dlp
```

For our pipeline, `pip install "yt-dlp[default]"` in a local venv is cleanest — stays pinned with the rest of the project.

### Implications for our plan

- **Detect missing captions via file existence**, not exit code.
- **Pre-check via `--dump-json`** may be cheaper than always attempting download + detecting missing file.
- **VTT dedup is mandatory** — ship the stdlib regex function above.
- **Add `--cookies-from-browser chrome` support** as an optional config — without it, batch runs over many videos will hit 403s.
- **Skip LinkedIn/X-native video** entirely for transcript purposes in v1; `mediaObjects[].videoVariants[]` URLs for X-native already provide the MP4 for eventual Whisper pass.

---

## Topic 3: Near-duplicate clustering for tweet-length text

### Word bigrams/trigrams beat character 5-grams for this use case

- Character n-grams (n=3–5) target spelling-variation tolerance. Overkill/noisy for standard English tweets.
- Word-level **bigrams or trigrams** capture "same take, different wording" well at 280-char length.
- Academic consensus ([Manning et al.](https://users.cs.utah.edu/~jeffp/teaching/cs5140-S15/cs5140/L4-Jaccard+nGram.pdf)): character 5-grams for document-length text, word 2–3-grams for short text.

**Recommendation:** Change the spec from "5-gram Jaccard" to **word bigram Jaccard** (clarify n-gram type; drop n to 2).

### Plain pairwise Jaccard is correct at our scale; skip MinHash

- 20–50 posts/topic → ~1,225 pairwise comparisons. Sub-millisecond in Python.
- MinHash approximation error (±2–5%) and extra install cost (`datasketch`) for zero benefit until ~10k items.
- Keep MinHash in reserve for a future "dedup across all 534 bookmarks at once" pass if ever needed.

### Threshold guidance

| Threshold | Behavior |
|---|---|
| 0.5 | Too permissive — merges genuinely different posts |
| **0.65–0.70** | Sweet spot for "same core claim, different wording" |
| 0.8–0.85 | Near-verbatim only — misses paraphrases |

Our plan of **0.7** is appropriate; 0.65 may be slightly more inclusive for syntheses.

### Jaccard is semantic-blind — the main limitation

"The Fed raised rates" vs "Interest rates just went up" scores near 0 on Jaccard. For our hype-filter use case this is **acceptable** — we want to dedup copy-paste and rewording, not semantic equivalents (those are legitimately different takes worth keeping).

### Embeddings (optional Phase 2)

If we want to catch semantic dupes later:
- `sentence-transformers/all-MiniLM-L6-v2` — 384-dim, ~1ms/sentence CPU, cosine threshold **0.85–0.90**.
- Cost: `pip install sentence-transformers` pulls PyTorch (~500MB).
- Hybrid strategy: Jaccard first; run embeddings only on ambiguous-zone pairs (0.3–0.65) to avoid always loading the model.

### High-ROI non-text heuristic: URL normalization

Normalize URLs before comparing `links[0]` for cluster-by-link: strip UTM params, trailing slashes, AMP/mobile prefixes, tracking IDs. Cheap, high-precision signal for "same article posted by multiple people."

### Implications for our plan

- **Update algorithm spec:** word bigram Jaccard (n=2), threshold 0.7.
- **Add URL normalization** as a separate clustering signal (combine with text dedup).
- **Keep embedding-based dedup out of v1**, document as Phase 2.

---

## Topic 4: `claude -p` non-interactive — **critical findings that change the plan**

### Three open bugs that affect us

All three are **closed as "not planned"** by Anthropic — no fix coming.

1. **[Issue #7263](https://github.com/anthropics/claude-code/issues/7263): Empty output for large stdin.** `claude -p` returns empty result for stdin ~7000+ chars. **Exit code 0**, no error signal. This directly hits our synthesis use case (prompt = tweet text + expanded articles + transcripts could easily exceed 7k chars).
2. **[Issue #9026](https://github.com/anthropics/claude-code/issues/9026): Hangs without TTY.** `claude -p` hangs indefinitely when invoked from Python `subprocess`, Java `ProcessBuilder`, CI daemons — anywhere without a TTY. Workaround on macOS: wrap with `script -q /dev/null claude -p ...`.
3. **[Issue #12312](https://github.com/anthropics/claude-code/issues/12312): CLI-side prompt-size limit.** `Prompt is too long` error fires at **~524k chars / ~120k tokens**, far below the model's 200k window. Hardcoded in the CLI, no flag to override.

### Recommendation: use the Anthropic Python SDK instead of `claude -p`

The CLI is designed for interactive use. For an automated batch synthesis script, the Python SDK:
- Has no TTY / stdin bugs
- Gives explicit prompt-cache control (set cache breakpoints at cluster boundaries — huge cost win)
- Gives explicit retry / timeout control
- Lets us stream and measure token usage per call
- Uses `ANTHROPIC_API_KEY` which the user already has (auth already in `gh auth` context — separate API key needed; check with user)

**Install:** `pip install anthropic` (~5MB, no native deps).

Minimal SDK usage for our synthesis call:

```python
from anthropic import Anthropic

client = Anthropic()   # picks up ANTHROPIC_API_KEY
response = client.messages.create(
    model="claude-sonnet-4-6",   # or opus for deeper synthesis
    max_tokens=4096,
    system="You are a synthesis engine. Output clean markdown. No tool calls.",
    messages=[{"role": "user", "content": prompt}],
)
text = response.content[0].text
```

### If we insist on the CLI anyway

Minimum viable invocation for a Python batch script:
```bash
script -q /dev/null claude --bare -p "" \
  --tools "" \
  --no-session-persistence \
  --output-format json \
  --system-prompt "..." \
  --model sonnet \
  --max-budget-usd 0.50
  < prompt_file.txt
```

- `--bare` skips hooks/skills/plugins/MCP/CLAUDE.md auto-discovery.
- `--tools ""` disables all tool calls — pure text-in-text-out.
- `--no-session-persistence` avoids writing session files (each synthesis is independent).
- `--output-format json` → `jq -r '.result'` for clean extraction.
- `--exclude-dynamic-system-prompt-sections` improves prompt-cache hit rate across runs.
- `--max-budget-usd 0.50` halts runaway spend per invocation.

**Still subject to the three bugs above.** Not recommended.

### Auto-retry behavior (CLI and SDK both)

Claude Code retries up to **10 times** with exponential backoff for 500/529, timeouts, 429 throttles, dropped connections. `CLAUDE_CODE_MAX_RETRIES` env var controls this. When an error surfaces, retries are already exhausted. No manual backoff needed in our script.

### Context / cost controls we can use

| Control | CLI | SDK |
|---|---|---|
| Max output tokens | `CLAUDE_CODE_MAX_OUTPUT_TOKENS` env var | `max_tokens=` param |
| Prompt cache | Automatic (no explicit control) | Explicit cache_control breakpoints |
| Budget limit | `--max-budget-usd` | Client-side counting |
| Fallback model | `--fallback-model sonnet` | Catch exception, retry with different model |

### Implications for our plan

- **Switch the synthesis call from `claude -p` to the Anthropic Python SDK.** This is the single biggest plan change from research.
- **Add `anthropic` to Python deps.** Confirm user has `ANTHROPIC_API_KEY` set.
- **Use cache_control at cluster boundaries** — prior synthesis + first N clusters remain stable across update runs, giving us cache hits on incremental updates.
- **Cap `max_tokens=4096`** per synthesis call as default; can tune per topic.
- **Prompt-budget discipline:** 120k-token CLI limit is no longer our concern with the SDK. SDK hits the real 200k model window. Still plan for 60–80k input token ceiling per synthesis to keep costs reasonable.

---

## Consolidated change list for the plan

The following updates are needed to `claude-plan.md` based on research:

1. **URL skip-list before defuddle** — match `x.com`, `twitter.com`, `t.co`, `arxiv.org/pdf`, binary-extension URLs. Drop from expansion set.
2. **Fallback chain for defuddle** — r.jina.ai first fallback, trafilatura second. Gate on `< 200 chars` output.
3. **yt-dlp VTT handling** — ship stdlib dedup regex. Detect missing captions by file existence, not exit code. Add optional `--cookies-from-browser` config.
4. **Dedup algorithm update** — word bigram Jaccard, threshold 0.7 (not character 5-gram). Add URL normalization as second clustering signal.
5. **Switch from `claude -p` CLI to Anthropic Python SDK** for the synthesis call. Add `anthropic` pip dep. Require `ANTHROPIC_API_KEY`.
6. **Use prompt caching** at stable boundaries (prior synthesis + early clusters) for cheap incremental updates.
7. **Per-call caps** — `max_tokens=4096`, soft input ceiling ~60k tokens.

---

*Sources cited inline above.*
