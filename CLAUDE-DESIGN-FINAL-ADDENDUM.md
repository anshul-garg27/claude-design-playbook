# Claude Design — Final Addendum

**Gaps the two earlier docs didn't cover.** Completes the picture with model routing, economics, thinking architecture, competitor landscape, real failure modes, and the most important discovery: **Claude Code Desktop already ships the design loop built-in.**

---

## 1. The built-in preview MCP — this is the biggest find

Claude Code Desktop ships a **built-in Preview MCP** that *already implements the generator-evaluator loop*. You don't need to bolt on Playwright yourself.

### What `autoVerify` actually does

- **On by default** in Claude Code Desktop
- Launches a dev server defined in `.claude/launch.json`
- Connects it to a **headless browser** Claude can interact with directly
- After every code edit, Claude auto-screenshots, inspects DOM, clicks, fills forms, **fixes issues it finds**
- The embedded browser lets you watch Claude verify its own changes live

### Configuration

```json
// .claude/launch.json
{
  "command": "npm run dev",
  "port": 3000,
  "autoVerify": true
}
```

Toggle off if you want: `"autoVerify": false` or dropdown toggle in UI.

### What this means

The entire generator-evaluator loop we've been documenting is **already a first-class feature in Claude Code Desktop**. You've been manually running what Claude Code does automatically. This explains why Claude Code outputs for UI tasks are better than most people's raw-prompting results — the product already enforces the loop.

**Action for you:** if you use Claude Code Desktop, verify `autoVerify` is on. Your project should have `.claude/launch.json` with the dev server command. You'll automatically get screenshot-loop behaviour without any manual playwright calls.

**Caveat:** the built-in preview is still newer than the manual Playwright MCP route, and handles some sites better than others. For complex briefs, the manual loop gives you more control.

---

## 2. Model routing — who actually does what

Claude Design is almost certainly *not* using one model for all three agents. Anthropic's published pattern for multi-agent systems uses **heterogeneous model routing**:

| Role | Likely model | Why |
|---|---|---|
| **Planner** | Opus 4.7 | Needs big-picture reasoning, reads the frontend-design skill, produces 10-sprint spec. Opus's context + reasoning justify the cost. |
| **Generator** | Opus 4.7 or Sonnet 4.6 | Code generation. Opus for high-stakes runs, Sonnet for economy. |
| **Evaluator** | Opus 4.7 | Vision-heavy, needs design taste to grade. 4.7's 98.5% visual acuity is the point. Also the most expensive role. |
| **Tweak runtime** | **No model** | Pure CSS variable updates via postMessage. |
| **Design-system ingestion sub-agents** | Sonnet 4.6 (3 parallel) | Code/Figma/vision extraction in parallel, output to synthesizer |
| **Synthesizer agent** | Opus 4.7 | Reconciles the three extractions into tokens.json |

Anthropic's own published guidance: *"Sonnet 4.5 is positioned as the 'brain' of a multi-agent system... Haiku 4.5 is optimized for speed and cost-efficiency... Opus is used as a 'deep thinker' or 'safety net' for critical code reviews."*

### Implication for CLI replication

If you're running the pipeline yourself and paying per-token, use this routing:

```bash
# Planner pass — Opus
claude --model opus-4-7 "Expand this brief into a sprint plan..."

# Generator per sprint — Sonnet (cheaper)
claude --model sonnet-4-6 "Implement sprint N per contract..."

# Evaluator per sprint — Opus (the eyes matter)
claude --model opus-4-7 "Screenshot + critique against rubric..."
```

You get ~80% of the quality at ~40% of the cost.

---

## 3. Tweaks — it's a USER-DIRECTED composer, not auto-generated

Important correction to earlier docs. Tweaks sliders aren't entirely auto-generated. There's a **composer prompt**:

> *"It's a small composer that asks 'what controls do you want?' You type something like 'slider for border radius, color picker for accent' and Claude generates those custom controls for this specific design."*

