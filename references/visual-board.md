# Visual Board Blueprint

Every `crystallize` discovery session is **visual-first**. Dumping walls of unfamiliar terminology into direct chat forces the user to imagine abstract concepts from prose. Instead, build and evolve one **living interactive HTML board** (`crystallize-board.html`) right alongside a whisper-light chat conversation so every option can be clicked, tested, inspected, and understood in seconds.

## Delivery Mechanics

- **Antigravity (Default — Side-Pane Artifact):**
  1. Start from [board-template.html](../assets/board-template.html).
  2. Write the living board directly into the conversation artifact directory as `<artifact_dir>/crystallize-board.html` using `write_file` (never via shell/Python scripts, which skip artifact registration) with `ArtifactMetadata: { UserFacing: true, RequestFeedback: false, Summary: "..." }`.
  3. On rounds 2..N and Phase 4, update the **same file** in place (`Overwrite: true`).
  4. **Never embed with `<agent-embed>`.** Inline embeds cap at 450px–800px height and clip multi-card comparisons; delivering `crystallize-board.html` as a standalone side-pane artifact gives it full height right beside chat. Link it cleanly in chat as `[crystallize-board.html](file:///...)`.
- **Cross-Agent Fallback (Claude Code, Codex, Cursor):**
  1. Write/update a single self-contained file at `/tmp/crystallize-<slug>.html`.
  2. Open it in the user's browser on Round 1 (`open` on macOS, `xdg-open` on Linux) and let the user refresh it as each round updates.

## Whisper-Light Chat Companion Rule

Keep direct chat fast and scannable so the board carries the visual weight:
- **Never duplicate full Translation Cards, definitions, or code blocks into chat.**
- Each round's chat turn should contain ONLY:
  1. **2–3 lines** framing the current decision axis and telling the user what to try on the board (e.g., *"Try scrolling both demos on the board to feel the difference between continuous scrub and one-shot reveal"*).
  2. A clickable link to the updated `crystallize-board.html`.
  3. The single `ask_question` call for this decision (recommended choice first, prefixed with `(Recommended)`).

## Living-Board Lifecycle Across Rounds

1. **Round 1:** Keep `#locked-rail` hidden (`cz-hidden`). Populate `#active-stage` with 2–4 visual Option Cards for the highest-leverage upstream decision.
2. **Rounds 2..N:** Unhide `#locked-rail` and pin every confirmed choice (`✓ Axis: Canonical Term`) plus every explicit exclusion (`✕ NOT Rejected Term`). Swap `#active-stage` to the next upstream decision's 2–4 Option Cards (optionally keeping a collapsed `<details>` summary of earlier rounds).
3. **Phase 4 (Interactive Crystallized Brief):** After running 1–3 live **Top-10% Best-Practice Web Searches**, hide `#active-stage`, unhide `#brief-stage` and `#copy-brief-btn`, and populate `#crystallize-brief-md` with the clean Markdown brief:
   - Retain the **winning playable demos** so the brief itself stays testable.
   - Add **Top-10% Best Practices & Craft Standards (Researched)** cards with verified public source links.
   - Include **Explicit Anti-Patterns (`NOT X`)**, **Prior Art & Selected Stack**, **Inspectable Example Files**, **Resolved Decisions**, and **Vocabulary Unlocked** cards (definition + common usage + verified public link).

## Option Card Anatomy & Demo Standards

Every Option Card on `#active-stage` should include:
1. **Option label + Canonical Term + `(Recommended)` badge** (on the best fit).
2. **Playable Interactive Demo (Required — zero fake placeholders):** Every card needs a genuinely working stateful DOM, CSS, SVG, or Canvas interaction (buttons, toggles, sliders, scrollable boxes, clickable state-machine steps, live filter/search inputs) so the user can *feel* or *observe* how the concept behaves. See the active domain lens (`references/*.md`) for concrete demo blueprints.
3. **Definition & Common Usage:** Tight, plain-language practitioner definition plus where teams commonly use it vs. skip it.
4. **Inserted Example File(s):** A collapsible `<details class="cz-file-viewer">` (or multi-file tabs) showing realistic, copyable code, SQL, CSS, JSON, or schema files—**preferring real excerpts or before/after snippets from the user's active workspace** whenever available.
5. **Existing Solution & Trade-off + Verified Public Links:** Current library/primitive to reuse, when to skip it, and clickable link chips (`target="_blank" rel="noopener noreferrer"`).

## Visuals, Diagrams & Images Rules

