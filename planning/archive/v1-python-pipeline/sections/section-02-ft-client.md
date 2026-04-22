# section-02-ft-client

## Overview

This section implements `src/bookmarks_synth/ft_client.py` — a thin Python subprocess wrapper around the `ft` (fieldtheory) CLI that provides the bookmark data access layer for the synthesis pipeline.

**Dependency:** Requires section-01-scaffold to be complete (project scaffold, `pyproject.toml`, `src/bookmarks_synth/` package skeleton, `uv sync` passing).

**Blocks:** section-04-synthesis-and-cli (which orchestrates all pipeline stages).

**Parallel with:** section-03-pipeline-stages (cluster, expand, output, prompt modules — all independent of this module).

---

## Blocking Pre-Implementation Check

**Do this FIRST before writing any code.** Run the following against the real 534-bookmark local cache:

```
ft show <any-id> --json | jq keys
```

Confirm the output contains ALL of these exact field names:

- `id`
- `authorHandle`
- `text`
- `postedAt`
- `bookmarkedAt`
- `likeCount`
- `repostCount`
- `conversationId`
- `links`
- `mediaObjects`

Also verify the structure of `mediaObjects` for a bookmark that has a video attached:

```
ft show <id-with-video> --json | jq '.mediaObjects[0] | keys'
```

Expected sub-fields: `type`, `url`, `videoVariants`.

**If any field name differs from the list above (e.g., snake_case instead of camelCase, or a missing field), STOP and update the field-name contract in this section AND any downstream code before proceeding.** Do not silently accept `None` returns from dict lookups — that will cause the cluster and prompt modules to fail silently later.

Also verify the `ft` binary location:

```
shutil.which("fieldtheory")  # should return /opt/homebrew/bin/fieldtheory
```

---

## File to Create

**`/Users/aitestbed/projects/bookmarks/src/bookmarks_synth/ft_client.py`**

---

## Implementation Details

### Custom exception

Define a single custom exception at the top of the module:

```python
class FTError(Exception):
    """Raised when the ft CLI exits with a non-zero code.
    
    Attaches both stdout and stderr from the failed invocation so the
    caller can surface useful diagnostic information.
    """
```

### Function signatures and docstrings

```python
def ft_sync() -> None:
    """Run `ft sync` to pull latest bookmarks into the local cache.
    
    Raises FTError on non-zero exit. No return value.
    No retries — ft is local and deterministic; failures are user-actionable.
    """

def ft_search(query: str) -> list[int]:
    """Run `ft search --json <query>` and return a list of bookmark IDs.
    
    The --json flag returns newline-delimited JSON or an array; parse and
    extract integer IDs. Returns an empty list if no results.
    Raises FTError on non-zero exit.
    """

def ft_list(
    category: str | None = None,
    domain: str | None = None,
    author: str | None = None,
) -> list[int]:
    """Run `ft list --json` with optional filter flags and return bookmark IDs.
    
    Pass --category, --domain, --author as available based on non-None args.
    Returns an empty list if no results.
    Raises FTError on non-zero exit.
    
    WARNING: Calling ft_list() with no arguments returns the full 534-bookmark
    universe. Callers in cli.py must skip ft_list calls entirely when no
    filter_categories/filter_domains are configured (see Query/filter composition
    below).
    """

def ft_show(bookmark_id: int) -> dict:
    """Run `ft show --json <id>` and return the full record dict.
    
    The returned dict has these fields (verified against real cache):
      id, authorHandle, text, postedAt, bookmarkedAt, likeCount,
      repostCount, conversationId, links, mediaObjects
    
    Raises FTError on non-zero exit.
    Raises ValueError if output is not valid JSON.
    """
```

### Subprocess pattern

All four functions follow the same subprocess invocation pattern. Use `subprocess.run()` with `capture_output=True` and `text=True`. Check `returncode != 0` and raise `FTError` with the full stdout + stderr attached to the exception message.

Example pattern (do not copy verbatim — adapt per function):

```python
import subprocess

result = subprocess.run(
    ["fieldtheory", "show", "--json", str(bookmark_id)],
    capture_output=True,
    text=True,
)
if result.returncode != 0:
    raise FTError(
        f"ft show {bookmark_id} failed (exit {result.returncode}):\n"
        f"stdout: {result.stdout}\nstderr: {result.stderr}"
    )
```

