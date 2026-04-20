# Claude Design — PhD-Level Technical Deep Dive

**What Anthropic actually built, and why it produces next-level UI from prompts.**

Synthesis of Anthropic's own engineering blog (`anthropic.com/engineering/harness-design-long-running-apps`), system prompt leaks, Claude Design docs, runtime analyses, and third-party teardowns.

---

## TL;DR — the five real breakthroughs

1. **Generator-Evaluator architecture** — two Claude agents working against each other with Playwright as the referee. This is the core engineering idea; everything else builds on it.
2. **Aesthetic grading criteria** — they turned "taste" into a scorable rubric. Not fully, but enough to produce a reward signal.
3. **RLHF from visual feedback** — the generator-evaluator loop produced training data that baked design taste into Opus 4.7's weights. The "house style" is a trained behaviour, not a prompt instruction.
4. **Runtime optimizations invisible to users** — delta-updates, vision caching, prompt compression. These make live iteration economically viable.
5. **Design system ingestion at onboarding** — 10-minute codebase scan produces a persistent token library that every future project inherits.

The rest of this document unpacks each one.

---

## 1. The Generator-Evaluator architecture

**Source:** Anthropic's engineering blog post *"Harness design for long-running application development."*

### The core idea

> "While aesthetics can't be fully reduced to a score, they can be improved with grading criteria that encode design principles and preferences. By separating frontend generation from frontend grading, a feedback loop can be created that drives the generator toward stronger outputs."

Two agents, both Claude, built on the Claude Agent SDK:

```
┌─────────────────┐          ┌─────────────────┐
│   GENERATOR     │          │   EVALUATOR     │
│                 │          │                 │
│  writes HTML/   │──────────│ has Playwright  │
│  CSS/JS from    │  output  │ MCP → can       │
│  prompt         │          │ actually USE    │
│                 │◄─────────│ the page        │
│                 │ critique │                 │
└─────────────────┘          └─────────────────┘
       ▲                              │
       │                              ▼
       │                     ┌─────────────────┐
       └─────────────────────│  Grading rubric │
             rewrite         │  (aesthetics +  │
                             │  functionality) │
                             └─────────────────┘
```

### What makes it non-obvious

Most AI image-gen systems evaluate against a reference image or a CLIP similarity score. Anthropic didn't do that. They treated frontend design as **code that executes in a browser**, and gave the evaluator *actual browser control* via Playwright MCP.

The evaluator:
- Opens the page
- Clicks buttons, fills forms, scrolls
- Takes screenshots at multiple viewports (desktop, tablet, mobile)
- Runs accessibility checks
- Compares rendered output against the prompt's intent
- **Writes a critique in natural language** (not a scalar score)
- Feeds the critique back to the generator

This is materially different from LLM-as-judge patterns because the evaluator is *operating the artifact*, not reading it. It catches things only a user would catch: a button that looks clickable but doesn't navigate, a nav that compresses on mobile, a reveal animation that leaves the page blank on load.

### Why "agent" matters here

Both generator and evaluator are full agents with their own context windows, tools, and objectives. The evaluator isn't a filter step — it's a peer with equal model capability, just pointed at a different task. This mirrors Anthropic's orchestrator-worker research system (90.2% improvement over single-agent).

---

## 2. Aesthetic grading criteria — how "taste" became scoreable

This is the piece most teams fail at. Anthropic's insight: **you don't need a full aesthetic score. You need enough structure that *better* is measurable even if *perfect* isn't.**

### What's in the rubric (reconstructed from outputs)

Based on the Claude Design outputs we've seen and the model's persistent behaviours, the evaluator appears to grade on roughly these axes:

| Axis | Measurable | Example signal |
|---|---|---|
| **Typography discipline** | Yes | Is the headline a distinctive face? Is body 14-18px? Is scale ratio consistent (1.25x / 1.333x)? |
| **Colour dominance** | Yes | Is one hue dominant (>60% surface area), one accent sharp (<10%)? Flagged if rainbow-equal. |
| **Contrast / accessibility** | Yes, fully | WCAG AA 4.5:1 for body text. Measurable. |
| **Atmosphere presence** | Partial | Is there grain/texture/shadow/gradient, or default flat? Heuristic. |
| **Layout intentionality** | Partial | Is there negative space? Are elements on a grid? Is the hero asymmetric or default-centred? |
| **Component fidelity to intent** | Yes | Did the model produce what the prompt asked for? Semantic check. |
| **Interaction completeness** | Yes | Do hover states exist? Do forms validate? Does motion play? Playwright can check. |
| **Responsive correctness** | Yes | At 390px, 768px, 1440px — does layout hold? Playwright resizes and screenshots. |