- **Default to inline SVG diagrams & interactive demos:** Draw mechanism-focused architecture flows, state machines, sequence diagrams, or annotated wireframes as crisp inline SVGs inheriting theme colors (`currentColor`, `var(--primary)`, `var(--muted-foreground)`). Label every arrow with what flows or triggers; never draw unlabeled boxes.
- **Zero broken `<img>` tags:** Never reference raw `file://` image paths (which fail inside sandboxed iframes) and never guess unverified external image URLs (which 404 or hit CSP).
- **Embedding local or generated raster images:** Whenever inserting a workspace screenshot, UI mockup, or generated image, encode it cleanly as a **base64 data URI** (`data:image/png;base64,...` or `data:image/webp;base64,...`).
- **When to call image generation (`image-generator` / `generate_image`):** Use raster image generation ONLY when comparing visual/aesthetic moodboards (e.g., editorial print vs. tactile hardware vs. glass aesthetics) where raster texture genuinely aids judgment. Skip it for UX flows, systems architecture, and data/quant rounds where playable DOM/SVG demos are sharper and faster.

## Craft Floor & Continuity Standards

Every generated `crystallize-board.html` should meet a crisp studio Operate/Read bar rather than looking like generic AI markup:

- **Flat hairline panels, zero nested cards:** Use one outer bordered `.cz-option` panel per choice; separate internal demo bays, diagram bays, prose zones, code inspectors, and link strips with recessed tonal fills and `1px` internal hairline dividers—never bordered sub-cards or dashed boxes.
- **No banned ornaments:** Omit eyebrow kickers above headings, left-side colored accent stripes on rounded boxes, gradient text, CSS dark-glow halos, and raw Unicode glyphs (`✓`, `✕`, `↗`) standing in for icons (use consistent `1.75px` stroke inline keyline SVGs).
- **Clear type & browser-surface polish:** Maintain `>= 1.25x` adjacent heading scale (`h1 1.75rem / h2 1.25rem / h3 1rem / body 0.875rem`), `65ch` max prose measure, `tabular-nums` for readouts, `12px` minimum text size, and themed `::selection`, `caret-color`, scrollbars, and `:focus-visible` rings.
- **Motion continuity & `0 fps` idle sleep:** Reuse the template's built-in GPU sliding capsule (`window.__czAttachCapsule`), anti-ghosting view swaps (`window.__czSwapView`), custom curves (`--ease-out: cubic-bezier(0.23, 1, 0.32, 1)`, `--ease-drawer: cubic-bezier(0.32, 0.72, 0, 1)`), fine-pointer hover gating (`@media (hover: hover) and (pointer: fine)`), `:active { transform: scale(0.97) }`, and gentle `prefers-reduced-motion: reduce` (strip displacement, retain `150ms` opacity fades). Never use `transition: all`, `scale(0)`, or `ease-in`; ensure every `requestAnimationFrame` spring or Canvas demo sleeps at `0 fps` when settled.

## Pair With Installed Frontend Skills & Local Design Studios

If the environment provides curated frontend design/motion skills (such as `animate`, `dashboard-craft`, `ui-styling`, `glisse`, `spectral-glitch-ui`, `ascii-glyph-ui`, `emil-design-eng`, `impeccable`) or a local design template studio catalog (such as `~/workspace/frontend_design/INDEX.md` or `registry.json`), consult them during UI, motion, or dashboard discovery rounds to adapt proven interactive demo mechanics, SVG/Canvas primitives, and palettes instead of rough mockups.

## CSP, Theming & Quality Checklist

Before showing each round's board, verify:
- **Zero external CDNs** except the single allowlisted Antigravity Tailwind script (`https://www.gstatic.com/antigravity/web/dev/tailwindcss.min.js`). No Google Fonts, Mermaid CDN, Chart.js CDN, or unverified remote scripts/stylesheets.
- **No `:root` color overrides:** Rely on Antigravity's injected semantic tokens (`--background`, `--card`, `--card-border`, `--border`, `--foreground`, `--muted-foreground`, `--primary`, `--secondary`, `--link`, `--success`, `--warning`, `--error`, `--chart-1..6`); standalone fallback tokens live strictly inside `html[data-standalone="true"]`.
- **Live `<canvas>` theme sync:** Register any `<canvas>` draw function in `window.__czThemeHooks` so Antigravity `themechange` events repaint cleanly.
- **No viewport-height traps:** Never use `h-screen`, `min-h-screen`, or `100vh` on top-level containers. Keep text >= `12px` and guard flex/grid children with `min-width: 0`.
- **Deterministic anti-pattern audit:** When `impeccable` is installed, run `impeccable detect --json` on standalone boards and resolve findings to `[]`.
- **Clean verified links only:** Every external `<a href>` must be a canonical public URL verified via live search (never opaque search-engine redirect blobs or invented deep links).
