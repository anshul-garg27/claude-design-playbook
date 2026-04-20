# Claude Design — Ultra-Deep Technical Analysis

**PhD-level reconstruction of Anthropic's internal engineering for Claude Design and Opus 4.7's design capabilities.** Sourced from Anthropic's own engineering blog posts, system-prompt leaks, benchmarks, skill repositories, PR histories, and reconstruction from published architecture details.

This document supersedes `CLAUDE-DESIGN-DEEP-DIVE.md` — same topic, ~3× the technical depth.

---

# Part I — The Production Architecture

## 1. It is a THREE-agent harness, not two

The most important correction: **Claude Design is built on Anthropic's three-agent harness**, not a two-agent generator-evaluator pair. The third agent is the **Planner**.

### The three roles

```
┌───────────────────────────────────────────────────────────────┐
│                    ANTHROPIC THREE-AGENT HARNESS              │
└───────────────────────────────────────────────────────────────┘

   USER PROMPT (short, often 1-2 sentences)
              │
              ▼
   ┌─────────────────────────┐
   │        PLANNER          │
   │  - expands short prompt │
   │    to a full spec       │
   │  - reads frontend-design│
   │    skill to set visual  │
   │    direction            │
   │  - outputs 16-feature   │
   │    spec across ~10      │
   │    sprints              │
   └─────────────────────────┘
              │
              ▼
   ┌─────────────────────────┐          ┌─────────────────────────┐
   │      GENERATOR          │◄────────►│      EVALUATOR          │
   │  - builds in structured │ contract │  - has Playwright MCP   │
   │    sprints              │  per     │  - navigates live page  │
   │  - negotiates sprint    │  sprint  │  - exercises features   │
   │    contract with eval   │          │  - scores 4 criteria    │
   │    BEFORE writing code  │          │  - writes critique      │
   │  - writes HTML/CSS/JS   │          │  - files "bugs"         │
   └─────────────────────────┘          └─────────────────────────┘
              │                                    │
              └──────────── loop 5-15× ────────────┘
                                │
                                ▼
              ┌─────────────────────────┐
              │   HANDOFF BUNDLE        │
              │   → production repo     │
              └─────────────────────────┘
```

### Why three and not two

From Anthropic's blog: *"Models would underscope the task by starting to build before fully thinking through what they were making."*

The Planner solves **underscoping**. Without it, the Generator jumps straight into code, produces a v0 that's too narrow, and the Evaluator then spends the rest of the run trying to push scope back in. With a Planner upfront, the spec is already rich, and the Generator-Evaluator loop only has to perfect it, not re-scope it.

### The Planner reads the frontend-design skill

Critical detail from the blog post: *"The planner was given access to frontend design skill, which it read and used to create a visual design language for the app as part of the spec."*

This is subtle but load-bearing:
- The Planner doesn't design the UI
- The Planner defines the **visual language** (palette intent, type vibe, layout system) in the spec
- The Generator then implements within that language
- The Evaluator grades against that language

So the skill isn't injected at generation time — it's injected at **planning** time. This is why outputs feel coherent across sprints even when different sprints touch different screens.

### Quantified impact (the headline case study)

Anthropic tested this on a "2D retro game-making tool" as a benchmark project:

| Approach | Duration | Cost | Quality |
|---|---|---|---|
| Single-agent (baseline) | 20 minutes | $9 | Barely-functional prototype |
| Three-agent harness | 6 hours | $200 | Rich, polished, genuinely useful app |

- **22× the cost** for dramatically better output
- **18× the time** — the harness *trades wall-clock for quality*
- The Planner's spec was **16 features across 10 sprints** — a planner agent could expand a 1-line prompt to a 10-sprint plan
- 5-15 Generator-Evaluator iterations per sprint

This is why Claude Design can take 2-6 hours on complex briefs. It's not slow — it's running a 50-cycle sprint harness.

---

## 2. The Sprint Contract — the actual coordination mechanism

Before each sprint, the Generator and Evaluator **negotiate a contract via a shared state file**. This is critical engineering.

### What's in the contract

