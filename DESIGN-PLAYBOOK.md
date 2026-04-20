# DESIGN-PLAYBOOK.md

**Purpose:** Drop this file into any project to get Claude-Design-level visual output from Claude Code via CLI. Reference it at the start of any new session with:

> "Read DESIGN-PLAYBOOK.md and follow it for all UI work in this project."

Or — better — copy its contents into your project's `CLAUDE.md` so it loads automatically every session.

---

## 1. The pipeline (non-negotiable)

Every UI task follows this loop. Skipping steps is why output looks AI-generated.

```
1. BRIEF        — user describes intent in detail (§3)
2. COMMIT       — pick ONE aesthetic direction, lock tokens (§4)
3. BUILD        — write the HTML/JSX in a single file
4. SERVE        — run a local HTTP server so the browser can load it
5. SCREENSHOT   — Playwright MCP captures desktop + mobile
6. CRITIQUE     — read the screenshot, list visible issues (§7)
7. PATCH        — fix highest-priority issues via Edit
8. RE-LOOP      — screenshot again, repeat 6-8 until visual matches brief
9. MOBILE PASS  — resize to 390×844, verify responsive breakpoints
```

**Rule:** Never mark UI work "done" without at least one screenshot → critique → patch cycle. One-shot generation is the #1 cause of AI-slop output.

---

## 2. Setup requirements (first-time in a project)

**MCP servers (required for the screenshot loop):**
- `playwright` MCP — primary "eyes"
- `chrome-devtools` MCP — optional, for DOM inspection

