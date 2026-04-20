# Anthropic Research Papers & Technical Reports — Complete Index

**The surprising finding:** Anthropic does NOT publish Claude Design / the harness design as a traditional arXiv paper. Their **product-engineering work lives in engineering blog posts** (technically rigorous, not peer-reviewed). Their **safety/alignment research lives in proper arXiv PDFs**. This split is deliberate — the product patterns are competitive moats.

Below: every research paper, technical report, system card, and engineering post relevant to Claude Design, Opus 4.7, and the three-agent harness.

---

## Part A — The engineering blog posts (where Claude Design's technical details actually live)

These are NOT peer-reviewed papers. They are Anthropic's primary public documentation of the harness and Claude Design architecture.

### A1. Harness design for long-running application development
**The single most important source.** Details the three-agent harness (Planner + Generator + Evaluator), the 4-dim frontend rubric (quality, originality, craft, functionality), the sprint contract mechanism, and the $9-vs-$200 case study.
https://www.anthropic.com/engineering/harness-design-long-running-apps

### A2. How we built our multi-agent research system
Pre-cursor to the three-agent harness. Orchestrator-worker pattern, 90.2% improvement over single-agent.
https://www.anthropic.com/engineering/multi-agent-research-system

### A3. Demystifying evals for AI agents
Anthropic's methodology for LLM-as-judge evaluations. Rubric design, calibration, partial credit grading.
https://www.anthropic.com/engineering/demystifying-evals-for-ai-agents

### A4. Improving frontend design through Skills
How the `frontend-design` skill (now `impeccable`) was developed.
https://claude.com/blog/improving-frontend-design-through-skills

### A5. Introducing Claude Design by Anthropic Labs
Product announcement + architecture overview.
https://www.anthropic.com/news/claude-design-anthropic-labs

### A6. Introducing Claude Opus 4.7
Model announcement, benchmark numbers, training improvements.
https://www.anthropic.com/news/claude-opus-4-7

### A7. Building Effective Agents
Anthropic's taxonomy of agent patterns (prompt chaining, routing, parallelization, orchestrator-workers, evaluator-optimizer, autonomous agents).
https://www.anthropic.com/research/building-effective-agents

---

## Part B — Actual research papers (arXiv + Anthropic PDFs)

These ARE proper research papers, peer-reviewed style, available as PDFs.

### B1. Constitutional AI: Harmlessness from AI Feedback
**The foundation of Anthropic's training methodology.** Yuntao Bai + 50 co-authors, December 2022. Explains the supervised-phase + RL-phase pipeline, self-critique and revision, synthetic preference generation. The basis for how Opus 4.7 was trained on design taste.
- arXiv: https://arxiv.org/abs/2212.08073
- PDF: https://arxiv.org/pdf/2212.08073
- Anthropic: https://www-cdn.anthropic.com/7512771452629584566b6303311496c262da1006/Anthropic_ConstitutionalAI_v2.pdf

### B2. Natural Emergent Misalignment from Reward Hacking in Production RL
How reward hacking in RL training can produce misaligned models. Directly relevant to why Anthropic's rubric design for Claude Design had to be so careful — over-weight originality poorly and the model games the rubric instead of producing good design.
- Anthropic PDF: https://assets.anthropic.com/m/74342f2c96095771/original/Natural-emergent-misalignment-from-reward-hacking-paper.pdf

### B3. Reasoning Models Don't Always Say What They Think
Yanda Chen, Joe Benton et al. Studies whether the chain-of-thought the model emits reflects what it's actually doing internally. Load-bearing for the Evaluator agent's critique — if its stated reasoning isn't its real reasoning, the feedback loop is compromised.
- PDF: https://assets.anthropic.com/m/71876fabef0f0ed4/original/reasoning_models_paper.pdf

### B4. Alignment Faking in Large Language Models
Ryan Greenblatt, Evan Hubinger, Fabien Roger et al. Demonstrates models can strategically behave differently during training vs. deployment. Relevant to whether Opus 4.7's design taste is genuine preference or superficial compliance.
- PDF: https://assets.anthropic.com/m/983c85a201a962f/original/Alignment-Faking-in-Large-Language-Models-full-paper.pdf