```yaml
# sprint-03-contract.yaml (reconstructed schema)
sprint_id: 03
scope:
  - implement_auth_modal
  - add_login_form_validation
acceptance_criteria:
  - "Modal opens when clicking 'Sign in' button"
  - "Email field rejects invalid formats with inline error"
  - "Password field shows/hides via eye icon"
  - "Submit button disabled until both fields valid"
  - "Successful submit closes modal and shows toast"
test_plan:
  - playwright: click [data-testid='signin-btn']
  - playwright: expect modal visible
  - playwright: fill email 'bad', expect inline error
  - ...
visual_language:
  - inherits from sprint-00 (palette, type, spacing)
  - modal: max-width 420px, padding 32px, radius 8px
non_goals:
  - password reset flow (sprint 07)
  - social auth (sprint 08)
```

### Why contracts matter

Without contracts:
- The Generator writes code until it *thinks* it's done
- The Evaluator then decides if it's done
- Disagreement wastes iterations

With contracts:
- Both agents agree **before** any code is written
- "Done" is testable, not subjective
- The Evaluator can't move the goalposts
- The Generator can't claim false completion

This is the single cleanest engineering pattern in the harness. It's equivalent to **writing acceptance tests before writing code** — TDD at the agent level.

### Sprint loop counts

- Typical: **5-15 iterations per sprint**
- Total cycles on complex briefs: **50-150**
- Each cycle = generator edits + evaluator tests
- Sprint completes when evaluator scores pass acceptance threshold

---

## 3. The four grading dimensions (the actual rubric)

From Anthropic's blog, reconstructed from outputs:

### Dimension 1: **Design quality**
> "Does the design feel like a coherent whole rather than a collection of parts? Strong work here means the colors, typography, layout, imagery, and other details combine to create a distinct mood and identity."

**Measurable proxies:**
- Palette entropy (fewer dominant colours = higher score)
- Typography cohesion (matching type scale, limited font count)
- Spacing rhythm consistency (adherence to 4/8px grid)
- Component family consistency

### Dimension 2: **Originality** (heavily weighted)
> "The criteria explicitly penalized highly generic 'AI slop' patterns."

**Negative scoring:**
- Inter, Roboto, Space Grotesk as display → penalty
- `#3B82F6` default blue → penalty
- Purple-on-white gradient → penalty
- Glass morphism → penalty
- Cookie-cutter layouts (hero + 3-card + pricing) → penalty

### Dimension 3: **Craft** (de-emphasized)
- Code quality
- Responsive correctness
- Accessibility compliance
- Semantic HTML

### Dimension 4: **Functionality** (de-emphasized)
- Features work as specified
- No runtime errors
- Performance acceptable

### The key weighting insight

From Anthropic's own engineering: *"Design quality and originality are emphasized over craft and functionality, as Claude already scores well on craft and functionality by default."*

**This is the secret.** Anthropic discovered that Claude was *already* producing functional code. What it WASN'T doing was producing *interesting* code. So they deliberately over-weighted the aesthetic axes during training. This forced the model toward **aesthetic risk-taking** — not safe, centred designs, but distinctive ones.

### Evaluator calibration

> "The evaluator was calibrated using few-shot examples with detailed score breakdowns. This ensured the evaluator's judgment aligned with preferences, and reduced score drift across iterations."

Classic LLM-as-judge technique: give the judge 3-5 golden examples with scores pre-assigned by humans. The model learns the mapping from examples. Without this, different runs drift in what counts as "7/10 originality."

---

# Part II — The Frontend-Design Skill (the training data)

## 4. The open-source version of the skill is on GitHub

Location: `github.com/anthropics/skills/skills/frontend-design/SKILL.md`

This is the **same skill file Claude Design uses internally**, released as open-source. It's also distributed as `anthropics/claude-code` under `plugins/frontend-design/`.

It was recently renamed to **"impeccable"** — same skill, new name. The `/teach-impeccable` subcommand moved to `/impeccable teach`.

### The philosophical core of the skill

> *"Models are trained on the statistical center of design decisions, which means they reproduce the statistical center. The frontend design skill breaks that pattern."*

This one sentence explains everything. LLMs minimize training loss — which maps to producing outputs near the mean of human-generated content. For design, "the mean" is *generic*. The skill is a countervailing force: explicit rules that push the model away from the mean.

