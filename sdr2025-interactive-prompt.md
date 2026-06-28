# Build Prompt: Interactive Strategic Defence Review 2025

You are building a single-page, interactive "scrollytelling" web experience that distils the UK **Strategic Defence Review 2025 — Making Britain Safer: secure at home, strong abroad** into a navigable, animated journey. This file is your complete brief. Read it fully before writing any code.

---

## 1. What we're building

A **single self-contained `index.html`** (plus a small `/assets` folder for any images/fonts) that:

- Takes the user on a **vertical, downward-scrolling journey** through **12–16 full-screen stages**, like an animated presentation.
- Each stage is a **"screen" that aims to fill the viewport** (≈`100svh`) and is **snapped to** as the user scrolls.
- Each stage holds **simple, tasteful animations that trigger on arrival** (when the screen enters the viewport) and reset/replay sensibly if the user scrolls back.
- **Summarises the key points** of the source document — it must be **significantly shorter than the original**. Do not reproduce the full text. Paraphrase crisply. Where useful, cite the originating chapter/section (e.g. "Chapter 4.1 — The Integrated Force") so a reader can find the source material.
- Is **deployable to GitHub Pages as static files** — no build step, no server, no backend, no external API calls at runtime. Everything must work by opening `index.html` or serving the folder statically.

### Hard constraints
- **One HTML file** for markup + CSS + JS. Inline the CSS and JS, or use only relative-path local files inside `/assets`. No bundler required.
- **No runtime network dependencies.** If you use a webfont or icon, bundle it locally in `/assets` (or fall back to system fonts). The page must render fully offline.
- **No sound.** Silent experience — no audio, no autoplay media.
- Must work on **desktop and mobile**, modern evergreen browsers. Respect `prefers-reduced-motion` (see §6).

---

## 2. Source material

Primary source (HTML):
https://www.gov.uk/government/publications/the-strategic-defence-review-2025-making-britain-safer-secure-at-home-strong-abroad/the-strategic-defence-review-2025-making-britain-safer-secure-at-home-strong-abroad

Illustrated version with photos (PDF):
https://assets.publishing.service.gov.uk/media/683d89f181deb72cce2680a5/The_Strategic_Defence_Review_2025_-_Making_Britain_Safer_-_secure_at_home__strong_abroad.pdf

**Copyright note:** The document is © Crown copyright 2025, published under the **Open Government Licence v3.0**. Reuse is permitted with attribution. **Include an OGL attribution line in the footer/credits stage** (see §4, final stage). The source diagrams below are part of that publication and may be reused under the same licence.

Source diagrams you may reuse/re-skin (URLs):
- Defence Reform organogram — `https://assets.publishing.service.gov.uk/media/68400d7795c48b59807f0143/s960_31.33_MOD_Organogram_Defence_Reform_HTML_v14.png`
- Threat-to-the-UK-homeland map — `https://assets.publishing.service.gov.uk/media/68400e0d1d85c6606009ccbd/s960_31.33_MOD_Map_Threat_to_the_UK_Homeland_HTML_v10.png`
- Digital targeting web — `https://assets.publishing.service.gov.uk/media/68400e3be550203c8209ccbd/s960_31.33_MOD_Digital_Targeting_Web_HTML_v13.png`
- Defence across the UK map — `https://assets.publishing.service.gov.uk/media/68400e9ee550203c8209ccbe/s960_31.33_MOD_Defence_happens_across_the_UK_P1-map_HTML_v12.png`
- Market segmentation — `https://assets.publishing.service.gov.uk/media/68400ebc95c48b59807f0149/s960_31.33_MOD_Market_segmentation_HTML_v10_31_.png`