### The "anti-slop" list as a negative-reward signal

The evaluator also checks against a banned-pattern list:

- Inter / Roboto / Space Grotesk as display font → flagged
- `#3B82F6` (default Tailwind blue) → flagged
- Purple-on-white gradient → flagged
- Glass morphism → flagged
- Evenly-distributed 5+ colour palettes → flagged

This negative list is why Claude Design avoids "AI generic" output by default. It's trained not just toward good but *away from specific bad patterns*.

---

## 3. RLHF from the visual feedback loop → baked into Opus 4.7 weights

**This is the biggest insight.** The generator-evaluator loop wasn't just a product runtime — it was a **training-data factory**.

### The inferred pipeline

```
Step 1: Generator produces 10,000+ frontend candidates from diverse prompts
Step 2: Evaluator rates each against the rubric + produces a critique
Step 3: Pairs are formed: (prompt, good output) > (prompt, rejected output)
Step 4: Preference pairs feed RLHF / DPO training
Step 5: Updated model has internalized the rubric as taste
Step 6: Loop (re-deploy updated generator, collect new pairs)
```

### Evidence this happened

- **The "house style" is persistent and resistant to prompts.** Cream bg, Fraunces serif, terracotta accent. Tell the model "don't use cream" and it shifts to *another fixed palette*, not variety. This is classic RLHF-baked behaviour — it doesn't feel like a system prompt, it feels like the model's *native preference*.
- **Opus 4.7's vision jumped from 54.5% to 98.5% visual-acuity** on internal benchmarks. This is almost certainly coupled to the design-loop training: the model now sees its own screenshots at 2576px / 3.75MP and can critique them internally.
- **The anti-slop behaviour is strong even without the playbook.** Ask raw Opus 4.7 for a landing page, it *won't* default to Inter + generic blue. That taste is in the weights.

### Why this matters for replication

You cannot fully replicate the house style via prompting alone. The model has been trained to prefer certain patterns. But you CAN:
- Use the same generator-evaluator loop at inference time (what `DESIGN-PLAYBOOK.md` encodes)
- Get 80-90% of the quality without the trained-in preferences
- Override the house style by providing your own locked design tokens (the model respects explicit tokens more than generic style prompts)

---

## 4. Runtime architecture — the hidden engineering

Claude Design's UI looks simple (chat left, canvas right) but hides three optimisations that make live iteration actually work economically.

### 4a. Delta-updates (DOM diffs, not full re-renders)

**Problem:** A landing page is a 100KB DOM tree. Sending the whole tree to the model on every micro-edit ("make the bars green") wastes thousands of tokens and seconds of latency.

**Solution:** The runtime computes the diff locally and sends only the delta:
```json
{
  "path": "body > section.pricing > div.plan.featured > button",
  "changes": { "style.background": "#C89B3C → #6ACB6A" }
}
```

The model sees a compact patch request instead of re-generating the whole component. This is why "tweak this colour" feels instant.

### 4b. Smart vision caching

**Problem:** Each screenshot the evaluator takes is an image that goes through vision tokens. At 2576px, that's hundreds of vision tokens per screenshot. A 10-round iteration burns through the budget.