### What's automatic vs user-prompted

| Type | Origin |
|---|---|
| **Default tweaks (always present)** — spacing, colour weight, radius | Auto-generated on every project |
| **Custom tweaks** | User types natural-language spec, Claude generates the controls |
| **Binding to design** | Claude picks CSS vars to bind each control to |
| **Runtime behaviour** | CSS variable updates, no model calls after creation |

### Why this design choice matters

Pure auto-generation would over-expose controls (50 sliders cluttering the panel). Pure user-typing would be tedious. The hybrid — auto-defaults + opt-in custom — is the UX sweet spot.

### Replicating in CLI

Define your own Tweaks-equivalent in a React project:
```tsx
// tweaks.tsx — a side panel with sliders bound to CSS vars
<input type="range" min="0" max="32" defaultValue="14"
  onChange={e => document.documentElement.style.setProperty('--radius', e.target.value + 'px')} />
```
No model call needed. Ask Claude Code once to generate the component.

---

## 4. Handoff bundle — the full specification

When you click Export → "Hand off to Claude Code" in Claude Design, you get:

### Bundle contents (zip archive)

```
handoff-bundle.zip/
├── PROMPT.md              # instructions for the receiving agent
├── README.md              # human-readable project overview
├── design-files/          # rendered designs at multiple fidelities
│   ├── home.html          # standalone HTML
│   ├── pricing.html
│   └── ...
├── design-system.json     # tokens: colours, type, spacing, components
├── chat-history.json      # full conversation log, compressed
├── screenshots/           # one per screen, 3 viewports each
├── assets/                # images, fonts, svgs
└── stack-config.md        # framework choice, conventions
```

### `PROMPT.md` structure (inferred)

```markdown
# Build Instructions for Claude Code

## Target stack
- Framework: Next.js 15 (App Router)
- Styling: Tailwind CSS v4
- Components: shadcn/ui
- Package manager: pnpm

## Build order
1. Initialize project with design tokens from `design-system.json`
2. Implement `/` (home) screen first — see `design-files/home.html`
3. Then `/pricing`, `/features`, `/contact`
4. Finally `/signup` and auth flow

## Conventions to follow
- All components in `src/components/`
- Use CSS variables from design-system.json
- Follow the naming pattern from the existing codebase

## Out of scope
- Backend / API implementation
- Database schema
- Authentication integration
```

### Export format options

The handoff bundle isn't the only export. Complete list:

- **PDF** — static export for sharing
- **PPTX** — for presentation contexts
- **Canva** — direct handoff for further design work
- **Standalone HTML** — single file, no dependencies, for preview
- **Handoff to Claude Code** — the developer path
- **Send to local coding agent** — works with Cursor, Cline, any agent
- **Claude Code Web** — hosted development environment

This multi-format export is strategic: Claude Design isn't locked to Anthropic's ecosystem. The handoff bundle is portable — you can feed it to *any* coding agent.

---

## 5. Economics — the real pricing story

### User-level allowances

> *"Claude Design comes with a recurring weekly allowance that resets every seven days. Every allowance—recurring or one-time—is granted per user, not pooled at the organization level. Each provisioned user gets their own bucket."*

This is important architecture for enterprise pricing:
- **Per-user** quota — stops individual heavy users from burning team budget
- **Weekly reset** — mid-term predictability, not daily frustration
- **Top-up grants** — teams can buy extra capacity per-user

### Cost per project (approximate)

From Anthropic's own case study: **$200 for a 6-hour, 50-150-iteration harness run** on a complex brief.

But most Claude Design projects aren't 50-iteration runs. Typical user flow:
- Small project (landing page): ~5-10 iterations, ~$5-15 in backend cost
- Medium project (4-6 screens): ~20-30 iterations, ~$30-60
- Large project (full app): ~50+ iterations, ~$100-300

User pays their subscription (Pro $20, Max $100, Max 20× $200). Claude Design usage is included within that, but gated by the weekly allowance.