### How to handle images (MIX approach)
- **Rebuild the simple / data-light diagrams natively** as **inline SVG + CSS/JS** in the HUD style. This applies to: the **Defence Reform four-component structure**, the **digital targeting web** (sensors → deciders → effectors), and the **market segmentation** three-tier diagram. Native rebuilds animate beautifully and need no copyright wrangling.
- **Re-skin the genuinely map-based assets** (the **Threat-to-the-UK map** and the **Defence-across-the-UK map**). Download them into `/assets`, then restyle to match the HUD aesthetic — e.g. desaturate/duotone to the cyan-on-navy palette via CSS filters (`grayscale`, `sepia`, `hue-rotate`, `brightness`, `contrast`) and/or `mix-blend-mode`, overlaid with a scanline/grid/reticle layer and animated callout pips. Keep the underlying geographic content legible.
- If any asset fails to download at build time, **fall back to a native SVG approximation** (a stylised UK silhouette with animated threat pips) rather than leaving a broken image. Note any such fallback in a code comment.

---

## 3. Visual style — "Futuristic Military HUD / Control Panel"

Aesthetic reference: abstract futuristic HUD interfaces — dark command-display panels with glowing cyan line-work, radial reticles, technical grids, and data-readout typography. Think mission-control overlay, not Hollywood gloss.

**Palette**
- Background: near-black deep navy. Suggested `--bg: #060c14;` with a subtly lighter radial vignette `#0c1828` toward centre.
- Primary accent (glow/lines/active): cyan/teal — `--accent: #35e3ff;` / `--accent-dim: #1b6f86;`
- Secondary accent (alerts, threat, emphasis): amber `--warn: #ffb13b;` and a restrained red `--alert: #ff5a5a;` used sparingly.
- Neutral text: cool off-white `--ink: #d6e6f2;` with muted `--ink-dim: #7e93a6;`
- Lines/grid: low-opacity cyan `rgba(53,227,255,.12)`.

**Typography**
- Headings / data readouts: a technical, slightly condensed or monospaced face (e.g. a locally bundled font such as *Orbitron*, *Rajdhani*, *Chakra Petch*, or *Share Tech Mono*; otherwise fall back to `ui-monospace, "SF Mono", Consolas, monospace`). Use **uppercase, wide letter-spacing** for labels and section eyebrows.
- Body copy: a clean, highly legible sans (system `ui-sans-serif, system-ui, "Segoe UI", Roboto, Helvetica, Arial`) — readability beats theme here; keep body at a comfortable size and line length.
- Use small "telemetry" labels (e.g. `// SECTION 04`, `STATUS: ACTIVE`, coordinates, percentages) as decorative chrome around the real content.

**Recurring HUD chrome (build once, reuse)**
- Faint animated **grid / scanline overlay** across the whole page (very low opacity; must not hurt legibility).
- **Corner brackets** framing each stage's content panel (the `⌐ ¬ ∟ ⌐` L-shaped corner ticks).
- A persistent **side or top "telemetry rail"**: stage index (e.g. `04 / 14`), a section name, and a thin progress indicator.
- **Reticle / crosshair** motifs and concentric radar rings for hero and domain stages.
- Thin **animated connector lines** that "draw on" (SVG `stroke-dashoffset`) when a stage arrives.
- Subtle **glow** via `box-shadow`/`filter: drop-shadow` on accents — restrained, not neon-blinding.

Keep it **slick, smooth, and uncluttered**. Negative space is good. The HUD chrome should frame the content, never bury it.

---

## 4. The stages (content map)

Aim for **12–16 stages**. Below is a recommended 14-stage structure. Copy must be **faithful but crisp**: accurate to the SDR, neutral civil-service register, tightened for screen reading. Each stage lists the key points to convey (paraphrase — do **not** paste source text) and the suggested source reference to cite on-screen.

> Length guidance per stage: one short headline, 1 short standfirst sentence, and **3–5 bullet-or-stat key points max**. If a stage feels text-heavy, cut it.

**Stage 01 — Title / Boot-up**
- Title: *Strategic Defence Review 2025*. Subtitle: *Making Britain Safer — secure at home, strong abroad.*
- HUD "system boot" animation: grid fades in, reticle locks, title types/draws on, a "scroll to begin" prompt pulses.
- Small credit: *Ministry of Defence · © Crown copyright 2025 · OGL v3.0.*

