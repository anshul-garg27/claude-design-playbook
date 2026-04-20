# Claude Design Playbook

> Reproduce Claude-Design-level UI output from prompts — using Claude Code, open-source skills, and a screenshot-critique loop.

This repo is the full research + practical playbook for building distinctive frontend interfaces with Claude Opus 4.7 via CLI, matching the quality of Anthropic's Claude Design product at ~5% of the compute cost.

## What's inside

### The playbook (start here)
- **[DESIGN-PLAYBOOK.md](./DESIGN-PLAYBOOK.md)** — the practical how-to. Pipeline, brief template, design tokens, critique checklist, common bugs + fixes.

### The research (why it works)
- **[CLAUDE-DESIGN-FINAL-ADDENDUM.md](./CLAUDE-DESIGN-FINAL-ADDENDUM.md)** — the definitive deep dive. Three-agent harness, 4-dim rubric, model routing, runtime architecture, pricing, failure modes. Read this one.
- **[CLAUDE-DESIGN-ULTRA-DEEP.md](./CLAUDE-DESIGN-ULTRA-DEEP.md)** — v2 of the research, superseded by FINAL-ADDENDUM but more detailed on some sections.
- **[CLAUDE-DESIGN-DEEP-DIVE.md](./CLAUDE-DESIGN-DEEP-DIVE.md)** — v1. Historical reference.
- **[RESEARCH-PAPERS-INDEX.md](./RESEARCH-PAPERS-INDEX.md)** — every primary source: Anthropic engineering blogs, arXiv papers, system cards, third-party analyses.

### The briefs (copy-paste templates)
- **[briefs.md](./briefs.md)** — 4 detailed design briefs (The Night Issue, Helios Type Archive, Ares-VII Water Ops, The Permanent Record). Copy and hand to Claude Code to watch the pipeline in action.

### The demos (proof the pipeline works)
- **[claude-design-demo.html](./claude-design-demo.html)** — Ember, an editorial-warm SaaS landing page
- **[brief1-night-issue.html](./brief1-night-issue.html)** — nocturnal art magazine, indigo + gold
- **[brief2-helios.html](./brief2-helios.html)** — 1967 Swiss type specimen catalogue, red/black/cream
- **[brief3-ares.html](./brief3-ares.html)** — Mars colony mission-control dashboard, amber-on-black
- **[brief4-record.html](./brief4-record.html)** — once-a-day journal, parchment + typewriter

### The showcase (everything put together)
- **[showcase/atlas.html](./showcase/atlas.html)** — *The Atlas of Abandoned Words*, a digital publication cataloguing English words fallen out of use. Typography-first, gold-leaf display, editorial magazine layout with specimen cards, lexical index, field note, submit form.
- **[showcase/clock.html](./showcase/clock.html)** — *A Clock for Things That Cannot Be Timed*, an interactive horological instrument. Live SVG clock face with 12 phenomena bound to the 12 hours, hands that move in real time, palette that shifts with actual time-of-day (dawn/day/dusk/night), live astronomical data (sunrise, sunset, moon phase, civil twilight). Hover any numeral to read its hour's fragment.

### The iteration trail (the loop in action)
- `screenshots/iter1-hero.png` → `iter4-full.png` — the Ember demo's nav + reveal bugs found and fixed across 4 iterations
- `screenshots/b1-v1.png` through `b4-v2.png` — desktop + mobile screenshots of all 4 briefs

## 60-second quickstart

```bash
# 1. Clone
git clone https://github.com/anshul-garg27/claude-design-playbook.git
cd claude-design-playbook

# 2. Open a demo in your browser
open claude-design-demo.html

# 3. In a new project, copy the playbook
cp DESIGN-PLAYBOOK.md /path/to/your/project/
cp CLAUDE-DESIGN-FINAL-ADDENDUM.md /path/to/your/project/

# 4. In your project's CLAUDE.md, add:
#    @DESIGN-PLAYBOOK.md
#    @CLAUDE-DESIGN-FINAL-ADDENDUM.md

# 5. Start a Claude Code session, give it a detailed brief, watch the loop run.
```

## The core insight

Claude Design's quality advantage breaks down as:

| Component | Replicable via CLI | Notes |
|---|---|---|
| Generator-Evaluator loop | ✅ Fully | Claude Code + Playwright MCP |
| 4-dim grading rubric | ✅ Fully | In the playbook |
| `frontend-design` skill | ✅ Fully | Open-source at [anthropics/skills](https://github.com/anthropics/skills) |
| Sprint contracts | ✅ Fully | Markdown briefs before code |
| Design-system tokens | ✅ 80% | `tokens.css` + `CLAUDE.md` |
| Built-in screenshot loop | ✅ Fully | Claude Code Desktop `autoVerify` is on by default |
| Trained-in design taste | ❌ | Baked into Opus 4.7 weights |

You can reach ~85% of Claude Design's quality with 0% of Anthropic's training compute — if you run the loop.

## Primary sources

- [Harness design for long-running application development — Anthropic](https://www.anthropic.com/engineering/harness-design-long-running-apps)
- [How we built our multi-agent research system — Anthropic](https://www.anthropic.com/engineering/multi-agent-research-system)
- [Demystifying evals for AI agents — Anthropic](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
- [Constitutional AI paper — arXiv:2212.08073](https://arxiv.org/abs/2212.08073)
- [Frontend Design skill — GitHub](https://github.com/anthropics/skills/blob/main/skills/frontend-design/SKILL.md)
- Full index: [RESEARCH-PAPERS-INDEX.md](./RESEARCH-PAPERS-INDEX.md)

## Licence

MIT. All research synthesis is mine; links and quoted material belong to their original authors (primarily Anthropic).

## Credits

Built through a conversational research session with Claude Opus 4.7. The research methodology — generate, screenshot, critique, patch, loop — is itself an instance of the pipeline this repo documents.