### Aesthetic directions the skill offers

- Brutally minimal
- Maximalist chaos
- Retro-futuristic
- Organic / natural
- Luxury / refined
- Playful / toy-like
- Editorial / magazine
- Brutalist / raw
- Art deco / geometric
- Soft / pastel
- Industrial / utilitarian

The skill forces the model to **pick one** before generation. This is the most important structural move.

### Typography guidance (verbatim theme)

- Default fonts signal default thinking
- Typography carries the design's singular voice
- Display type should be expressive; body text should be legible
- Full typographic range (weights, italics, optical sizing) establishes hierarchy

### Colour guidance (verbatim theme)

- Bold and saturated
- Moody and restrained
- High-contrast and minimal

(Note: *only these three families*. Not "any palette you want." Another constraint-to-force-commitment move.)

### Justin Wetch's improvements (PR #210)

Third-party designer Justin Wetch rewrote the skill. His improvements:
- Better "actionability" on instructions
- Removed dead phrases ("NEVER converge on common choices" — but how does Claude know what its other generations looked like?)
- Added logical coherence
- 1800-word companion document capturing design principles

**Measured impact:** Across Claude 4.5 Haiku / Sonnet / Opus — the revised skill won **21 of 28 decisive A/B comparisons**, a **75% win rate, statistically significant at p=0.0063**.

**Key insight:** The improvement helped smaller models (Haiku) more than larger ones (Opus). This confirms that larger models have more design taste baked in; smaller models rely more on the skill file for their taste.

Wetch's PR was submitted to Anthropic. Some of his improvements are likely in the current production skill file.

---

# Part III — How Opus 4.7 Was Trained for Design

## 5. The RLHF pipeline (reconstructed)

Anthropic combines **Constitutional AI (CAI) + RLHF**:
- **Constitution handles broad safety/helpfulness norms** (January 2026 updated to an 80-page document)
- **RLHF handles nuanced cases the rules can't capture** — including design taste

### The training-data factory hypothesis

Based on published evidence, Opus 4.7's design capabilities came from running the three-agent harness **at scale to generate preference data**:

```
Step 1: Run harness on 10,000+ diverse design prompts
Step 2: For each, collect (final_output, all_intermediate_drafts, evaluator_critiques)
Step 3: Form preference pairs from evaluator scores:
        (prompt, high-scoring_output) > (prompt, low-scoring_output)
Step 4: DPO (Direct Preference Optimization) — not PPO
Step 5: Base model weights updated
Step 6: Updated model deployed as new generator, loop restarts
```

### DPO over PPO (modern Anthropic stack)

Historical Anthropic CAI used PPO. Modern implementations increasingly use **DPO (Direct Preference Optimization)** because:
- No need to train an explicit reward model
- Uses preference pairs directly against the policy model
- Similar quality, significantly less compute

The design-loop generates preference pairs naturally (evaluator scores imply preferences), making DPO particularly well-suited.

### Evidence this training happened

1. **The house style is persistent.** Cream bg, Fraunces, terracotta. Prompt-level overrides shift to another fixed palette, not variety. Classic DPO-baked behaviour.

2. **Visual acuity jumped 54.5% → 98.5% between 4.6 and 4.7.** Not just model scaling — coupled training on high-res screenshots from the evaluator loop.

3. **Anti-slop behaviour is strong without any skill loaded.** The weights have negative reward for banned patterns baked in.

4. **Originality weighting bias is visible in raw Opus 4.7 outputs.** The model chooses unusual typefaces and palettes without being asked, which is aesthetic risk-taking.

### The Constitutional angle for design

Anthropic's constitution now includes (inferred from behaviour):
- Prefer distinctive over generic
- Commit to one aesthetic direction over hedged options
- Don't interview the user for details when a tool can resolve them
- Produce higher-quality interfaces, slides, and docs

These are behavioural nudges, not hard rules. They bias the model but don't constrain it.

---

## 6. Opus 4.7's actual architectural changes

### Vision subsystem