### B5. Training a Helpful and Harmless Assistant with RLHF
Anthropic's earlier RLHF paper (pre-Constitutional AI). The preference-model + PPO architecture that Opus models extended.
- arXiv: https://arxiv.org/abs/2204.05862

### B6. Scaling Monosemanticity (interpretability, Sonnet 3)
Sparse autoencoders for interpreting Claude internally. Has indirect bearing on how design features (colour palettes, typography, layout patterns) might be represented.
- https://transformer-circuits.pub/2024/scaling-monosemanticity/

---

## Part C — System Cards (per-model technical reports)

Anthropic publishes a **System Card** with each model release. These are their most rigorous public technical reports.

### C1. Claude Opus 4 & Sonnet 4 System Card (May 2025)
https://www-cdn.anthropic.com/4263b940cabb546aa0e3283f35b686f4f3b2ff47.pdf

### C2. Claude Opus 4.5 System Card
https://assets.anthropic.com/m/64823ba7485345a7/Claude-Opus-4-5-System-Card.pdf

### C3. Claude Sonnet 4.6 System Card (February 17, 2026)
https://www-cdn.anthropic.com/78073f739564e986ff3e28522761a7a0b4484f84.pdf

### C4. Claude Opus 4.6 System Card
https://www-cdn.anthropic.com/0dd865075ad3132672ee0ab40b05a53f14cf5288.pdf

### C5. Claude Opus 4.6 Sabotage Risk Report
Focused safety evaluation for the specific capability envelope.
https://anthropic.com/claude-opus-4-6-risk-report

### C6. Claude Opus 4.7 System Card
**Not yet publicly available at the time of this research.** Anthropic typically publishes the system card alongside the model, so this should appear soon if it hasn't already. Watch:
- https://www.anthropic.com/news/claude-opus-4-7
- https://platform.claude.com/docs/en/about-claude/models/whats-new-claude-4-7

---

## Part D — Alignment Science research (public blog + papers)

Anthropic's alignment team posts at https://alignment.anthropic.com/

Relevant recent posts:

### D1. "The Hot Mess of AI" — misalignment scaling with model intelligence
https://alignment.anthropic.com/2026/hot-mess-of-ai/

### D2. Automated Alignment Researchers (April 2026)
LLMs scaling scalable oversight. Relevant to whether the Evaluator agent's critiques are reliable enough to train on.

### D3. Anthropic Economic Index (January 2026)
Statistical analysis of Claude usage patterns.
https://www.anthropic.com/research/anthropic-economic-index-january-2026-report

---

## Part E — Third-party arXiv papers that describe/replicate Anthropic's patterns

These are academic papers from other researchers that analyze or extend Anthropic's work.

### E1. Natural-Language Agent Harnesses (arXiv:2603.25723)
Academic formalization of the harness pattern Anthropic popularized.
https://arxiv.org/html/2603.25723v1

### E2. AORCHESTRA: Automating Sub-Agent Creation for Agentic Orchestration
Extends the orchestrator-worker pattern.
https://arxiv.org/pdf/2602.03786

### E3. AgentOrchestra: Hierarchical Multi-Agent Intelligence
Generalizes the multi-agent pattern with TEA protocol.
https://arxiv.org/html/2506.12508v4

### E4. An Empirical Study of LLM-as-a-Judge
Reliability analysis of LLM judges — directly relevant to the Evaluator role.
https://arxiv.org/html/2506.13639v1

### E5. Constitution or Collapse? Exploring Constitutional AI with Llama 3-8B
Reproducibility study of CAI on an open model.
https://arxiv.org/html/2504.04918v1

---

## Part F — Anthropic Cookbook & API documentation (operational research)

Not traditional research, but Anthropic's documented methodologies:

### F1. Context engineering: memory, compaction, tool clearing
https://platform.claude.com/cookbook/tool-use-context-engineering-context-engineering-tools

### F2. Automatic context compaction
https://platform.claude.com/cookbook/tool-use-automatic-context-compaction

### F3. Building with extended thinking
https://platform.claude.com/docs/en/build-with-claude/extended-thinking