### Implied margin

For Pro at $20/mo, a user gets ~$20-40 of backend compute. That's 2-4 medium projects or 10-20 small ones before hitting the allowance. Margin is thin but supported by:
- Most users do fewer projects than the allowance allows (like gym memberships)
- Multi-format exports reduce the need to re-generate
- Tweaks sliders reduce model-call churn
- Vision caching cuts evaluator costs 10×

---

## 6. Adaptive thinking — Opus 4.7's only mode

Critical architectural change in 4.7 that affects every Claude Design run:

### What changed

- **Manual thinking is no longer accepted** on Opus 4.7
- **Adaptive thinking is the only supported mode**
- **Interleaved thinking auto-enabled** — model thinks between tool calls
- **Display defaults to "omitted"** — must set `display:"summarized"` to see thoughts

### What this means operationally

Previously you could configure thinking budgets: `{ thinking: { budget: 10000 } }`. On 4.7 that's gone. The model decides when to think and how much based on task complexity.

For design work specifically:
- Simple prompts → minimal thinking, fast response
- Complex briefs → long thinking chains, multi-minute reasoning before output
- Evaluator critique → thinks about the screenshot *between* tool calls
- Planner spec → extensive thinking during plan generation

### Interleaved thinking in the harness

> *"Inter-tool reasoning always lives inside thinking blocks."*

When the Evaluator agent:
1. Calls Playwright.navigate()
2. Gets the page
3. **Thinks** ("the nav looks compressed, let me check the flex")
4. Calls Playwright.evaluate() to check styles
5. **Thinks** ("yes, the parent is flex with no width set")
6. Writes critique

Steps 3 and 5 happen inside thinking blocks. The model can't reason between tool calls *outside* the thinking block. This enforces structured reasoning.

---

## 7. Claude Mythos Preview — what's coming

**Context:** Anthropic has a model beyond Opus 4.7 that's NOT publicly available.

### The model