**Stage 02 — A new era of threat** (Chapter 2 / Forewords)
- The world is more volatile than at any time in 30 years; state-on-state war has returned to Europe.
- Russia = immediate and pressing threat; China = sophisticated, persistent challenge; Iran & DPRK = regional disruptors; adversaries increasingly aligned.
- The UK is already under **daily** sub-threshold attack (cyber, espionage, information ops).
- Animation: threat vectors converging on a central point; amber pips.

**Stage 03 — The headline shift** (Foreword / Overview)
- "A generational challenge demands a generational response."
- Move to **warfighting readiness** to deter; "if you want peace, prepare for war."
- Largest sustained rise in defence spending since the Cold War: **2.5% of GDP by 2027**, ambition for **3% next Parliament**.
- Animation: a large counter/dial ticking 2.3% → 2.5% → 3%.

**Stage 04 — The 2035 vision** (Chapter 4)
- One line, big: *"A leading tech-enabled defence power, with an Integrated Force that deters, fights, and wins through constant innovation at wartime pace."*
- Animation: words assemble; reticle locks on "Integrated Force".

**Stage 05 — Five new ambitions** (Secretary of State foreword)
1. **NATO First** — lead in NATO, step up on European security.
2. **Move to warfighting readiness** — a lethal Integrated Force + stronger homeland defence.
3. **Engine for growth** — jobs & prosperity via a new industry partnership and procurement reform.
4. **UK innovation, lessons from Ukraine** — drones, data, digital warfare.
5. **Whole-of-society approach** — widen participation in national resilience.
- Animation: five HUD cards deal in sequentially.

**Stage 06 — NATO First (but not NATO only)** (Chapter 3)
- NATO is the bedrock; the UK never expects to fight a peer power alone (Article V; ~31 allies).
- "NATO First" ≠ "NATO only" — bilateral/minilateral partnerships (JEF, E3/E5), plus AUKUS & GCAP; priority regions after Euro-Atlantic: Middle East & Indo-Pacific.
- Animation: central NATO node with allied nodes linking in.

**Stage 07 — Three core roles + two enablers** (Chapter 3)
- Role 1: Defend & build resilience of the UK, Overseas Territories & Crown Dependencies.
- Role 2: Deter & defend in the Euro-Atlantic.
- Role 3: Shape the global security environment.
- Enablers: a thriving defence innovation/industrial base; national preparedness & cohesion.
- Animation: three concentric defensive rings (home → Euro-Atlantic → global) drawing outward.

**Stage 08 — The Integrated Force** (Chapter 4.1) — *native rebuilt diagram*
- From "joint" to "integrated": one force designed/directed top-down by the Chief of the Defence Staff under the new Military Strategic HQ.
- Nuclear, conventional & Special Forces connected; common digital foundation + shared data.
- Animation: rebuild the **digital targeting web** natively — **sensors → deciders → effectors** nodes connected by a data fabric that lights up; note "Digital Targeting Web — delivered 2027". Cite Box 5 / Figure 3.

**Stage 09 — Innovation at wartime pace** (Chapter 4.2)
- Find it · Buy it · Use it (the innovation cycle).
- Segmented procurement — *native rebuilt diagram*, three tiers:
  - Major modular platforms — contract within **2 years**.
  - Spiral & modular upgrades — within **1 year**.
  - Rapid commercial exploitation — within **3 months** (≥10% of equipment budget on novel tech/yr).
- Context stat: today, contracts over £20m take **6.5 years on average** — the reform target is dramatic compression.
- Animation: three timeline bars compressing; UK Defence Innovation £400m ring-fenced budget callout.

**Stage 10 — Engine for growth** (Chapter 4.2) — *re-skinned map*
- Defence supports **~440,000 jobs** and **24,000+ apprenticeships** across the UK; ~£29bn spent with UK industry (2023/24); exports £14.5bn (2023).
- Re-skin the **"Defence across the UK" map** in HUD duotone with animated regional pips lighting up.