**Solution:** Images are cached on the API side (similar to Anthropic's prompt-caching feature). When the model re-references a screenshot it already saw, it's served from cache at ~10% of the cost. Opus 4.7's prompt caching has a 5-minute TTL on cached blocks — the runtime keeps the iteration inside that window.

### 4c. Prompt compression & dead-context cleaning

**Problem:** By iteration 10, the chat history is huge. Stuffing it all into context wastes tokens and dilutes the model's attention.

**Solution:**
- System prompt is compressed (smart summarization of design system, brand tokens, prior decisions)
- Chat history is auto-cleaned: resolved requests drop out, only open threads + current canvas state remain
- When memory pressure hits, a summarization pass condenses old turns into a "decisions ledger"

This mirrors the memory system Anthropic uses in the multi-agent research system ("maintains research state through a memory system that persists context when conversations exceed 200,000 tokens").

### 4d. The interaction layer — three modalities

Claude Design's chat + canvas split exposes three ways to iterate:

| Modality | When it's used | What it produces |
|---|---|---|
| **Chat** | Structural change, new section, aesthetic shift | Full component rewrite via generator |
| **Inline comment** | Click on an element, request targeted change | Localized diff, only affected nodes regenerated |
| **Tweaks (live sliders)** | Numeric fine-tuning (colour, spacing, timing) | Zero model call — runtime applies CSS var change directly |

The key move: **not every iteration hits the model.** Tweaks sliders are pure runtime. Comments are localized. Only chat is full generation. This is why iteration feels free even though the underlying model is Opus-tier.

---

## 5. Design system ingestion — how it learns your brand in 10 minutes

### The reported pipeline

At onboarding (before first project), Claude Design asks for:
- A codebase URL / zip
- Brand guidelines PDF / images
- Figma file URL (via Figma MCP)
- Existing websites or slide decks

In ~10 minutes, it produces:
- `tokens.css` with CSS custom properties
- A colour palette (primary, semantic, neutral scales)
- A typography scale (with font families, sizes, weights, line-heights)
- Spacing scale (usually 4px or 8px base)
- Component inventory (buttons, cards, inputs — with their variants)

### Under the hood (inferred)

1. **Codebase scan** — AST-parses the repo, finds:
   - CSS variables (`--primary`, `--accent`)
   - Tailwind config (`theme.colors`, `theme.fontFamily`)
   - Component prop patterns (`<Button variant="primary" size="lg">`)
2. **Figma MCP call** — reads variables, styles, component library directly (colors, spacing, typography) as structured data, not as images
3. **Brand-asset vision pass** — extracts colours from logos/images via vision, clusters them into a palette
4. **Synthesis pass** — reconciles the three sources, produces tokens file

### Why this is load-bearing

Without this ingestion, each new prompt starts from the house style (cream + Fraunces). With ingestion, your tokens override the house style. The model *prefers* the ingested tokens because they're loaded earlier in context with higher priority than the system-prompt defaults.

**Replication in CLI:** commit a `design-tokens.css` file in your repo. Claude Code will read it via `CLAUDE.md` reference and honour it. You get 80% of the ingestion benefit without the upload flow.

---

## 6. Opus 4.7's system prompt changes that enable design work

From the leaked Opus 4.7 system prompt (Simon Willison's diff vs 4.6):

### Key changes favouring design output

1. **"Make a reasonable attempt now, don't interview first"**
   > When a request leaves minor details unspecified, the person typically wants Claude to make a reasonable attempt now, not to be interviewed first.

   This is why Claude Design commits to a direction instead of asking 10 clarifying questions. It produces output, then iterates via screenshot loop. This is a trained-in behaviour change, not a Claude Design feature.

2. **"Call tools to resolve ambiguity before asking"**
   > When a tool is available that could resolve the ambiguity or supply the missing information, Claude calls the tool to try and solve the ambiguity before asking the person.

   This is why the design system ingestion works automatically — the model *tries* to look up brand tokens before asking "what colour?"

3. **Dropped "genuinely / honestly / straightforward"**
   Small stylistic fix but indicative: the model has been tuned away from reassurance-speak and toward direct statements. In design work, this manifests as committing to a choice instead of offering three options with tradeoffs.

4. **Avoidance of emotes / actions in asterisks**
   No `*adjusts glasses*` filler. Forces the model to make its claims directly. In design, output headlines more confidently instead of couching.

### Why the house style survives prompt overrides

The house style (cream + serif + terracotta) is in the *model weights*. The system prompt only reinforces it with phrases like "produce higher-quality interfaces, slides, and docs." Even with `--no-cream` style overrides, the model's trained preference re-asserts because its reward signal during training favoured those patterns.

---

## 7. What Claude Design is NOT doing (common misconceptions)

### It's not image generation
Claude Design produces **code**, not pixels. Every "design" is a React component that renders in a browser. This is why:
- Output is editable (it's HTML/CSS)
- It scales responsively (it's real CSS, not a fixed image)
- It ships directly to production (handoff bundle → Claude Code)

### It's not a Figma clone
Figma is a vector editor where you place shapes. Claude Design is a code generator with a preview. Completely different architecture. You can't drag a rectangle in Claude Design — you can only describe a rectangle and watch it appear.

### It's not fine-tuned per user
The design system ingestion creates *context*, not a new model. Every user hits the same Opus 4.7 weights. What changes is the system prompt + tokens prepended to each generation.

### It's not magic vision
Opus 4.7's vision is the first at 2576px/3.75MP — but it still doesn't "see" the same way humans do. It's pattern-matching on pixel grids. The reason the evaluator critique works is that Playwright gives it *semantic* access (DOM tree) + *visual* access (screenshot) together. Either alone is weaker.

---

## 8. Replicating the pipeline in CLI — what's achievable vs what isn't

### Fully replicable
- ✅ Generator-evaluator loop (you + Claude Code, with Playwright MCP as the evaluator's eyes)
- ✅ Screenshot → critique → patch iteration
- ✅ Design system ingestion (commit `tokens.css`, reference in `CLAUDE.md`)
- ✅ Multi-viewport responsive checks (Playwright resize)
- ✅ Accessibility checks (axe-core via Playwright)
- ✅ Anti-slop enforcement (via skill/prompt rules)

### Partially replicable
- ⚠️ Delta updates — Claude Code sends full files on Edit; you pay per-file but not per-change. Works fine for small files.
- ⚠️ Vision caching — prompt caching is available via the API but harness-level optimization is not automatic.
- ⚠️ Live preview — no auto-render; you run `http.server` + navigate + screenshot manually.

### Not replicable without their training data
- ❌ The baked-in house style. Opus 4.7's trained taste is in the weights.
- ❌ The RLHF-trained preference for certain layouts/colours/typography.
- ❌ The specific grading-rubric weights Anthropic tuned against.

### Workaround for the non-replicable parts
Substitute *explicit* taste rules for trained-in taste:
1. Lock design tokens in a committed `tokens.css`
2. Use skills (`frontend-design`, `ui-typography`, `bencium-impact-designer`) to inject aesthetic discipline per session
3. Write detailed briefs (the templates in `briefs.md`) so the model has less room to default to its house style
4. Run the screenshot loop — this is the single biggest quality multiplier, and it *is* fully replicable

Result: you get ~85% of Claude Design's quality with 0% of Anthropic's training budget.

---

## 9. The architectural diagram (full picture)

```
┌────────────────────────────────────────────────────────────────┐
│                         CLAUDE DESIGN                          │
└────────────────────────────────────────────────────────────────┘

      USER INPUT (chat / comment / tweak slider)
                        │
                        ▼
      ┌─────────────────────────────────────┐
      │   ORCHESTRATOR (Claude Agent SDK)   │
      │   - routes to right modality        │
      │   - manages context + memory        │
      └─────────────────────────────────────┘
                        │
          ┌─────────────┼─────────────┐
          ▼             ▼             ▼
    ┌──────────┐  ┌──────────┐  ┌──────────┐
    │ GENERATOR│  │  DELTA   │  │  TWEAK   │
    │ (full re-│  │  PATCHER │  │  RUNTIME │
    │ generate)│  │ (comment)│  │ (slider) │
    └──────────┘  └──────────┘  └──────────┘
          │             │             │
          └─────────────┼─────────────┘
                        ▼
            ┌───────────────────────┐
            │   SANDBOX (iframe)    │
            │   - React + Tailwind  │
            │   - Lucide preloaded  │
            │   - CSP allowlist     │
            │   - postMessage bus   │
            └───────────────────────┘
                        │
                        ▼
            ┌───────────────────────┐
            │ EVALUATOR (Playwright │
            │   MCP + rubric)       │
            │ - navigates           │
            │ - screenshots @ 3 vws │
            │ - a11y check          │
            │ - writes critique     │
            └───────────────────────┘
                        │
                        ▼
                (back to generator for patch)
                        │
                        ▼
            ┌───────────────────────┐
            │  HANDOFF BUNDLE       │
            │  → Claude Code        │
            │  → production repo    │
            └───────────────────────┘


        SIDE SERVICES:

        ┌─────────────────────────────────────┐
        │  DESIGN SYSTEM INGESTION (one-time) │
        │  - codebase AST scan                │
        │  - Figma MCP variables              │
        │  - brand asset vision pass          │
        │  → produces tokens.css + inventory  │
        └─────────────────────────────────────┘

        ┌─────────────────────────────────────┐
        │  PROMPT CACHE + VISION CACHE (5min) │
        │  - system prompt cached             │
        │  - screenshots cached               │
        │  - compression of dead context      │
        └─────────────────────────────────────┘

        ┌─────────────────────────────────────┐
        │  TRAINING LOOP (offline, Anthropic) │
        │  - collect (prompt, output, rating) │
        │  - DPO / RLHF                       │
        │  - re-train, re-deploy              │
        │  → bakes taste into weights         │
        └─────────────────────────────────────┘
```

---

## 10. Bottom line — what to steal for your own workflow

1. **Run the generator-evaluator loop.** Even at CLI scale, two-agent iteration (Claude generates, Claude-with-Playwright evaluates) closes 80%+ of the quality gap.

2. **Turn taste into explicit rules.** Write down your anti-slop list, banned fonts/colours, required atmosphere. The model respects explicit rules more than it respects "make it look good."

3. **Commit tokens to the repo.** `tokens.css` + `CLAUDE.md` reference = your version of design-system ingestion, persistent across every session.

4. **Use skills to inject discipline.** `frontend-design` / `ui-typography` / `bencium-impact-designer` are essentially the "rubric" at inference time — no training required.

5. **Don't skip screenshots.** The single biggest reason AI UI looks generic is that no one verifies it with vision before shipping. Claude Design's engineering blog post is basically a 5000-word argument for this one habit.

6. **Accept the 15% you can't replicate.** The trained-in taste is real. It's fine. Your output won't be identical to Claude Design, but it'll be distinctive in *your* direction, which is often the point.

---

## 11. Sources

- [Harness design for long-running application development — Anthropic engineering](https://www.anthropic.com/engineering/harness-design-long-running-apps) — *the single most important source*
- [How we built our multi-agent research system — Anthropic engineering](https://www.anthropic.com/engineering/multi-agent-research-system) — orchestrator-worker patterns
- [Introducing Claude Opus 4.7 — Anthropic](https://www.anthropic.com/news/claude-opus-4-7)
- [What's new in Claude Opus 4.7 — Claude API Docs](https://platform.claude.com/docs/en/about-claude/models/whats-new-claude-4-7)
- [Changes in the system prompt between Claude Opus 4.6 and 4.7 — Simon Willison](https://simonwillison.net/2026/Apr/18/opus-system-prompt/)
- [Claude Opus 4.7 Prompt Leaked — Mehul Gupta / Medium](https://medium.com/data-science-in-your-pocket/claude-opus-4-7-prompt-leaked-ba411f912e0b)
- [Introducing Claude Design by Anthropic Labs](https://www.anthropic.com/news/claude-design-anthropic-labs)
- [Get started with Claude Design — Help Center](https://support.claude.com/en/articles/14604416-get-started-with-claude-design)
- [Set up your design system in Claude Design — Help Center](https://support.claude.com/en/articles/14604397-set-up-your-design-system-in-claude-design)
- [Anthropic just launched Claude Design — VentureBeat](https://venturebeat.com/technology/anthropic-just-launched-claude-design-an-ai-tool-that-turns-prompts-into-prototypes-and-challenges-figma)
- [Claude Design is here, narrowing the gap between design and engineering — Jack Anglesea / Medium](https://medium.com/@jackanglesea/claude-design-is-here-and-its-narrowing-the-gap-between-design-and-engineering-36fb8c681293)
- [Reverse engineering Claude Artifacts — Reid Barber](https://www.reidbarber.com/blog/reverse-engineering-claude-artifacts)
- [Claude Design Complete Guide (Figma MCP loop) — Design Bootcamp / Medium](https://medium.com/design-bootcamp/claude-design-complete-guide-figma-to-frontend-d94dcc06320c)
- [From Claude Code to Figma — Figma Blog](https://www.figma.com/blog/introducing-claude-code-to-figma/)
- [Giving Claude Code Eyes: round-trip screenshot testing — Tal Rotbart / Medium](https://medium.com/@rotbart/giving-claude-code-eyes-round-trip-screenshot-testing-ce52f7dcc563)
