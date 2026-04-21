# Personal Knowledge Distillation System — Approaches from X Bookmarks

*Generated 2026-04-15 from 494 synced X bookmarks via fieldtheory*

---

## 1. Karpathy's LLM Wiki (the original pattern)

**Source:** [@karpathy's viral post](https://x.com/karpathy/status/2039805659525644595) (101K bookmarks, 56K likes)

The core idea: instead of using LLMs to write code, use them to **build and maintain personal knowledge bases** on research topics. The LLM reads sources (papers, repos, notes), synthesizes them into structured wiki pages, and keeps updating them as you feed it more material. It outputs **Obsidian-compatible markdown** so you get a browsable, interlinked vault.

**Key extensions in your bookmarks:**
- **LLM Wiki v2** ([@heynavtoor](https://x.com/heynavtoor/status/2043321909971202403)) — adds memory lifecycle, confidence scoring, knowledge graphs, forgetting curves, and automated hooks
- **NickSpisak's one-command install** ([@coreyganim](https://x.com/coreyganim/status/2043777491886846275)) — `npx skills add` makes it work with Claude Code, Codex, Cursor, or Gemini CLI
- **Hermes Agent integration** ([@Teknium](https://x.com/Teknium/status/2041370915012071577)) — Nous Research built LLM Wiki as a built-in skill in their agent, auto-generates research vaults from the web

---

## 2. Claude + Obsidian (the "AI second brain")

**Multiple posts, heavily bookmarked.** This is the most practical/ready-to-use approach.

**Core setup:** Claude Code reads/writes directly to an Obsidian vault. The AI handles organizing, cross-referencing, and maintaining notes autonomously.

**Key implementations:**
- **claude-obsidian** ([@charliejhills](https://x.com/charliejhills/status/2043582345211785445)) — free, open-source. Zero manual filing. Auto-organizes, cross-references, builds a compounding wiki
- **Obsidian CLI** ([@Atenov_D](https://x.com/Atenov_D/status/2033253722512556521)) — enable Settings > General > Command line, then any AI agent can manipulate your vault
- **obsidian-skills** ([@GithubProjects](https://x.com/GithubProjects/status/2033220367343652968)) — teaches AI to write valid Obsidian markdown, generate Bases databases, create JSON Canvas diagrams
- **Obsidian MCP server** ([@jimprosser](https://x.com/jimprosser/status/2034039838446600658)) — tunnels your vault to Claude/ChatGPT from anywhere (phone, browser) without cloud storage
- **Greg Isenberg's 1-min setup** ([@gregisenberg](https://x.com/gregisenberg/status/2033541383504478226)) — the simplest on-ramp

**Best practices** from [@yb_effect](https://x.com/yb_effect/status/2043704637044211771):
1. Build a **daily commonplace practice** — feed the system consistently
2. The more you put in, the more compounding value you get out
3. Don't just dump — interact with what's in the vault

---

## 3. Self-improving / auto-research systems

**Source:** Karpathy's **autoresearch** ([@karpathy](https://x.com/karpathy/status/2030371219518931079) — 39K bookmarks)

Different from the wiki — this is about **automated experimentation**. You write a `program.md` describing your research direction, and the LLM iterates on code/experiments autonomously, hill-climbing on a metric.

**Results from your bookmarks:**
- Karpathy ran it for 2 days, found ~20 improvements to a language model, all additive ([post](https://x.com/karpathy/status/2031135152349524125))
- [@aakashgupta](https://x.com/aakashgupta/status/2034833389941837920) pointed it at a Claude Code skill: **41% → 92% accuracy in 4 rounds while sleeping**
- **AutoResearchClaw** ([@HuaxiuYaoML](https://x.com/HuaxiuYaoML/status/2033038170653405308)) — automates the entire pipeline: one message in, full conference paper out
- **Meta Harnesses** ([@deedydas](https://x.com/deedydas/status/2041189706910875869)) — autoresearch on steroids, long-running agents hill-climbing on verifiable tasks

---

## 4. Compounding CLAUDE.md / self-evolving config

**Source:** [@PawelHuryn](https://x.com/PawelHuryn/status/2037775847428383093)

The lightest approach — no Obsidian needed. Your `CLAUDE.md` itself becomes the knowledge base:
- Claude reviews what it learned before each task
- Extracts new insights after each task
- Hypotheses get tested → confirmed ones become rules → rules that break get demoted
- The config **compounds over time** into a personalized knowledge system

---

## Recommendation

Based on what's bookmarked most heavily, the **sweet spot** seems to be **Approach 2 (Claude + Obsidian)** as the foundation, enhanced with **Approach 1 (LLM Wiki)** for structured research topics.

| Approach | Effort | Payoff | Best for |
|----------|--------|--------|----------|
| LLM Wiki | Low (one command install) | Research topics get auto-organized | Deep dives on specific subjects |
| Claude + Obsidian | Medium (vault setup + skills) | Everything you learn compounds | Daily knowledge management |
| Autoresearch | High (needs GPU + metrics) | Automated experimentation | ML/code optimization |
| Compounding CLAUDE.md | Lowest | Self-improving AI config | Already partially in place |

---

## Next Steps

- [ ] Decide which approach(es) to pursue
- [ ] Set up chosen system
- [ ] Test with initial content