**Stage 11 — Homeland under pressure** (Chapter 2) — *re-skinned map*
- Re-skin the **Threat-to-the-UK-homeland map**: reliance on undersea cables, gas/food imports, critical minerals; cyber-attacks; Russian vessel escorts; RAF Quick Reaction Alert launches.
- Animation: scanning radar sweep over the map; threat callouts type on.

**Stage 12 — Whole-of-society resilience** (Chapter 6)
- Reconnect Defence with society; national conversation on defence & security.
- Expand Cadet Forces by **30% by 2030** (long-term ambition 250,000); grow Active Reserves by **20%** when funding allows.
- Royal Navy to lead on protecting undersea cables/pipelines; new **Defence Readiness Bill** to mobilise Reserves & industry in crisis.
- Animation: ripple expanding from "Armed Forces" out to "Society".

**Stage 13 — The Integrated Force across five domains** (Chapter 7)
- Compact HUD panel grid for the domains, each with a one-line headline:
  - **Nuclear** — renew the deterrent (continuous at-sea), sovereign warhead programme, possible enhanced role in NATO's nuclear mission.
  - **Maritime** — "New Hybrid Navy"; Atlantic Bastion; AUKUS submarines (a boat ~every 18 months; fleet up to 12).
  - **Land** — British Army **10× more lethal**; "Recce-Strike"; drones + heavy metal.
  - **Air** — next-gen RAF; F-35, upgraded Typhoon, GCAP 6th-gen jet + autonomous collaborative platforms.
  - **Space** — resilience, space control, decision advantage.
  - **Cyber & Electromagnetic** — new **CyberEM Command** under Strategic Command.
- Animation: domain tiles illuminate in sequence; each with a small bespoke glyph (drawn as SVG, not stock icons).

**Stage 14 — Reform · Invest · Act + headline commitments** (Secretary of State foreword)
- Government accepts **all 62 recommendations**.
- Selected headline investments (pick the strongest 4–6 as animated stat counters):
  - £15bn sovereign warhead programme (this Parliament).
  - Up to £1bn for homeland air & missile defence; new CyberEM Command.
  - £6bn munitions incl. £1.5bn "always on" pipeline; ≥6 new factories.
  - Up to 7,000 new long-range weapons; £400m UK Defence Innovation; £7bn+ for accommodation.
- Animation: counters tick up; a "62/62 RECOMMENDATIONS ACCEPTED" status lock.

**Stage 15 — Close / Credits** (use as final stage; you may merge into 14 to hit count)
- Restate the mission line: *secure at home, strong abroad.*
- **Attribution block (required):** "Contains public sector information licensed under the Open Government Licence v3.0. Source: Strategic Defence Review 2025, Ministry of Defence, © Crown copyright 2025." Link to the gov.uk source and the OGL.
- A clear note: *"This is an unofficial interactive summary, not the official document. Read the full Review for the complete and authoritative text,"* with a link.
- "Back to top" reticle button.

> Adjust to land within 12–16 stages. If trimming: merge 14+15, or fold Space/CyberEM detail into the domains grid. If expanding toward 16: split the domains grid (sea/land/air | nuclear/space/cyber) into two stages, or give "People — One Defence" (Chapter 4.3: recruitment/retention crisis, AI-enabled efficiency, military 'gap years') its own stage.

---

## 5. Interaction & animation behaviour

- **Scroll model:** vertical scroll with **CSS scroll-snap** (`scroll-snap-type: y proximity` on the container; `scroll-snap-align: start` per stage). Proximity (not mandatory) so users keep manual control and momentum isn't fought. Keep native scrolling — do **not** hijack the wheel in a way that breaks accessibility or trackpads.
- **Trigger-on-arrival:** use **`IntersectionObserver`** to add an `.in-view` class when a stage is sufficiently visible (e.g. threshold ~0.4). Animations are driven by that class. Animations should **reverse or reset** when the stage leaves view so scrolling back replays them (debounce to avoid jitter).
- **Navigation aids:**
  - A fixed **stage dot-nav / telemetry rail** (right edge on desktop, condensed on mobile) showing current stage and allowing jump-to.
  - **Keyboard:** Up/Down/PageUp/PageDown/Home/End and arrow keys move between stages; `Tab` order stays logical.
  - A persistent **progress bar** (thin cyan line) and **"NN / TOTAL"** readout.
  - **Scroll-cue** chevron on the first stage; hide it after first interaction.