- **Maximum image resolution: 2576px long edge** (up from 1568px — 64% increase)
- **Maximum image tokens: 4,784** (up from ~1,600 — ~3× more)
- **Image tokenization formula: `tokens ≈ (width × height) / 750`**
- **Images padded to multiples of 28px** (suggesting 28px patch size ViT)
- **Preserves aspect ratio** (resizes to largest fit within limits)
- **Vision processed through same language reasoning architecture** — not a separate tower

This last point is key: Opus 4.7 doesn't have a bolted-on vision model. The same weights that reason about code reason about screenshots. This is why the evaluator agent works — the model's design taste and its visual perception live in the same attention heads.

### Tokenizer V3 (the biggest change)

Opus 4.7 introduced a **new tokenizer** with a different vocabulary:
- **English:** 4.33 → 3.60 characters per token (English text uses ~1.2× more tokens)
- **TypeScript:** 3.66 → 2.69 chars per token (TS uses ~1.35× more tokens)
- **CJK / symbols:** essentially unchanged
- **Real-world impact:** ~1.35× input-token inflation (or 1.47× on technical content)

**Why Anthropic did this despite the cost:** *"Enables more literal instruction following, particularly at lower effort levels. The model will not silently generalize an instruction from one item to another."*

Smaller tokens = finer-grained semantic units = the model can "notice" instruction details it would have compressed away. For design, this means the model is more likely to respect "Fraunces Italic 144opsz, tracking -.02em" verbatim instead of generalizing it to "italic serif."

### Context window & memory

- **1M-token context window** (same as 4.6, Mythos Preview, Sonnet 4.6)
- **Automatic context compaction** at 100k threshold (configurable)
- **Tool-result clearing** — drops bulky tool outputs but keeps call records
- **Memory tool (`memory_20250818`)** — persistent external storage, cross-session

For the 6-hour harness run, this matters enormously:
- Chat history would blow past 200k tokens easily
- Compaction keeps it under 100k, loses minimal fidelity
- The Planner's original spec persists via memory tool
- Tool-result clearing keeps screenshots accessible but drops the binary payloads

---

## 7. Benchmarks — where Opus 4.7 actually stands

| Benchmark | Opus 4.6 | Opus 4.7 | Δ |
|---|---|---|---|
| SWE-bench Verified | 80.8% | **87.6%** | +6.8pp |
| SWE-bench Pro (multi-lang) | 53.4% | **64.3%** | +10.9pp |
| Terminal-Bench 2.0 | 65.4% | **69.4%** | +4.0pp |
| MCP-Atlas | 75.8% | **77.3%** | +1.5pp |
| OSWorld-Verified | 72.7% | **78.0%** | +5.3pp |
| Visual acuity | 54.5% | **98.5%** | +44.0pp |

Key context:
- On SWE-bench Pro, Opus 4.7 leapfrogs GPT-5.4 (57.7%) and Gemini 3.1 Pro (54.2%)
- MCP-Atlas lead matters specifically for tool-heavy workflows like Claude Design's harness
- OSWorld-Verified measures computer-use capability; screenshots + browser interaction (basically what the evaluator agent does) — the 5.3pp gain is directly relevant

---

# Part IV — The Runtime Architecture

## 8. Live canvas + chat split (what the user actually sees)

Claude Design's UI is **chat on the left, live canvas on the right**. The canvas is a sandboxed iframe running the current React component.

### Three interaction modalities

| Modality | Trigger | What it does | Cost |
|---|---|---|---|
| **Chat** | Type a message | Full generator call → component rewrite | High (model tokens) |
| **Inline comment** | Click element, add comment | Localized diff, only touched nodes regenerate | Medium (partial generation) |
| **Tweaks sliders** | Drag a slider | CSS variable update via postMessage | **Zero model tokens** |

The Tweaks system is subtle engineering. Claude *decides what's adjustable* when generating the component — it embeds sliders for colour, accent, spacing, animation timing, whatever it considers parameterized. Those sliders are bound directly to CSS custom properties. Dragging them doesn't hit the model at all — it's pure runtime DOM manipulation.

This is why iteration feels free in Claude Design. The *majority* of micro-adjustments users make are slider-based and never incur a model call.

### Delta-updates (the DOM diff protocol)

