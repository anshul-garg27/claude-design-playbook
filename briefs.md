# Design Briefs — Pick One

Each brief is a full design prompt: audience, sections, copy, interactions, aesthetic.
Copy any brief back to me and I'll build it through the full screenshot-critique loop.

---

## BRIEF 1 — The Night Issue

**Concept:** A nocturnal art magazine's homepage. New issues publish at 3:00 AM local time, once a month. Articles auto-disappear at sunrise.

**Audience:** Insomniac creatives, late-shift workers, night-owl readers — people who do their best reading between 11pm and 4am.

**Voice:** Quiet, literary, slightly uncanny. Never cheerful. Never salesy. Sentences trail off mid-thought.

### Sections

**1. Masthead + Issue no.**
- Top-left wordmark: "THE NIGHT ISSUE"
- Top-right: current issue number in Roman numerals (e.g. "N° XXIV")
- Thin horizontal rule across the page

**2. Hero**
- Huge serif display headline: *"For readers who don't sleep."*
- Small italic subhead: "A monthly magazine published at the hour of the wolf."
- A live countdown below, monospace:
  `Next issue drops in: 03 days · 14 hours · 22 minutes`
- Background: deep indigo (#0E0B1F) with a subtle animated star-field or drifting grain

**3. Tonight's Reading (3 featured pieces)**
Each card:
- Section label in red-orange mono: "ESSAY" / "INTERVIEW" / "FICTION"
- Title in serif, 40px, italic or upright
- Pull-quote in italic: *"She kept the light on for the moths, not herself."*
- Author name + read-time: "Ilse Farrow · 9 min"
- On hover: the card's background shifts one shade lighter; no other animation

Sample titles:
- "The Architecture of 3 AM"
- "A conversation with a lighthouse keeper who quit"
- "Short fiction: The Marginalia"

**4. The Archive (monthly grid)**
- 12 squares in a 6×2 grid representing the months of the year
- Each square dim by default; shows month name (JAN, FEB…) in small caps
- On hover: the square illuminates and reveals the issue title in italic serif
- Caption above: "The archive never opens before dark."

**5. Subscribe Band**
- Large italic serif: *"Wake up to it in your inbox."*
- Input field + submit button (label: "Keep me awake")
- Microcopy: "We only send one email a month, at 3 AM your time."

**6. Footer**
- Colophon line: "Set in Fraunces Italic · Published from Reykjavík · © MMXXVI"
- Three footer columns: Issues · Submit work · About the insomnia

### Aesthetic direction

- Palette: Deep indigo background `#0E0B1F`, ivory text `#ECE8DC`, dim gold accent `#C9A44C`, ember-red section labels `#D45A3E`
- Typography: Fraunces Italic for display, Spectral or EB Garamond for body, JetBrains Mono for labels/metadata
- Mood: Gallery-at-night. Low contrast. Generous negative space. Small text for most things.
- Texture: Film grain overlay at low opacity. No gradients except behind the hero.

### Interaction notes

- Cursor becomes a small circular glow over the Archive tiles
- The countdown updates live every minute (mock — just re-render each 60s)
- No hero animations on load — the page already feels like it's been open a while

---

## BRIEF 2 — Helios Type Archive · 1967

**Concept:** A fictional Swiss typography archive's digital gallery. Pretends to be the scanned catalogue of a 1967 Zürich type foundry called "Helios." Every type specimen is presented like a museum specimen card.

**Audience:** Designers, typographers, design historians. People who read type-specimen books for fun.

**Voice:** Factual, dry, Swiss. Never exclamatory. Measurements and facts only.

### Sections

**1. Masthead**
- Left: "HELIOS / ZÜRICH" in Akzidenz-Grotesk Bold, all caps
- Center: "Typographic Archive · MCMLXVII"
- Right: a date stamp "Zürich, 14 IX 2026" (today's date in Swiss format)
- One thick horizontal rule (4px) below the masthead

**2. Hero — the specimen wall**
- Full-width grid showing six typeface names, each in its own font
- Each name very large (96px+), letter-spaced wide
- Names: "KARTOGRAF · SIGNAL · EISEN · MONDRIAN · BAHNHOF · WIRTSCHAFT"
- Each in a different weight/style — visual diversity through type, not color
- Hover on a name reveals one-line description in tiny mono: "1964 · Max Miedinger · Grotesque, 7 weights"

**3. Featured specimen (detail card)**
- Full-bleed dark-red hero band (Swiss poster red #C9342A)
- Massive "KARTOGRAF" centered, 200px, white
- Below in small print: "Designed by Emil Ruder · Cut by Stempel · 1964"
- Three-column specimen body:
  - Col 1: The alphabet, uppercase (ABCDEFGHIJKLMNOPQRSTUVWXYZ)
  - Col 2: Numerals and punctuation (0123456789 & ? ! . ,)
  - Col 3: A paragraph set at 14pt — a quote from Jan Tschichold

**4. Anatomy panel**
- Four labeled type-anatomy diagrams (ascender, descender, x-height, terminal)
- Thin line-work, red pins with circles, ruler lines in millimeters
- Labels in tiny caps mono font
- This is the most "technical drawing" section

**5. The catalogue table**
- A dense data table: Typeface · Year · Designer · Classification · Weights available
- Zebra-striped rows in very pale grey
- Row hover: row turns to Swiss red with white text
- 12-15 rows

**6. Footer**
- Three balanced columns: Index · Reproduction rights · Colophon
- A final line, tiny: "Printed in Offset · Stempel AG · Frankfurt am Main"

### Aesthetic direction

- Palette: Off-white paper `#F1EDE4`, black `#0A0A0A`, Swiss red `#C9342A`, stone grey `#8A8478`
- Typography: Akzidenz-Grotesk (or Neue Haas Grotesk) Bold for masthead, Neue Haas Grotesk Text for body, Courier Prime for technical labels
- Grid: Strict 12-column with 24px gutters. Every element snapped to baseline (8px grid). No diagonals. No gradients. No shadows.
- Mood: Museum catalogue scanned in 1967, not a website. Pretend this was printed in offset litho.
- Texture: Optional — a very faint scan halftone over large color blocks.

### Interaction notes

- Hover states use inversion (red becomes white-on-red, black text becomes red)
- No motion on scroll — this is a printed page
- The catalogue table has subtle row-hover only

---

## BRIEF 3 — Ares-VII Water Ops

**Concept:** A full mission-control dashboard for a fictional Mars colony's water-reclamation system. Looks like something an engineer at NASA would stare at for 8 hours straight.

**Audience:** Pretend it's for on-shift engineers at a lunar/martian base. For us — designers who love technical UIs.

**Voice:** Terse, military-technical. No sentences. Readings only.

### Sections (all on one dense dashboard page)

**1. Top bar (command strip)**
- Left: "ARES-VII · WATER RECLAMATION · STATION 04"
- Center-left: Mission Day counter "SOL 418 · 14:22:06 LOCAL"
- Center-right: Status badge "OPERATIONAL" (green dot, pulsing)
- Right: Operator callsign "OP-7: N. TORRES" + shift timer "T+02:14:19"
- All text: amber monospace on black

**2. Left panel (primary metrics, 3 gauges)**
- Circular gauges showing:
  - Reservoir level: 68.4% (16,420 L / 24,000 L)
  - Recycle efficiency: 91.7%
  - Filter saturation: 34% (green zone)
- Each gauge has tick marks, zone colors (red/amber/green), and a digital readout below
- Below gauges: a small "last calibrated" timestamp

**3. Center panel (flow diagram)**
- A schematic of the water system: 4 tanks, 6 pipes, 3 filters, 2 pumps
- Flow shown as animated amber dashes moving through the pipes
- Each component labeled with its ID (PMP-01, FLT-03A) and live flow rate
- Hover reveals a detail readout

**4. Right panel (event log, vertical scrolling)**
- Timestamped log entries in amber monospace:
  - `14:22:06 INFO  Filter FLT-02B rotation complete`
  - `14:18:41 WARN  Pump PMP-01 draw 3% above nominal`
  - `14:11:02 INFO  Scheduled backflush initiated`
  - `13:58:17 ERROR Sensor S-34 offline (flagged for EVA)`
- Auto-scroll with new entries appended every few seconds

**5. Bottom strip (24-hour trend lines)**
- Four tiny line charts in a row: Pressure · Flow · Turbidity · Temperature
- Thin lines, gridded background, faint amber glow on the line
- X axis: last 24 Martian hours
- One chart shows a warning spike highlighted in red

**6. Corner detail (mission patch)**
- Bottom-right: a hand-drawn-feeling mission patch SVG for "ARES-VII"
- Circle, stylized drop of water, "AD ASTRA PER AQUA"

### Aesthetic direction

- Palette: True black `#0A0A0A`, amber primary `#F5A623`, warning red `#E24A3C`, nominal green `#6ACB6A`, grid-line grey `#2A2A2A`
- Typography: IBM Plex Mono for everything. No serif. No humanist sans.
- Texture: Subtle CRT scanline overlay (horizontal lines at 2% opacity, 2px apart)
- Mood: Late-shift control room. Hum of fluorescent lights. No decoration.
- Corners: Sharp. No rounded corners anywhere.

### Interaction notes

- Animated flow in the pipe diagram (CSS stroke-dashoffset)
- Gauge needles rotate smoothly on load
- Log auto-appends new lines every 3-5 seconds
- Everything responds to hover with a subtle amber outline

---

## BRIEF 4 — The Permanent Record

**Concept:** A journaling product landing page. The catch: the product only lets you write *one* entry per day, and once you press save, you can never edit it. Forever.

**Audience:** Writers, therapy-curious adults, people trying to build a once-a-day habit, privacy-minded journalers.

**Voice:** Quiet, reverent, philosophical. Like a Shaker maxim. Says less than you expect.

### Sections

**1. Opening statement (acts as hero)**
- No logo visible yet. Just the page.
- Centered, huge, typewriter serif: *"Today, once."*
- Tiny mono caption far below: "THE PERMANENT RECORD · EST. 2026"
- No CTA button visible on first scroll

**2. A single-field demo**
- A parchment-colored card, centered on the page
- At the top of the card, today's date in a long-form typewriter style:
  `Monday · 20 April · 2026`
- A large empty text area below with a faint placeholder: *"Write what happened today."*
- A single button at the bottom: "Save forever" (disabled until text is entered)
- Below the card, a tiny italic line: "You have 11 hours 38 minutes left today."

**3. The rules**
- Three numbered statements, one per line, serif italic, 28px each:
  1. *One entry per day.*
  2. *You cannot edit what you wrote.*
  3. *You cannot delete what you wrote.*
- Generous vertical space between each line
- No icons, no decoration

**4. An example entry (rendered like a real archive page)**
- A dated entry from a fictional user, set in the book-serif style
- Date: "Saturday, 3 June, 2023"
- 2-3 paragraphs of real-feeling journal prose (a mundane good day)
- Below the entry: an empty line for signature. A stamped-looking date.
- Caption below the card: "The author wrote this 687 days ago. It has not been changed."

**5. The long view**
- A horizontal timeline showing 10 years of daily entries as tiny vertical marks
- Some marks longer than others (longer entries), some days missing (skipped days)
- Under the timeline: "3,651 permanent records since you began"
- This makes the product feel long-term, bibliographic

**6. Quiet signup**
- No price, no tiers, no features list
- One line of italic serif: *"Begin a record."*
- One email field. One button that just says "Begin."
- Below: "Free forever. No account required after the first day."

**7. Footer**
- Single line, centered, tiny: "Kept privately. Encrypted locally. Not trained on."
- Nothing else.

### Aesthetic direction

- Palette: Warm parchment `#F5EFE3`, ink black `#1A1512`, faded red stamp `#B23E34`, margin-rule grey `#C7BCA9`
- Typography: Display: Tiempos Text or EB Garamond (book serif, italic for emphasis). Body: the same serif. Metadata: American Typewriter or Courier Prime.
- Grid: Center-axis symmetric. Everything runs down a single vertical spine.
- Mood: A 1930s diary. A Quaker meeting house. Whitewashed walls.
- Texture: Very light paper grain. Faint red "FILED" stamp appearing somewhere unexpected.

### Interaction notes

- The demo text area actually works — typing enables the save button
- The "time left today" counter updates live
- Hover on the example entry shifts it up by exactly 2px, like lifting a card off a desk
- No other motion. The page is meant to feel still.

---

# How to use these briefs

Pick one and reply:

> "Build Brief 2" (or 1, 3, 4)

I'll run the full pipeline:
1. Build the HTML
2. Serve locally via Python http.server
3. Screenshot with Playwright
4. Critique the screenshot against this brief
5. Patch visible issues
6. Re-screenshot until it matches the brief
7. Mobile verification pass