**Tools assumed available:**
- `python3 -m http.server` — for local file serving (file:// URLs are blocked by Playwright)
- A writable working directory

**Project structure (recommended):**
```
project/
├── CLAUDE.md                 # loads this playbook's rules
├── DESIGN-PLAYBOOK.md        # this file
├── design-tokens.css         # CSS variables locked at project start (§5)
├── src/                      # app code
└── screenshots/              # loop artifacts, gitignored
```

**Template commands (memorise):**
```bash
# Start server (from project root)
cd project && python3 -m http.server 8765

# Navigate + screenshot
# via Playwright MCP: browser_navigate → browser_take_screenshot(fullPage:true)

# Cache-bust if iterating
http://localhost:8765/page.html?v=N
```

---

## 3. Writing a good brief (the biggest leverage point)

**One-line prompts produce generic output.** Always require the brief to contain:

### Required sections
1. **Concept** — 2-3 sentences. What is it? What makes it distinctive?
2. **Audience & voice** — who is this for? What tone? Give 1-2 microcopy examples.
3. **Sections list** — 5-8 named sections, each with:
   - Purpose (what role it plays)
   - Specific elements (headline text, button label, image type)
   - Behaviour on hover/scroll/click
4. **Aesthetic direction** — palette (hex codes), typography (3 fonts max, named), grid, mood, texture
5. **Interaction notes** — anything that moves, updates live, or changes on hover

### Brief template (copy-paste this)

```markdown
## Concept
[2-3 sentences describing what it is and what makes it distinctive]

## Audience & voice
Audience: [who]
Voice: [describe tone]
Sample microcopy: "[one representative sentence]"

## Sections
1. **[Name]** — purpose. Elements: [headline, CTA, etc]. Behaviour: [hover/scroll/click].
2. **[Name]** — ...
...

## Aesthetic direction
- Palette: bg #XXXXXX, ink #XXXXXX, accent #XXXXXX, secondary #XXXXXX
- Typography: Display: [font], Body: [font], Mono: [font]
- Grid: [e.g. 12-col 24px gutter / center-axis symmetric / editorial asymmetric]
- Mood: [1 sentence]
- Texture: [grain / halftone / scanline / none]

## Interaction notes
- [what moves, what's live, what changes]
```

### Example good brief

> **Concept:** A nocturnal art magazine's homepage. Issues publish at 3:00 AM local time, once a month. Articles disappear at sunrise.
>
> **Voice:** Quiet, literary, slightly uncanny. Sentences trail off mid-thought. Never cheerful.
>
> **Sections:**
> 1. Masthead — wordmark left, Roman issue number right, rule below
> 2. Hero — huge italic serif ("For readers who don't sleep.") + live countdown
> 3. Tonight's Reading — 3 featured pieces with section tag, title, pull-quote, author + read-time
> 4. Archive — 6×2 month grid, tiles dim until hovered
> 5. Subscribe — italic headline, email + CTA, microcopy
> 6. Footer — colophon line, 3 link columns
>
> **Aesthetic:** Deep indigo `#0E0B1F` bg, ivory `#ECE8DC` text, dim gold `#C9A44C`, ember-red `#D45A3E` labels. Fraunces Italic display, EB Garamond body, JetBrains Mono tags. Editorial center-stack. Film grain overlay.

---

## 4. Commit to a direction (anti-slop rules)

Before writing code, state the aesthetic in 1 sentence and **lock it**. No hedging.

### DO
- Pick ONE clear direction (editorial / brutalist / Swiss grid / technical-dark / etc)
- Use characterful typography as a primary design element
- Commit to dominant colour + sharp accent (not timid, evenly-distributed palettes)
- Add atmosphere: grain, dramatic shadows, gradient meshes, textures
- Use italic / weight / scale for hierarchy, not just colour

### NEVER
- Inter, Roboto, Arial, or Space Grotesk as primary display font
- Generic SaaS blue `#3B82F6`
- Purple-on-white gradients
- Glass morphism
- Liquid blob backgrounds
- Cookie-cutter layouts (hero + 3-card grid + pricing + CTA banner)
- Half-committed aesthetics ("kinda minimal but also has some flair")

---

## 5. Design tokens starter (`design-tokens.css`)

Drop this in your project root. Every session auto-inherits these. Edit for brand.

```css
/* design-tokens.css — load in <head> of every page */

:root {
  /* Palette — REPLACE with brand */
  --bg:         #F4F1EA;   /* canvas */
  --bg-soft:    #EDE7D9;   /* surface */
  --ink:        #2A1F1A;   /* primary text */
  --ink-soft:   #5B4A40;   /* secondary text */
  --rule:       #D9CFBC;   /* borders, dividers */
  --accent:     #C5543A;   /* CTAs, emphasis */
  --accent-d:   #9C3E29;   /* accent hover */
  --accent-2:   #C89B3C;   /* secondary accent */

  /* Type — REPLACE with brand */
  --serif:      "Fraunces", "Iowan Old Style", Georgia, serif;
  --sans:       "Figtree", ui-sans-serif, system-ui, sans-serif;
  --mono:       "JetBrains Mono", ui-monospace, Menlo, monospace;

  /* Scale (modular, 1.25 ratio) */
  --fs-xs: 0.64rem;  --fs-sm: 0.8rem;  --fs-base: 1rem;
  --fs-lg: 1.25rem;  --fs-xl: 1.563rem; --fs-2xl: 1.953rem;
  --fs-3xl: 2.441rem; --fs-4xl: 3.052rem; --fs-5xl: 3.815rem;

  /* Spacing (8px base) */
  --s-1: 4px;   --s-2: 8px;   --s-3: 16px;  --s-4: 24px;
  --s-5: 32px;  --s-6: 48px;  --s-7: 64px;  --s-8: 96px;

  /* Radius */
  --r-sm: 4px;  --r-md: 8px;  --r-lg: 14px; --r-pill: 999px;

  /* Shadow (dramatic, intentional — not subtle defaults) */
  --shadow-lg: 0 1px 0 rgba(0,0,0,.04), 0 30px 60px -20px rgba(0,0,0,.22);
}

* { box-sizing: border-box; margin: 0; padding: 0; }
body { font-family: var(--sans); color: var(--ink); background: var(--bg); -webkit-font-smoothing: antialiased; }
::selection { background: var(--accent); color: var(--bg); }
```

---

## 6. Stock patterns (copy-paste building blocks)

### Grain overlay (atmosphere — use on every project)
```css
body::before {
  content: "";
  position: fixed; inset: 0; pointer-events: none; z-index: 100;
  opacity: .05; mix-blend-mode: multiply;
  background-image: url("data:image/svg+xml;utf8,<svg xmlns='http://www.w3.org/2000/svg' width='160' height='160'><filter id='n'><feTurbulence type='fractalNoise' baseFrequency='.9' numOctaves='2' stitchTiles='stitch'/><feColorMatrix values='0 0 0 0 0  0 0 0 0 0  0 0 0 0 0  0 0 0 .9 0'/></filter><rect width='100%' height='100%' filter='url(%23n)'/></svg>");
}
```

### Reveal animation (CSS-only, never fails-hidden)
```css
@keyframes reveal { from { opacity: 0; transform: translateY(24px); } to { opacity: 1; transform: none; } }
.js [data-reveal] { animation: reveal .9s cubic-bezier(.2,.7,.2,1) both; }
.js [data-reveal][data-delay="1"] { animation-delay: .08s; }
.js [data-reveal][data-delay="2"] { animation-delay: .16s; }
.js [data-reveal][data-delay="3"] { animation-delay: .24s; }
@media (prefers-reduced-motion: reduce) { .js [data-reveal] { animation: none; } }
```
```html
<script>document.documentElement.classList.add('js');</script>
```

### Infinite marquee (testimonials, logo bar)
```css
.marquee { display: flex; gap: 48px; animation: scroll 48s linear infinite; }
.marquee:hover { animation-play-state: paused; }
@keyframes scroll { to { transform: translateX(-50%); } }
/* Duplicate content 2× inside .marquee for seamless loop */
```

### Dramatic shadow (not a subtle 2px offset)
```css
.card-hero { box-shadow: 0 1px 0 rgba(0,0,0,.04), 0 30px 60px -20px rgba(0,0,0,.22), 0 8px 20px -12px rgba(197,84,58,.25); }
```

---

## 7. Critique checklist (run AFTER every screenshot)

For each screenshot, walk through this list. Don't skip.

### Layout
- [ ] Does the nav actually span the full width? (check flex-shrink bugs)
- [ ] Is anything clipped or overflowing horizontally?
- [ ] Are below-fold sections visible? (opacity-0 IntersectionObserver traps)
- [ ] Is there deliberate negative space, or accidental empty zones?

### Typography
- [ ] Are fonts loading? (no Times-New-Roman fallback)
- [ ] Is the display font doing emotional work, not just "being large"?
- [ ] Is body text legible at 14-18px? No walls of tiny text.
- [ ] Is hierarchy clear from scale alone, even in greyscale?

### Colour & contrast
- [ ] Is one colour dominant, one sharp accent visible? (not a rainbow of equal-weight colours)
- [ ] Does body text pass AA (4.5:1) against its bg?
- [ ] Are disabled / hover / focus states visually distinct?

### Atmosphere
- [ ] Is there grain, shadow, or texture — or does it look flat-default?
- [ ] Do images/illustrations feel intentional, or are they placeholder-grey blocks?

### Interaction
- [ ] Do buttons have hover states with meaningful change (not just 10% darker)?
- [ ] Do live/animated elements actually move?
- [ ] Does motion feel choreographed, or random?

### Mobile (separate pass at 390×844)
- [ ] Does nav collapse sensibly (hamburger, or hidden links, or stack)?
- [ ] Do grids collapse to 1-2 columns?
- [ ] Do touch targets hit 44px minimum?
- [ ] Does type scale down (20-30% on mobile)?

---

## 8. Common bugs & fixes (seen in the wild)

| Symptom | Root cause | Fix |
|---|---|---|
| Nav compressed to centre | `display:flex` on header + `.wrap` child shrinks to content | Remove flex from header, keep on `.wrap` |
| Large blank zone between hero and footer | IntersectionObserver never fires on fullPage screenshot; below-fold `opacity:0` stays | Use CSS `@keyframes` with `animation: ... both` instead of IO |
| "File protocol blocked" in Playwright | `file://` URLs rejected by browser security | Serve via `python3 -m http.server PORT` |
| Stale browser render after edit | Browser cache | Add `?v=N` query param to URL each iteration |
| Roman numerals render as "." | Courier/mono at 11px makes `I` a single hairline | Bump to 14px bold, or write `I.` explicitly in HTML |
| Countdown/clock frozen | `setInterval` missing or initial tick not called | Call the update fn once immediately, then setInterval |
| Marquee jumps at loop point | Content not duplicated 2× | Duplicate children inside marquee container |

---

## 9. The commit message rule

When work is done, the commit message is one line:

> `ui: [brief name] — [what's distinctive]`

Examples:
- `ui: pricing page — editorial warm, serif display, 3-tier with featured middle`
- `ui: dashboard — amber-on-black mission-control, 3 gauges, animated flow`

**Never** write "updated UI" or "design improvements" — if it's not describable in one line, the commit is doing too much.

---

## 10. When to break these rules

- Client-imposed brand: use their fonts/colours even if they're Inter/blue.
- Glass morphism is the literal brief: commit fully, not half-way.
- "Make it look like Apple" on request: study and exceed, don't avoid.
- The rule exists to prevent mediocrity, not to limit excellence.

---

## 11. References

Files in this project demonstrating the playbook:
- `claude-design-demo.html` — editorial warm, Fraunces + terracotta
- `brief1-night-issue.html` — nocturnal editorial magazine
- `brief2-helios.html` — 1967 Swiss type specimen catalogue
- `brief3-ares.html` — Mars colony mission-control dashboard
- `brief4-record.html` — once-a-day journal, parchment + typewriter
- `briefs.md` — full brief templates

Screenshots showing the loop:
- `iter1-hero.png` → `iter4-full.png` — Ember demo (nav + reveal bugs found + fixed)
- `b1-v1.png` through `b4-v2.png` — four-brief pass

---

## TL;DR — the one thing to remember

> **Generate → Render → Screenshot → Critique → Patch → Loop.**
>
> Never mark UI work complete without seeing it. The model is the same — Claude Design beats raw prompting because it **looks at its own output before returning.**