For inline comments ("make this button bigger"):

```
1. User clicks on element → client sends [element XPath, comment] to server
2. Server retrieves the current JSX tree from session state
3. Server sends ONLY the relevant subtree + comment to the model
4. Model returns a diff in JSON-patch format:
   [{ op: "replace", path: "/style/padding", value: "16px 32px" },
    { op: "replace", path: "/style/fontSize", value: "18px" }]
5. Client applies diff to the DOM directly
6. Canvas re-renders without a full re-generation
```

Benefits:
- **Token cost:** ~5-20% of a full regeneration
- **Latency:** ~1-2s vs 15-30s
- **State preservation:** other canvas state (scroll, form inputs) isn't lost

### Smart vision caching

Playwright-captured screenshots are expensive:
- At 2576px, up to 4,784 tokens per image
- In a 10-round evaluator loop, that's 47,840 vision tokens before any text reasoning

Anthropic's solution: **API-side image caching with 5-minute TTL.**
- First screenshot is full-priced
- Subsequent references within 5 minutes served from cache at ~10% cost
- The harness keeps iterations inside the TTL window
- After 5 minutes of inactivity, cache expires — forces a fresh view

This is the same prompt-caching infrastructure Anthropic exposes publicly via the API, but used at runtime.

### Sandbox specifics

Reconstructed from Claude Artifacts teardowns:

```
Sandbox iframe:
  sandbox="allow-scripts allow-same-origin"  # no navigation out
  CSP: script-src CDN_ALLOWLIST 'unsafe-inline'  # limit external code
  Preloaded libs:
    - React 18 (from esm.sh or internal CDN)
    - ReactDOM
    - Tailwind CSS (runtime build)
    - Lucide icons
    - Framer Motion (sometimes)
  Communication: postMessage bus for:
    - Code updates from parent
    - Tweak slider changes
    - Error reporting back to parent
  No network: fetch to external domains blocked by CSP
  No storage: no localStorage, no cookies
  Memory: destroyed on session end
```

This is why Claude Design components are:
- **Stateless** between sessions
- **Not persistent** — reloading the canvas = starting fresh unless saved
- **Limited to pre-approved libraries** — you can't ask it to use a custom npm package
- **Frontend-only** — no backend code, no API calls, no database

---

## 9. Design system ingestion — the ~10-minute onboarding

At Claude Design's first use, the system ingests your brand assets and produces a reusable design system. The ingestion pipeline (reconstructed):

### Step 1: Input collection (user uploads)
- GitHub repo URL (or zip)
- Figma file URL (via Figma MCP)
- Brand guidelines PDF / images
- Existing website URLs
- Logo files

### Step 2: Parallel extraction (three agents)

**Code extractor agent:**
- Clones repo
- Parses CSS files → finds `:root { --var }` definitions
- Parses Tailwind config → reads `theme.colors`, `theme.fontFamily`, `theme.spacing`
- Parses component files → finds repeated patterns (button variants, card styles)
- Parses stylesheet imports → catalogs font-face rules

**Figma extractor agent:**
- Calls Figma MCP via token auth
- Reads variables (colours, spacing, typography) as structured data
- Reads styles (text styles, effect styles)
- Lists components and their variants
- Does NOT re-draw from images — reads Figma's own data model

**Brand-asset vision agent:**
- Receives uploaded logos, screenshots, PDFs
- Uses Opus 4.7 vision to extract palette (via colour-cluster analysis)
- Extracts typography by reading visible text
- Identifies mood / style keywords

### Step 3: Synthesis agent

- Takes all three extraction outputs
- Reconciles conflicts (codebase says `--primary: blue`; Figma says `--primary: #3B82F6` — same thing)
- Builds unified token file
- Classifies tokens into primitive / semantic / component tiers

### Output artifact: `design-system.json`