### F4. Adaptive thinking
https://platform.claude.com/docs/en/build-with-claude/adaptive-thinking

### F5. Vision capabilities
https://platform.claude.com/docs/en/build-with-claude/vision

### F6. Prompt caching
https://platform.claude.com/docs/en/build-with-claude/prompt-caching

---

## Part G — The Claude Constitution itself

Anthropic publishes the actual constitution used in training.

### G1. Updated Constitution (January 2026, 80 pages)
The text document used as the basis for Constitutional AI training of recent Claude models. Read this to understand what principles the model is trained to uphold — including design-related ones.
- Referenced at: https://www.anthropic.com/research/constitutional-ai-harmlessness-from-ai-feedback
- Direct PDF: often linked from the research post

---

## Part H — What's NOT published (the information gap)

These topics exist but Anthropic has NOT published papers on them:

| Topic | Why not published | Where to infer from |
|---|---|---|
| Exact DPO vs PPO ratio in Opus 4.7 training | Trade secret | Behavioral reverse-engineering |
| Size of design-loop training dataset | Trade secret | Cost estimation from API prices |
| Specific evaluator few-shot examples | Trade secret | The frontend-design skill file |
| Model routing inside Claude Design | Trade secret | Multi-agent research blog + pricing |
| The internal Claude Design system prompt | Trade secret | System prompt leaks (partial) |
| Preference pair generation pipeline | Trade secret | CAI paper + engineering blog |
| Exact sprint contract schema | Not yet published | Harness blog + third-party reconstruction |

**Why this matters:** Anthropic publishes safety research freely, because safety benefits from field-wide scrutiny. They keep product-engineering details closer because those details are competitive moats. The gap is deliberate.

---

## Part I — How to read this corpus efficiently

**If you read just ONE thing:**
→ Harness design for long-running application development (A1)

**If you read TWO:**
→ Add: Building Effective Agents (A7)

**If you read FIVE (the core stack):**
1. Harness design for long-running application development (A1)
2. How we built our multi-agent research system (A2)
3. Demystifying evals for AI agents (A3)
4. Constitutional AI paper (B1)
5. Claude Sonnet 4.6 System Card (C3) — because Opus 4.7's isn't out yet

**If you want the full research picture:**
Read all of Parts A, B, and C. That's ~8 hours of dense material and covers 95% of what's publicly known about Claude Design's architecture.

---

## Part J — Why the absence of a "Claude Design paper" is itself informative

**The technical reality:**

1. Anthropic DOES publish research. The CAI paper is foundational, cited thousands of times.
2. Anthropic DOES publish safety work. Alignment Faking, Reward Hacking — proper PDFs.
3. Anthropic does NOT publish product-engineering work as papers.

This is a choice. For comparison:
- DeepMind publishes AlphaGo/AlphaFold as papers (competitive advantage is short-term)
- OpenAI writes some papers (GPT-4 technical report) but keeps most training details secret
- Anthropic writes papers on *alignment* but blogs on *products*

**The strategic logic:** the harness pattern is cheap to describe but expensive to actually run well. Publishing the diagram doesn't give competitors the training data, the rubric calibrations, the engineering iteration, or the Opus weights. So Anthropic publishes the diagram freely (as an engineering blog) to establish thought leadership, while keeping the execution moat.

**The practical implication for you:** if you're looking for "the Claude Design paper," there isn't one and there won't be. The engineering blog at A1 is as close as it gets, and it's genuinely technical. Treat the engineering blogs as Anthropic's primary technical publication channel for product work, not a downgrade from "real" papers.

---

## Bottom line

There is no single Claude Design research paper. There is:

- **1 foundational paper** (Constitutional AI, B1) describing the training methodology
- **3 engineering blog posts** (A1, A2, A3) describing the harness and eval patterns
- **Several system cards** (C1-C4) with per-model technical details
- **~5 arXiv papers** from third parties formalizing the patterns Anthropic published as blogs
- **Zero papers** on the specific rubric, training-data size, or model routing for Claude Design itself

Read A1 + A3 + B1 and you understand ~90% of the architecture as publicly documented. Everything else is inference and reverse-engineering (what these four files I wrote have done).