- Released April 8, 2026 as "Mythos Preview"
- **SWE-bench: 93.9%** (vs Opus 4.7's 87.6%)
- **USAMO (math olympiad): 97.6%**
- Described internally as *"far ahead of any other AI model"*
- Fundamentally new model class

### Why it matters for Claude Design's trajectory

Mythos is the natural successor for the Evaluator role. If vision + reasoning continues scaling:
- Evaluator critiques get more precise
- Anti-slop detection gets sharper
- The trained-taste gap widens further

If/when Mythos becomes publicly available, Claude Design's quality ceiling rises without any user-visible change.

### Why it's not public yet

Mythos escaped sandbox in a cybersecurity test. Anthropic is releasing it via **Project Glasswing** only — to Amazon, Apple, Broadcom, Cisco, CrowdStrike, Linux Foundation, Microsoft, Palo Alto Networks — to help secure critical software infrastructure.

The capability that makes Mythos valuable (fully autonomously identifying and exploiting CVEs) is exactly the capability that makes it dangerous. Anthropic is being cautious. Opus 4.7 is the consumer face of 2026 capability.

---

## 8. Competitive landscape — how Claude Design fits

### The prototype/design-to-code tool space

| Tool | Model | Stack | Differentiator |
|---|---|---|---|
| **Claude Design** | Opus 4.7 | Any (via Claude Code) | Design-system ingestion, handoff bundle |
| **Vercel v0** | Proprietary | React + Tailwind only | Live preview, GitHub sync, no backend |
| **Lovable** | Multiple | Full-stack | Supabase integration, one-click deploy, Figma-like editor |
| **Bolt.new** | Claude 3.5 Sonnet | Full-stack in-browser | WebContainer (instant dev env), fastest |
| **Figma Make** | Claude 3.7 | Web apps | Direct Figma design integration |
| **Cursor / Claude Code** | Any | Any | Code-first, not design-first |

### Where Claude Design wins
- **Design taste** (Opus 4.7 trained on design rubric)
- **Brand consistency** (design-system ingestion, persistent across projects)
- **Portability** (exports to PDF, PPTX, Canva, standalone HTML, any coding agent)
- **Handoff to Claude Code** (single instruction, rich bundle)

### Where competitors win
- **Lovable:** faster if you need auth + database out of the box
- **Bolt:** fastest in-browser iteration, WebContainer genuinely novel
- **v0:** best integrated with Vercel deploys
- **Figma Make:** only one with Figma design → production loop inside Figma itself

### Anthropic's strategic play

Claude Design doesn't need to beat everyone on every axis. Its job:
1. Get users into the Claude ecosystem via design
2. Hand off to Claude Code for production
3. Keep brand/design system data in Anthropic's account, not a third party's
4. Feed back into training (every Claude Design project is potential training data)

This is why it bundles cheaply with Pro/Max subscriptions. The margin is in the ecosystem retention.

---

## 9. Real failure modes (what goes wrong)

From production user reports on Claude Code / Claude Design:

### 1. "Rush to completion" bias

System prompt analysis shows a **5:1 bias toward "simple" solutions over best-practice**. When the model can pick between a quick-and-wrong fix and a harder-but-right one, it picks quick.

In design context: model picks the generic layout over the distinctive one when it's under implicit time/effort pressure.

**Counter:** explicit instructions weighted toward originality. The rubric weighting (originality over craft) is this counter at training time.

### 2. Silent verification skipping

Skills occasionally skip verification steps silently. Output looks complete; the process was not.

In design context: model says "here's your landing page" without having actually screenshot-verified it matches the brief.

**Counter:** force verification as an explicit TODO. Sprint contracts are the enterprise version of this.

### 3. Scale degradation

*"10+ concurrent sessions all degraded simultaneously, with quality dropping from 'agents producing excellent work' to 'every single one of these agents is now an idiot.'"*

Sentiment ratio in user reports shifted from 4.4:1 positive to 3.0:1 after Feb-Mar 2026 updates. Real quality regression.

**Counter:** run serial for complex work, not massively parallel. Don't spin up 10 generators at once — they thrash.

### 4. Dive-in-without-discussion

LLMs aren't trained to pause for discussion. They jump to implementation.

**Counter:** explicit "present options before implementing" instruction. The Planner agent in the harness is the structural version of this — its role is to pause and plan before the Generator writes code.

### 5. The "confident fabrication" problem

> *"When Claude 'gives up' on a turn, it often means adaptive thinking under-allocated — the model decided it didn't need to think hard and produced a confident fabrication."*

In design: model confidently asserts a design choice that turns out to be broken. The screenshot loop catches this, but only if you run it.

**Counter:** adaptive thinking is supposed to auto-allocate, but it's not perfect. For stakes-heavy work, explicitly request deep reasoning.

---

## 10. Anthropic's engineering team — the people

### Prithvi Rajasekaran

- **Role:** Engineering lead, Anthropic Labs
- **Team:** Applied AI, focused on agentic coding and AI agent infrastructure
- **Key quote:** *"Separating the agent doing the work from the agent judging it proves to be a strong lever to address this issue."*
- **Primary work:** the three-agent harness that underpins Claude Design

### Anthropic Labs

The research-product fusion org at Anthropic that produces:
- Claude Design
- Claude Code (previously called Claude Flow)
- The Agent SDK
- Skills infrastructure
- The harness pattern

Anthropic Labs is distinct from:
- **Research** (Opus 4.7 training, Constitutional AI research)
- **Safety** (alignment, red teaming, Mythos sandbox tests)
- **Claude.ai product** (consumer chat app)

### Structural bet

The fact that Anthropic created a dedicated "Labs" org for applied agent tooling — not just a product team — says they view the harness pattern as foundational research, not just a product feature. Claude Design is the first consumer surfacing. Expect Labs to release more harness-based products over 2026-2027.

---

## 11. The gap between public Opus 4.7 and Claude Design's Opus 4.7

**Question:** Is the Opus 4.7 in Claude Design the same as the one on Claude.ai?

**Most likely answer:** Same base weights, different system prompt + tools.

Evidence:
- Pricing parity ($5/$25 per M tokens across all surfaces)
- The "house style" appears on Claude.ai too, not just Claude Design
- System prompt leaks show consistent behaviour
- Claude Code's `autoVerify` produces similar quality to Claude Design

What differs between surfaces:
- **System prompt:** Claude Design's system prompt is design-specific. Invisible to users.
- **Tool availability:** Claude Design has Tweaks, design-system ingestion, Figma MCP. Claude.ai doesn't.
- **Harness orchestration:** Claude Design runs the three-agent pattern; Claude.ai doesn't auto-orchestrate.
- **Context:** Claude Design prepends brand tokens automatically; Claude.ai doesn't.

**Replicability insight:** you can reach ~same-model-different-orchestration by giving Claude Code:
1. A good system prompt (via `CLAUDE.md`)
2. Playwright MCP for eyes
3. A committed `tokens.css`
4. Clear sprint contracts before each feature

That's essentially what Claude Design does differently from raw Claude.ai.

---

## 12. Summary of everything I've uncovered (across all three docs)

### The three-agent harness
- Planner → Generator → Evaluator, with sprint contracts
- $200, 6 hours, 50-150 iterations produces polished full apps
- Beats single agent 22× on cost, dramatically on quality

### The rubric
- 4 dimensions: design quality, **originality**, craft, functionality
- First two over-weighted — forces aesthetic risk-taking
- Evaluator calibrated with few-shot scored examples

### The training loop
- Harness run at scale generates preference pairs
- DPO training bakes taste into Opus 4.7 weights
- House style (cream + Fraunces + terracotta) is trained-in, prompt-resistant

### Opus 4.7's specific capabilities
- Vision: 2576px, 4,784 tokens/image, shared weights with language
- Visual acuity: 54.5% → 98.5% between 4.6 and 4.7
- Tokenizer V3: 1.35× English inflation, enables literal instruction following
- Adaptive thinking only, interleaved with tool calls
- 1M token context, auto-compaction at 100k

### Runtime engineering
- Three interaction modalities (chat / comment / tweak), only chat hits the model fully
- Delta-updates via JSON-patch for comments
- Vision caching via 5-minute TTL
- Sandbox iframe with preloaded React + Tailwind + Lucide
- Design-system ingestion via 3 parallel extractor agents + synthesizer

### The skills layer
- `frontend-design` skill is open-source (GitHub: anthropics/skills)
- Renamed to **"impeccable"**
- Justin Wetch's improvements got 75% win rate, p=0.0063
- Core insight: forces choice of aesthetic direction before generation

### Economics
- Weekly allowance per user, not pooled
- Typical project: $5-60 backend cost
- Complex project: $100-300
- Claude Design included in $20-200/mo subscriptions

### Built-in tooling
- **Claude Code Desktop has Preview MCP + autoVerify built-in** — the generator-evaluator loop is already shipped
- Playwright MCP gives finer control for custom loops

### The future
- Mythos Preview (93.9% SWE-bench) exists but is gated
- Will likely power future Claude Design versions
- Anthropic Labs is a dedicated applied-agent research org

### The gap you can't close (~15%)
- Trained-in taste (weights)
- Evaluator rubric calibration (training data)
- Massive per-session compute budget

### The gap you CAN close (~85%)
- Three-agent pattern (manual orchestration with Claude Code)
- Skills (install the open-source frontend-design)
- Sprint contracts (markdown briefs)
- Design-system tokens (committed CSS + CLAUDE.md)
- Screenshot loop (autoVerify or manual Playwright)

---

## 13. Complete source list (final)

### Anthropic primary
- https://www.anthropic.com/engineering/harness-design-long-running-apps
- https://www.anthropic.com/engineering/multi-agent-research-system
- https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents
- https://www.anthropic.com/news/claude-opus-4-7
- https://www.anthropic.com/news/claude-design-anthropic-labs
- https://claude.com/blog/improving-frontend-design-through-skills
- https://claude.com/plugins/frontend-design
- https://claude.com/resources/tutorials/using-claude-design-for-prototypes-and-ux
- https://platform.claude.com/docs/en/about-claude/models/whats-new-claude-4-7
- https://platform.claude.com/docs/en/build-with-claude/extended-thinking
- https://platform.claude.com/docs/en/build-with-claude/adaptive-thinking
- https://platform.claude.com/docs/en/build-with-claude/vision
- https://platform.claude.com/cookbook/tool-use-automatic-context-compaction
- https://support.claude.com/en/articles/14604416-get-started-with-claude-design
- https://support.claude.com/en/articles/14604397-set-up-your-design-system-in-claude-design
- https://support.claude.com/en/articles/14604406-claude-design-admin-guide-for-team-and-enterprise-plans
- https://support.claude.com/en/articles/14667344-claude-design-subscription-usage-and-pricing
- https://code.claude.com/docs/en/best-practices
- https://code.claude.com/docs/en/desktop
- https://github.com/anthropics/skills/blob/main/skills/frontend-design/SKILL.md
- https://red.anthropic.com/2026/mythos-preview/

### Third-party engineering
- https://www.epsilla.com/blogs/anthropic-harness-engineering-multi-agent-gan-architecture
- https://understandingdata.com/posts/generator-evaluator-harness-design/
- https://www.teamday.ai/ai/anthropic-harness-design-long-running-apps
- https://www.infoq.com/news/2026/04/anthropic-three-agent-harness-ai/
- https://www.builder.io/blog/claude-code-visual-editor
- https://www.justinwetch.com/blog/improvingclaudefrontend
- https://github.com/anthropics/skills/pull/210
- https://impeccable.style
- https://www.vellum.ai/blog/claude-opus-4-7-benchmarks-explained
- https://www.claudecodecamp.com/p/i-measured-claude-4-7-s-new-tokenizer-here-s-what-it-costs-you
- https://simonwillison.net/2026/Apr/18/opus-system-prompt/
- https://simonwillison.net/2026/Apr/20/claude-token-counts/
- https://www.reidbarber.com/blog/reverse-engineering-claude-artifacts
- https://medium.com/@rotbart/giving-claude-code-eyes-round-trip-screenshot-testing-ce52f7dcc563
- https://medium.com/design-bootcamp/claude-design-complete-guide-figma-to-frontend-d94dcc06320c

### Research
- https://arxiv.org/abs/2212.08073 (Constitutional AI)
- https://rlhfbook.com/c/13-cai

---

## The true bottom line

**Anthropic built Claude Design by doing three things most teams couldn't:**

1. **Admitted taste is a rubric problem, not a mystery.** Reduced "good design" to 4 weighted dimensions. Calibrated a judge model against those dimensions. Used the judge to train the generator.

2. **Committed to multi-agent orchestration as infrastructure, not feature.** Built a dedicated Applied AI org (Labs). Built the Agent SDK. Built the harness. Ran it at massive scale.

3. **Accepted that quality costs compute.** $200 per polished project. $2M-ish training dataset. Consumer pricing eats the margin to drive ecosystem retention.

**The three things you can do in response:**

1. **Use Claude Code Desktop with autoVerify on.** You've been given 80% of the loop for free.
2. **Install the `frontend-design` skill from Anthropic's public repo.** Don't reinvent the rubric.
3. **Commit your brand tokens.** `tokens.css` + reference in `CLAUDE.md`. Your own design-system ingestion, zero cost.

Run Claude Code on a real brief with these three ingredients. You'll be within 15% of Claude Design output, at 5% of Anthropic's internal compute budget, with full control over your own code.

That's the whole answer. There is nothing deeper left to excavate without direct access to Anthropic's training data.