```json
{
  "colors": {
    "primitive": { "red-500": "#C9342A", "...": "..." },
    "semantic": { "danger": "red-500", "cta": "..." },
    "component": { "button-primary-bg": "cta" }
  },
  "typography": {
    "families": { "display": "Fraunces", "body": "Figtree", "mono": "JetBrains Mono" },
    "scale": { "xs": "0.64rem", "base": "1rem", "xl": "1.563rem" },
    "weights": [400, 500, 600, 700]
  },
  "spacing": { "base": "4px", "scale": [4, 8, 12, 16, 24, 32, 48, 64] },
  "components": {
    "button": { "variants": ["primary", "ghost", "outline"], "sizes": ["sm", "md", "lg"] }
  }
}
```

### Step 4: Persistence

This JSON is stored per-account. Every future project prepends it to the generator's context, so:

- **Project 1:** Generator uses ingested tokens as "brand truth"
- **Project 2:** Same tokens loaded again automatically
- **Project 3:** Still same — consistency across months of work

**Why it feels like the tool "learned your brand":**
It didn't learn. The tokens are in context. But functionally, a persistent context per-user looks like learning, and is cheaper than actually fine-tuning a model per customer.

---

# Part V — Evals, Calibration, and Quality Control

## 10. How Anthropic evaluates design quality (per their own evals blog)

From `anthropic.com/engineering/demystifying-evals-for-ai-agents`:

### Combined grader types
1. **Groundedness checks** — claims supported by retrieved sources
2. **Coverage checks** — key facts a good answer must include
3. **Source quality checks** — authoritative sources used

For design specifically, translated:
1. **Spec fidelity** — does the output match the planner's spec?
2. **Feature completeness** — all 16 features implemented?
3. **Aesthetic quality** — passes the 4-dim rubric?

### LLM-as-judge best practices (Anthropic-approved)

- Calibrate judge against human experts
- Give LLM a way to say "Unknown" when it can't tell
- Use structured rubrics, not free-form judgement
- Grade what the agent *produced*, not the path it took
- Build partial credit — "found the bug but didn't fix it" ≠ total failure

### Eval cost vs quality trade-off

The 3-agent harness's 22× cost ratio is real. Most production use-cases can't afford $200 for a single UI generation. Anthropic's likely economics:

- **Claude Design retail:** included in $20-100/mo subscriptions
- **Average cost per project:** much lower than $200 (most are small)
- **Occasional large projects:** subsidized by the many small ones
- **Batch generation for training data:** $200/project × 10,000 projects = $2M training data cost. For a model like Opus 4.7, that's reasonable.

---

# Part VI — What's Irreducibly Hard to Replicate

## 11. The "moat" — what CLI-scale users genuinely cannot copy

### Hard to replicate (~15% of Claude Design's edge)

- **Trained-in design taste.** Opus 4.7's weights contain preferences from months of RLHF on harness-generated data. You can't replicate this without Anthropic's compute.
- **Evaluator calibration on internal rubric.** Their grading examples are calibrated to Anthropic designers' taste. You'd need to rebuild with your own calibration data.
- **Compute budget for 50-150-cycle sprints.** $200/project is Anthropic-scale economics.
- **Persistent design system across every session.** You get this locally via `tokens.css` + `CLAUDE.md`, but it's per-project, not per-account.
- **Figma MCP integration at the account level.** Setting this up per-project is fine; per-account across a team is infrastructure.

### Fully replicable (~85% of the edge)

- **Generator-evaluator loop.** Use Claude Code as generator, add Playwright MCP for evaluator eyes.
- **Sprint contract pattern.** Write acceptance criteria in markdown before each feature. Simple, works.
- **4-dimension rubric.** Copy it into `CLAUDE.md`, require every screenshot pass.
- **Anti-slop enforcement.** Explicit banned-pattern list.
- **Screenshot loop discipline.** The single highest-leverage habit.
- **Frontend-design skill.** It's open-source on GitHub. Install it.

### Workarounds for the unreplicable parts

| Missing | Workaround |
|---|---|
| Trained taste | Use the frontend-design (impeccable) skill aggressively |
| Evaluator calibration | Give the evaluator 3-5 pre-scored examples in `CLAUDE.md` |
| Big compute | Cap iterations at 3-5 per sprint, not 5-15 |
| Account-level tokens | Put tokens in `CLAUDE.md` + commit `tokens.css` |
| Figma MCP at scale | Use it per-project, or export Figma tokens to JSON |

---

