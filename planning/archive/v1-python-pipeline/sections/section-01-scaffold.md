Now I have all the context needed. Let me generate the section content for `section-01-scaffold`.

# Section 01: Scaffold

## Overview

This is the foundation section. It must be completed before any other section can begin. It establishes the Python project structure, installs dependencies, creates the configuration layer (`config.py` + `topics.yaml`), and verifies the package is importable.

**Depends on:** Nothing  
**Blocks:** All other sections (section-02, section-03, section-04, section-05)

---

## Files to Create / Modify

| Path | Action |
|---|---|
| `/Users/aitestbed/projects/bookmarks/pyproject.toml` | Create |
| `/Users/aitestbed/projects/bookmarks/.python-version` | Create |
| `/Users/aitestbed/projects/bookmarks/.env.example` | Create |
| `/Users/aitestbed/projects/bookmarks/.gitignore` | Modify (append) |
| `/Users/aitestbed/projects/bookmarks/topics.yaml` | Create |
| `/Users/aitestbed/projects/bookmarks/scripts/synthesize_topic.py` | Create |
| `/Users/aitestbed/projects/bookmarks/src/bookmarks_synth/__init__.py` | Create |
| `/Users/aitestbed/projects/bookmarks/src/bookmarks_synth/config.py` | Create |
| `/Users/aitestbed/projects/bookmarks/src/bookmarks_synth/ft_client.py` | Create (empty stub) |
| `/Users/aitestbed/projects/bookmarks/src/bookmarks_synth/cluster.py` | Create (empty stub) |
| `/Users/aitestbed/projects/bookmarks/src/bookmarks_synth/expand.py` | Create (empty stub) |
| `/Users/aitestbed/projects/bookmarks/src/bookmarks_synth/prompt.py` | Create (empty stub) |
| `/Users/aitestbed/projects/bookmarks/src/bookmarks_synth/synth.py` | Create (empty stub) |
| `/Users/aitestbed/projects/bookmarks/src/bookmarks_synth/output.py` | Create (empty stub) |
| `/Users/aitestbed/projects/bookmarks/src/bookmarks_synth/cli.py` | Create (empty stub) |
| `/Users/aitestbed/projects/bookmarks/CLAUDE.md` | Modify (append section) |

---

## Verification Checklist (for this section)

Before declaring this section done, confirm all of the following:

- [ ] `uv sync` completes cleanly with no errors
- [ ] `python -c "import anthropic, dotenv, yaml, requests"` passes without ImportError
- [ ] `python -c "from bookmarks_synth.config import load_topics; from pathlib import Path; ts = load_topics(Path('topics.yaml')); assert len(ts) == 5, ts"` prints nothing (returns 5 topics)
- [ ] `git ls-files` does NOT include `.env`
- [ ] `echo $ANTHROPIC_API_KEY` in a fresh shell returns empty

---

## Implementation Details

### 1. `pyproject.toml`

Create at project root. Keep minimal — no ruff, no pytest configs.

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

After creating this file, run `uv sync` from the project root. The virtualenv will be created at `.venv/`.

### 2. `.python-version`

Single line:

```
3.11
```

### 3. `.env.example`

```
ANTHROPIC_API_KEY=your-key-here
```

**Important:** Do NOT use `sk-ant-` as a placeholder — that prefix triggers secret scanners (GitGuardian etc.) even in example files. Use `your-key-here` exactly.

The implementer must NOT write the actual `.env` file — it is gitignored AND blocked from Claude's write tools by a global hook. Document for the user that they should copy `.env.example` to `.env` and fill in their key.

### 4. `.gitignore` (append)

Add these two lines to the existing `.gitignore`:

```
.env
.venv/
```

The existing `.gitignore` already includes `.DS_Store`, `.claude/settings.local.json`, `.claude/sessions/`, `__pycache__/`, `*.pyc` — do not duplicate those.

### 5. `topics.yaml`

Five topic definitions. The field schema is:

```yaml
topics:
  - slug: <str>                    # unique identifier, used as filename
    title: <str>                   # human-readable title
    goal: <str>                    # one-line emphasis description
    queries: [<str>, ...]          # ft search queries (union'd)
    filter_categories: [<str>]?    # optional: restrict to ft categories
    filter_domains: [<str>]?       # optional: restrict to ft domains
    must_include_any: [<str>]?     # optional: at least one must appear in combined text
    must_exclude: [<str>]?         # optional: any match drops the bookmark
    max_bookmarks: <int>           # 5..100, default 30
```

The five topic slugs to include are: `perplexity-computer`, `karpathy-second-brain`, `openclaw`, `openclaw-security`, and one additional topic (the spec references five but does not name all of them explicitly — use sensible defaults for any unspecified topics; slugs must be unique). Verify the actual topic definitions with the user or in `claude-spec.md` if available.