Use `"fieldtheory"` (the full binary name) rather than `"ft"` — the full name is the installed binary at `/opt/homebrew/bin/fieldtheory`. Verify this during the pre-implementation check above.

### JSON parsing

For `ft_search` and `ft_list`, the `--json` output format needs to be verified against real output during the pre-implementation check. It may be:
- A JSON array: `[1234, 5678, ...]`
- Newline-delimited JSON objects, each with an `id` field
- A JSON array of objects with an `id` field

Parse defensively. After verifying the actual output shape, extract integer IDs into a `list[int]`.

For `ft_show`, parse the full JSON object with `json.loads(result.stdout)` and return it directly as a dict.

### No parallelism

Do NOT parallelize `ft_show` calls. The module is intentionally sequential. `ft` hits a local SQLite database; sequential calls for 20–50 records is fast enough. If concurrency is ever needed, that is a Phase 2 change.

---

## Query/Filter Composition (for `cli.py` reference)

This module's functions return ID sets that `cli.py` combines as follows:

```python
# Gather from search queries (union)
candidates = set()
for q in topic.queries:
    candidates |= set(ft_search(q))

# Intersect with allow-set from filters (only if filters are configured)
if topic.filter_categories or topic.filter_domains:
    allowed = set()
    for c in topic.filter_categories:
        allowed |= set(ft_list(category=c))
    for d in topic.filter_domains:
        allowed |= set(ft_list(domain=d))
    candidates = candidates & allowed
```

**Never call `ft_list()` with no arguments** — it returns the full 534-bookmark universe. The guard `if topic.filter_categories or topic.filter_domains` is critical.

---

## E2E Verification Steps

After implementing, verify each function against the real local cache:

1. **`ft_sync()`** — call it and confirm no exception is raised. Check `ft status` before and after.

2. **`ft_search(query)`** — call with a known query that returns results (e.g., `ft_search("perplexity")`). Confirm the return value is a non-empty `list[int]`.

3. **`ft_list(category=...)`** — call with a known category slug. Confirm non-empty `list[int]`.

4. **`ft_show(id)`** — call with a known bookmark ID from the search results above. Confirm:
   - Return type is `dict`
   - All expected fields are present: `id`, `authorHandle`, `text`, `postedAt`, `bookmarkedAt`, `likeCount`, `repostCount`, `conversationId`, `links`, `mediaObjects`
   - `links` is a list (may be empty)
   - `mediaObjects` is a list (may be empty)

5. **Error path** — call `ft_show(-999999)` (non-existent ID) and confirm `FTError` is raised.

Run these checks interactively from a Python REPL:

```
cd /Users/aitestbed/projects/bookmarks
uv run python
>>> from src.bookmarks_synth.ft_client import ft_search, ft_show, ft_list, ft_sync, FTError
>>> ids = ft_search("perplexity")
>>> print(ids[:5])
>>> record = ft_show(ids[0])
>>> print(list(record.keys()))
```

---

## Phase 2 Unit Test Stubs (do not write for v1)

These are documented here for future reference only. Do not implement for v1.

From `tests/test_ft_client.py` (mocked subprocess):

- `ft_sync` raises `FTError` on non-zero subprocess exit
- `ft_search` parses JSON output to `list[int]`
- `ft_show` returns full record dict
- `ft_list` includes category/domain args correctly in the subprocess call

---

## Notes

- The `ft` CLI is installed as `fieldtheory` at `/opt/homebrew/bin/fieldtheory`. Use the full binary name in subprocess calls.
- No retries. `ft` is local and deterministic. A non-zero exit means something is genuinely wrong and should surface to the user.
- Do not add `timeout=` to subprocess calls for `ft_sync` — sync duration is unpredictable and user-controlled. For `ft_show`, `ft_search`, and `ft_list` (read-only local SQLite), a 30-second timeout is reasonable but not required for v1.
- The `mediaObjects[i].videoVariants` field is needed by the prompt module to list video URLs. Verify it exists during the pre-implementation check.