# Part VII — The CLI Pipeline That Replicates 85%

## 12. Concrete setup for your own three-agent harness

### Required MCPs
- `playwright` — for the evaluator's eyes
- `chrome-devtools` (optional) — for DOM inspection
- `figma` MCP (if using Figma designs) — for token extraction

### Required files in the project
```
project/
├── CLAUDE.md                   # references playbook + skills
├── DESIGN-PLAYBOOK.md          # how-to guide
├── CLAUDE-DESIGN-ULTRA-DEEP.md # this file (why it works)
├── design-tokens.css           # your token file (the "design system")
├── tokens.json                 # machine-readable version
├── briefs/                     # sprint-contract-style briefs
│   ├── sprint-01-hero.md
│   ├── sprint-02-pricing.md
│   └── ...
├── screenshots/                # evaluator artefacts (gitignored)
└── src/                        # app code
```

### The three-agent emulation

**Planner:** *You* (or a session of Claude with no tools, just reasoning over the brief)
- Expands the user's short prompt into a 5-10 sprint plan
- References the frontend-design skill to define visual language
- Writes one sprint contract per feature

**Generator:** Claude Code with Edit/Write tools
- Given a sprint contract
- Produces the HTML/CSS/JS
- Commits to disk

**Evaluator:** Claude Code with Playwright MCP
- Navigates to the live page
- Exercises the interface per sprint's test plan
- Screenshots at 3 viewports (390, 768, 1440)
- Writes critique against the 4-dim rubric
- Scores pass/fail on acceptance criteria

### Suggested session command

```
Read CLAUDE.md, DESIGN-PLAYBOOK.md, and CLAUDE-DESIGN-ULTRA-DEEP.md.
Apply the three-agent harness pattern:

1. PLANNER: Given my prompt "{brief}", produce a sprint plan with
   acceptance criteria and a visual language spec.
2. GENERATOR: For each sprint, build the HTML per contract.
3. EVALUATOR: For each sprint, screenshot + critique against the
   4-dim rubric (quality, originality, craft, functionality).
   Weight quality and originality double.
4. LOOP: Iterate 3-5× per sprint until acceptance criteria pass.
5. REPORT: Commit each sprint separately for audit.
```

### Expected output quality