- **Animation toolkit:** prefer **CSS transitions/keyframes** and **SVG `stroke-dashoffset` line-draws**. Light JS for counters and orchestration. **No heavy animation libraries are required**; if you want easing helpers keep them tiny and **bundled locally** (no CDN at runtime). `requestAnimationFrame` for any count-ups.
- **Performance:** animate only `transform` and `opacity` where possible; use `will-change` sparingly; lazy-init each stage's heavy work via the observer. Target 60fps; the whole thing should feel **slick and smooth**.

---

## 6. Accessibility & robustness (do not skip)

- Honour **`prefers-reduced-motion: reduce`** — disable/short-circuit non-essential motion (no parallax, no count-up theatrics, snap becomes a plain scroll), while keeping all content visible and reachable.
- Real semantic HTML: each stage is a `<section>` with a heading; the page has one `<h1>`; logical heading order; `<main>`, `<nav>`, `<footer>` landmarks.
- Sufficient **contrast** for body text against the dark background (cyan-on-navy can fail — verify body copy meets WCAG AA; brighten ink if needed).
- All meaningful images need `alt`; decorative HUD chrome is `aria-hidden`. Re-skinned maps keep descriptive `alt` text.
- Content must be **fully readable without JS** as a graceful fallback (stages stack and scroll normally; animations simply don't fire). Don't gate text behind animation state.
- Respect that some users will land deep-linked; support `#stage-id` anchors.

---

## 7. Deliverables & structure

```
/ (repo root, GitHub-Pages ready)
├─ index.html            ← the whole experience (HTML+CSS+JS inline, or linking only local assets)
├─ /assets
│   ├─ /img              ← downloaded + re-skinned maps, any exported bitmaps
│   ├─ /fonts            ← locally bundled webfont(s), if used
│   └─ (optional) styles.css / main.js if you prefer split files (still no build step)
└─ README.md             ← what it is, OGL attribution, how to deploy to GitHub Pages, credit that it's an unofficial summary
```

- Must run by **opening `index.html` directly** and by **`python3 -m http.server`**; and deploy cleanly to **GitHub Pages** (root or `/docs`). Use **relative paths only** — no absolute `/` paths that break on project pages (`username.github.io/repo/`).
- Include a short **README** with: one-line description, the **OGL v3.0 attribution**, the "unofficial summary" disclaimer, a link to the source, and GitHub Pages deploy steps.
- Keep total weight reasonable; compress any downloaded maps.

---

## 8. Build order (suggested)

1. Scaffold `index.html`, the design tokens (CSS custom properties from §3), and the reusable HUD chrome (grid overlay, corner brackets, telemetry rail, progress bar).
2. Build the scroll-snap stage container + `IntersectionObserver` + dot-nav + keyboard nav, with placeholder stages, and verify the navigation/replay behaviour first.
3. Fill in stage content (§4) with crisp paraphrased copy and source citations.
4. Build the three **native SVG diagrams** (targeting web, segmentation, four-component structure) with line-draw animations.
5. Download and **re-skin the two maps**; wire fallbacks.
6. Add counters, glyphs, and per-stage entrance animations.
7. Accessibility pass (§6): reduced-motion, contrast, semantics, no-JS fallback.
8. Write README, test offline + via local server + simulate a GitHub Pages project path, then finalise.

---

## 9. Tone & accuracy reminders

- **Faithful but crisp.** Don't editorialise, dramatise the politics, or invent figures. Every stat must trace to the source. If unsure of a number, omit it rather than guess.
- This is a **summary, deliberately much shorter** than the original. Resist the urge to include everything — pick the spine of the argument.
- Cite chapters/sections on-screen so readers can find the source.
- Make clear in the footer/README that this is an **unofficial interactive summary**, not the official publication.

Deliver the complete, working static site.