The `openclaw-security` topic in particular should have `must_include_any` set to security-relevant keywords (e.g., `["security", "vulnerability", "exploit", "CVE", "breach", "auth", "privacy"]`), because this topic's keywords appear mainly in linked article content rather than tweet text — this is why link expansion runs before filtering in the pipeline.

### 6. `scripts/synthesize_topic.py`

Four-line wrapper:

```python
from bookmarks_synth.cli import main
import sys

if __name__ == "__main__":
    sys.exit(main())
```

### 7. `src/bookmarks_synth/__init__.py`

Empty file (package marker). No content needed.

### 8. `src/bookmarks_synth/config.py` — full implementation required

This module must be fully implemented in this section because the verification step requires `load_topics()` to return 5 valid topics.

#### Data types

```python
from dataclasses import dataclass, field
from pathlib import Path
from typing import Any
import yaml


class ConfigError(Exception):
    """Raised for invalid topics.yaml content."""


class TopicNotFound(Exception):
    """Raised when a requested slug doesn't exist."""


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
```

#### `load_topics(path: Path) -> list[TopicConfig]`

Parse and validate `topics.yaml`. Raises `ConfigError` on:
- Duplicate slugs
- Empty `queries` list for any topic
- `max_bookmarks` outside `[5, 100]`

Apply defaults for optional fields (empty lists, `max_bookmarks=30`).

Stub signature:

```python
def load_topics(path: Path) -> list[TopicConfig]:
    """Parse and validate topics.yaml.

    Raises ConfigError on: duplicate slugs, empty queries list,
    max_bookmarks outside [5, 100].
    """
```

#### `find_topic(topics: list[TopicConfig], slug: str) -> TopicConfig`

Lookup by slug. Raises `TopicNotFound` with a message listing available slugs when the requested slug is not found.

```python
def find_topic(topics: list[TopicConfig], slug: str) -> TopicConfig:
    """Lookup by slug. Raises TopicNotFound with available slugs listed."""
```

### 9. Module stubs for all other `src/bookmarks_synth/` files

Create each of the following files with a docstring and placeholder `pass` (or `...`) bodies. These are implemented in later sections. The stubs are needed so the package is importable and `uv sync` doesn't fail on missing modules.

**`ft_client.py`** — stub the four public functions and the `FTError` exception class.

**`cluster.py`** — stub `Cluster` dataclass, `normalize_url`, `cluster_bookmarks`.

**`expand.py`** — stub `LinkExtraction` dataclass, `ensure_cache_dir`, `should_skip_url`, `extract_link`. Note: `DEFUDDLE_PATH = shutil.which("defuddle")` should NOT raise at import time in the stub — defer the runtime check to the actual implementation in section-03.

**`output.py`** — stub `PriorSynthesis` dataclass (fields: `body: str`, `source_bookmark_ids: set[int]`, `last_updated: datetime`; do NOT include an `expanded_links` field — it was explicitly removed in plan review #18), `MalformedSynthesis` exception, `ensure_output_dir`, `read_prior`, `write_synthesis`, `new_bookmark_ids`.

**`prompt.py`** — stub `PromptParts` dataclass (fields: `system: str`, `user_message: str`), `build_prompt`.

**`synth.py`** — stub `SynthResult` dataclass (fields: `text: str`, `input_tokens: int`, `output_tokens: int`, `cost_usd: float`), pricing constant placeholders, `synthesize`.

**`cli.py`** — stub `RunReport` dataclass, `load_env`, `run_topic`, `main`.

### 10. `CLAUDE.md` (append)

Append the following section to the bottom of the existing `CLAUDE.md`:

```markdown
## Synthesis pipeline

The `scripts/synthesize_topic.py` pipeline produces topic-scoped syntheses of X bookmarks at `~/.ft-bookmarks/md/concepts/<slug>.md`. Config: `topics.yaml`. See `planning/claude-plan.md` for architecture.

Invocation:
- `/update-topic <slug>` — update one topic
- `/update-topics` — update all topics with new matches
- `python scripts/synthesize_topic.py --list` — list topics and status

ANTHROPIC_API_KEY lives in `.env` (gitignored). Never set it in the shell environment — the Python script loads it via `python-dotenv` at runtime so that Claude Code and other API-aware tools keep using subscription auth when not running the pipeline.
```

---

## Pre-implementation Notes

- Run `uv sync` immediately after creating `pyproject.toml` to confirm all four packages resolve cleanly.
- The `src/` layout means `uv run python scripts/synthesize_topic.py` will find `bookmarks_synth` on the Python path automatically — no `PYTHONPATH` hacks needed.
- Do not attempt to write `.env` directly. The global Claude hook blocks writes to `.env*` files. Only write `.env.example`.
- `topics.yaml` is the only file in this section that requires real domain knowledge about the user's bookmark collection. If the five topic names/queries are not confirmed from the spec, flag this for the user before finishing the section.