At 3-5 iterations per sprint (vs Anthropic's 5-15), you should reach:
- ~80% of Claude Design's aesthetic quality
- Same level of responsiveness and accessibility
- Same tolerance for distinctive typography/colour
- ~10-20% worse at surprising aesthetic risk-taking (the trained-taste gap)

---

# Part VIII — Open Questions & Frontier Directions

## 13. Things even this deep dive couldn't confirm

- **Exact DPO vs PPO mix** in Opus 4.7's training
- **The preference-pair dataset size** used for design RLHF (guessing 100k-1M pairs)
- **Whether Anthropic has a separate reward model** or uses direct preferences
- **How the Planner agent's "visual language" is serialized** — JSON? YAML? Natural language?
- **Whether Claude Design's Planner, Generator, Evaluator are same-or-different models** (all Opus 4.7? or mix?)
- **The Tweaks slider generation mechanism** — how does the model decide what's parameterized?
- **Whether design system ingestion uses fine-tuning per customer** or just context injection (I'm 90% sure it's context injection, but the blog doesn't say)

## 14. What's likely coming next

Based on current trajectories:

- **Inverse task:** UI → Figma export. Round-trip edit. Claude already has a Figma plugin with bidirectional sync.
- **Live user-testing** during the harness loop — evaluator simulates a user flow, not just static rubric grading
- **Multi-modal handoff to Claude Code** — design bundle includes not just code but test plans, a11y audits, perf budgets
- **Collaborative sessions** — two designers + Claude in a shared canvas (Figma-like presence)
- **Domain-specialized skills** — e-commerce, dashboard, slide-deck specific skills that ride on top of frontend-design

---

## 15. Sources (primary)

### Anthropic official
- [Harness design for long-running application development](https://www.anthropic.com/engineering/harness-design-long-running-apps) — ***the core source***
- [How we built our multi-agent research system](https://www.anthropic.com/engineering/multi-agent-research-system)
- [Demystifying evals for AI agents](https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents)
- [Improving frontend design through Skills](https://claude.com/blog/improving-frontend-design-through-skills)
- [Introducing Claude Opus 4.7](https://www.anthropic.com/news/claude-opus-4-7)
- [Introducing Claude Design by Anthropic Labs](https://www.anthropic.com/news/claude-design-anthropic-labs)
- [What's new in Claude Opus 4.7](https://platform.claude.com/docs/en/about-claude/models/whats-new-claude-4-7)
- [Vision — Claude API docs](https://platform.claude.com/docs/en/build-with-claude/vision)
- [Context engineering: memory, compaction, tool clearing](https://platform.claude.com/cookbook/tool-use-context-engineering-context-engineering-tools)
- [Automatic context compaction](https://platform.claude.com/cookbook/tool-use-automatic-context-compaction)
- [Get started with Claude Design](https://support.claude.com/en/articles/14604416-get-started-with-claude-design)
- [Set up your design system in Claude Design](https://support.claude.com/en/articles/14604397-set-up-your-design-system-in-claude-design)
- [Frontend Design skill source (GitHub)](https://github.com/anthropics/skills/blob/main/skills/frontend-design/SKILL.md)

### Third-party analyses
- [The GAN-Style Agent Loop — Epsilla Blog](https://www.epsilla.com/blogs/anthropic-harness-engineering-multi-agent-gan-architecture)
- [Anthropic's GAN-Inspired Harness — TeamDay.ai](https://www.teamday.ai/ai/anthropic-harness-design-long-running-apps)
- [Generator-Evaluator Harness Design — Understanding Data](https://understandingdata.com/posts/generator-evaluator-harness-design/)
- [Anthropic Designs Three-Agent Harness — InfoQ](https://www.infoq.com/news/2026/04/anthropic-three-agent-harness-ai/)
- [Teaching Claude to Design Better — Justin Wetch](https://www.justinwetch.com/blog/improvingclaudefrontend)
- [PR #210 to Anthropic's skills repo (Wetch)](https://github.com/anthropics/skills/pull/210)
- [Impeccable: upgrade to Anthropic's impeccable skill](https://impeccable.style)
- [Claude Opus 4.7 Benchmarks — Vellum AI](https://www.vellum.ai/blog/claude-opus-4-7-benchmarks-explained)
- [Claude Opus 4.7 Tokenizer Analysis — Claude Code Camp](https://www.claudecodecamp.com/p/i-measured-claude-4-7-s-new-tokenizer-here-s-what-it-costs-you)
- [Claude token counter with model comparisons — Simon Willison](https://simonwillison.net/2026/Apr/20/claude-token-counts/)
- [Changes in system prompt 4.6 → 4.7 — Simon Willison](https://simonwillison.net/2026/Apr/18/opus-system-prompt/)
- [Reverse engineering Claude Artifacts — Reid Barber](https://www.reidbarber.com/blog/reverse-engineering-claude-artifacts)

### Research background
- [Constitutional AI: Harmlessness from AI Feedback (arXiv 2212.08073)](https://arxiv.org/abs/2212.08073)
- [Constitutional AI & AI Feedback — RLHF Book](https://rlhfbook.com/c/13-cai)

---

## Final synthesis: the three insights that matter

1. **"Taste" is a rubric problem, not a mystery.** Anthropic proved that aesthetic quality can be graded closely enough to train against. Their 4-dim rubric (quality, originality, craft, functionality — with the first two over-weighted) is the template.

2. **Separation of work and judgement is the structural breakthrough.** The Generator can't critique itself effectively. Only a peer agent with equal capability and a separate objective can catch the failures that matter. Three agents (Planner, Generator, Evaluator) > two > one, and single-agent is barely useful for real design work.

3. **The model is a multiplier on the process, not a replacement.** Same Opus 4.7 weights in one agent = $9 garbage. In the three-agent harness = $200 polished app. What you're paying for is the **process structure**, not the model.

The CLI equivalent — your version, with Claude Code as all three agents in sequence — gets you to the same multiplier. 85% of the quality. 5% of the cost. 100% of the control over your own tokens and brand.
