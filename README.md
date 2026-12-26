# Crystallize

A **visual-first vocabulary and prior-art scouting skill** for coding agents. Instead of popping up walls of unfamiliar terms in direct chat, `crystallize` builds and updates a **living interactive HTML board** (`crystallize-board.html`) on every round—complete with playable live demos, inspectable example files, inline SVG diagrams or embedded images, and verified public links—then researches domain best practices to produce a **top-10% implementation-ready brief**.

Works natively in **Antigravity** (full-height Side-Pane Artifact synced to light/dark theme) and degrades cleanly to a standalone browser-opened `.html` board across **Claude Code**, **Codex**, **Cursor**, and any [Agent Skills](SKILL.md)-compatible harness. Licensed under the [GNU General Public License v3.0](LICENSE).

---

## Why Crystallize

You can only ask an AI for requirements you already know how to name—and reading a wall of unfamiliar jargon in a narrow chat stream still feels abstract. When you begin from a rough intuition (*"that smooth Apple scroll feel"*, *"instant like Linear without annoying popups"*, *"make sure my backtest doesn't cheat with revised numbers"*), three failure modes happen:

1. **Jumping straight into code** lets the model silently collapse your ambiguity into generic defaults.
2. **Text-only interviewing** (even with definitions) forces you to picture unfamiliar UX, motion, architecture, or data patterns from prose alone instead of clicking and seeing them.
3. **Relying solely on unassisted AI memory** regresses toward the median—an average, boilerplate plan that misses the craft details separating standout implementations from forgettable ones.

`crystallize` solves all three. On every round, the agent scouts **outward** for canonical industry terminology, sharp contrasting pairs, concrete example files, and verified public links, then renders them on a **living interactive HTML board** right beside a 2–3 line chat prompt. Once your choices lock, it actively **researches authoritative domain best practices** and transforms the same board into an **Interactive Crystallized Brief** with a one-click **Copy Markdown Brief** button.

### Boundaries With Adjacent Skills

| Skill | Role | When to Use Instead of `crystallize` |
| --- | --- | --- |
| **`crystallize`** | Visual-first Stage-0 scouting + living HTML board + top-10% brief | You have a vague feel, rough analogy, or unfamiliar domain goal and want live demos, canonical terms, prior art, and a top-10% brief before building. |
| **`grilling` / `/grill-me`** | Inward decision-tree stress-testing | You already have a concrete plan, PRD, or architecture in mind and want to stress-test edge cases without vocabulary scouting. |
| **`research`** | Deep primary-source investigation | You already know the exact topic or question and want a thorough markdown report. |
| **`domain-modeling`** | Internal repo ubiquitous language & ADRs | You want to pin down your project's own internal business entities and codebase terminology. |

---

## How It Works

`crystallize` runs a four-phase visual-first loop and stops before writing production code until you confirm the brief:

1. **Phase 1 — Fuzzy Input Triage & Local Reconnaissance**
   Inspects your workspace first (dependencies, stack, existing docs) so it never asks about facts already in your repo, loads [Visual Board Blueprint](references/visual-board.md) and [Board Template](assets/board-template.html), and loads only the matching domain lens from `references/`.
2. **Phase 2 — Outward Vocabulary, Demo & Prior-Art Scouting**
   Maps vague descriptions onto canonical terms and **contrasting look-alike pairs**, gathering clear definitions, common real-world usage, verified public-source links, inspectable example files (or real workspace excerpts), and playable demo mechanics via live search.
3. **Phase 3 — Visual-First Discovery Grilling (One Decision at a Time)**
   Updates the **living `crystallize-board.html`** before each question: previously locked decisions and **`NOT X` anti-patterns** pin into the top rail, while 2–4 visual Option Cards fill the active stage with playable live demos, inline SVG diagrams or base64 visuals, collapsible example files, and verified links. Direct chat stays whisper-light (2–3 lines + board link + one `ask_question` call).
4. **Phase 4 — Top-10% Best-Practice Deepening & Interactive Crystallized Brief**
   Actively runs targeted live searches for authoritative domain best practices on your locked terms and stack, then transforms `crystallize-board.html` into the complete **Interactive Crystallized Brief** (retaining winning playable demos, researched craft standards with source links, `NOT X` exclusions, example files, Vocabulary Unlocked cards, and one-click Markdown export).

---

## Domain Lenses & Visual Assets (Progressive Disclosure)

The core [SKILL.md](SKILL.md) stays lean and domain-agnostic. Only the board blueprint and relevant domain lens load on demand:

| File | Role & Focus Areas |
| --- | --- |
| [`assets/board-template.html`](assets/board-template.html) | Studio-grade zero-CDN, CSP-safe living HTML shell: flat hairline panels (zero nested cards), GPU sliding capsules, Compare/Focus view modes, authored keyline SVGs, `0 fps` idle-sleep spring reference demo, light/dark theme sync, and Copy Markdown Brief (`impeccable detect` clean) |
| [`references/visual-board.md`](references/visual-board.md) | Side-pane vs. browser delivery rules, living-board lifecycle, whisper-light chat rule, craft floor & continuity standards, local design studio pairing, and CSP/theme checklist |
| [`references/ui-motion.md`](references/ui-motion.md) | Surface & depth, motion physics, scroll choreography, pointer feedback, typography, plus playable motion/scroll sandbox blueprints |
| [`references/product-ux.md`](references/product-ux.md) | Progressive disclosure, optimistic UI & undo, navigation topology, creation flows, plus clickable UX flow demo blueprints |
| [`references/systems-architecture.md`](references/systems-architecture.md) | Sync topology, idempotency & outbox safety, retries & backpressure, storage shapes, plus interactive failure/retry simulator blueprints |
| [`references/data-quant.md`](references/data-quant.md) | Point-in-time semantics, hybrid retrieval (BM25 + dense + RRF), ELT pipelines, quant validation, plus live AS-OF & search demo blueprints |

Requests outside these four areas (such as CLIs, audio/video workflows, or operations) still run the full visual-first workflow without forcing an ill-fitting lens.

---

## Installation

### Quick Install via `skills` CLI (Cross-Agent)

```bash
npx skills add SEANPNEX/crystallize
```

### Antigravity

Install globally across all workspaces:

```bash
# HTTPS
git clone https://github.com/SEANPNEX/crystallize.git ~/.gemini/config/skills/crystallize

# Or via SSH
git clone git@github.com:SEANPNEX/crystallize.git ~/.gemini/config/skills/crystallize
```

For a single shared team repository, clone or copy into `.agents/skills/crystallize` at the repository root instead.

### Claude Code / Codex / Cursor

```bash
# Claude Code (global)
git clone https://github.com/SEANPNEX/crystallize.git ~/.claude/skills/crystallize

# Claude Code (project-local)
git clone https://github.com/SEANPNEX/crystallize.git .claude/skills/crystallize

# Shared Agent Skills directory (Codex / cross-agent)
git clone https://github.com/SEANPNEX/crystallize.git ~/.agents/skills/crystallize
```

### Updating

```bash
git -C ~/.gemini/config/skills/crystallize pull
```

*(Replace the path with whichever install directory you chose.)*

---

## Usage Guide

### Automatic Triggering

Describe what you want in natural, non-jargon language. `crystallize` activates when intent is exploratory or vocabulary-light:

- **UI & Motion:** *"I'm building a landing page for my macOS utility app. I want that smooth Apple product page feel where elements respond as you scroll, and buttons feel crisp and tactile without feeling gimmicky."*
- **Product & UX:** *"I want a lightweight deal tracker that feels instant like Linear, where I can archive or edit notes fast without annoying confirmation popups, and advanced controls stay out of sight until needed."*
- **Systems & Data/Quant:** *"I'm indexing quarterly filings and financials into a local research tool. Search needs to catch exact tickers and clause numbers, and historical backtests must never accidentally leak restated figures."*

### Explicit Invocation

You can also invoke it directly anytime:

```text
Use crystallize to help me nail down the interaction model and stack before we plan this app.
```

### When Not to Use It

- **Clear, well-specified tasks** (*"Add a Tailwind dark-mode toggle persisted to `localStorage`"*): skip discovery and build directly.
- **Concrete plan stress-testing** (*"Review my 6-step database migration plan for edge cases"*): use `grilling` / `/grill-me`.
- **Single-topic factual lookup** (*"Compare DuckDB vs. ClickHouse compression benchmarks"*): use `research`.

### Defaults & Persistence

- **Visual-First Every Time:** Every discovery round renders and updates `crystallize-board.html` automatically (opening full-height in Antigravity's Side Pane, or in your local browser on other agents), keeping direct chat to a brief 2–3 line orientation plus one question.
- **Zero Workspace Clutter by Default:** The living board stays in the artifact/temp directory during discovery. At the end of Phase 4, use the board's one-click **Copy Markdown Brief** button, proceed straight into planning/implementation, or ask the agent to save `crystallize-brief.md` (or a copy of `crystallize-board.html`) into your workspace.

---

## Example Walkthrough

### Starting Prompt

> *"I want that smooth Apple product page feel for my macOS app landing page, with crisp tactile buttons that don't feel gimmicky."*

### Round 1 — What Appears on `crystallize-board.html` (Side Pane)

Instead of flooding chat with text, the agent builds `crystallize-board.html` with three side-by-side interactive Option Cards:

- **Option A `(Recommended)` — `Scroll Scrubbing`**
  - **Live Demo:** Embedded scrollable mini-viewport where scrolling drives a hardware card's scale and progress bar in continuous two-way lockstep.
  - **Definition & Common Usage:** Animation progress bound directly to scroll offset rather than elapsed time; used in hardware showcases and storytelling heroes.
  - **Example File:** Collapsible `scroll-scrub.css` showing `@supports (animation-timeline: view())` + `Copy` button.
  - **Public Links:** [MDN — CSS scroll-driven animations](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_scroll-driven_animations) · [web.dev — Scroll-driven animations](https://web.dev/articles/scroll-driven-animations).
- **Option B — `Scroll-Triggered Reveal`**
  - **Live Demo:** Embedded mini-scrollbox firing one-shot card reveals on viewport intersection.
  - **Example File:** Collapsible `reveal-observer.js` (`IntersectionObserver`).
  - **Public Link:** [MDN — Intersection Observer API](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API).
- **Option C — `Scroll Snap`**
  - **Live Demo:** Embedded mini-scrollbox magnetically snapping onto full-panel detents.
  - **Example File:** Collapsible `scroll-snap.css` (`scroll-snap-type: y mandatory`).
  - **Public Link:** [MDN — CSS scroll snap](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_scroll_snap).

### Round 1 — What Appears in Direct Chat (Whisper-Light)

> *"I put three playable scroll demos side by side on `crystallize-board.html` along with their CSS/JS files and MDN references. Scroll inside each mini-viewport to compare continuous scrubbing vs. one-shot reveals vs. magnetic snap, then pick the feel you want below."*
> *(Followed by a single `ask_question` prompt with `(Recommended) Scroll Scrubbing` first.)*

### Phase 4 — Interactive Crystallized Brief (Same Board, Updated)

Once Round 2 (button feel) locks, `Scroll Scrubbing`, `Tactile Press Detent`, and `NOT Scroll-Jacking` / `NOT Scroll Snap` are pinned in the top rail. The agent runs live domain best-practice searches and transforms `crystallize-board.html` into the final **Interactive Crystallized Brief**:

- **Retained Winning Demos:** Both chosen scroll and button sandboxes stay interactive right inside the brief.
- **Top-10% Best Practices & Craft Standards (Researched):**
  - *Compositor-only scroll timelines:* Restrict scroll-scrubbed keyframes to `transform`, `opacity`, and `clip-path` so `animation-timeline: view()` runs off the main thread without jank ([web.dev](https://web.dev/articles/scroll-driven-animations)).
  - *Progressive enhancement & reduced motion:* Gate inside `@supports (animation-timeline: view())` and replace displacement motion with ~150ms opacity fades under `prefers-reduced-motion: reduce` ([MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_scroll-driven_animations)).
  - *Pointer-gated tactile feedback:* Gate hover motion behind `@media (hover: hover) and (pointer: fine)` to avoid sticky touch states.
- **Explicit Anti-Patterns (`NOT This`):** `NOT Scroll-Jacking`, `NOT Magnetic Target Pull`, `NOT Scroll Snap` ([MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_scroll_snap)).
- **Vocabulary Unlocked & One-Click Export:** Each new term summarized with definition, common usage, and verified link, plus a **Copy Markdown Brief** button ready to paste into any planner or repo.

---

## Cross-Agent Tool Adaptation

`crystallize` uses rich host tools when present and degrades cleanly when absent:

| Capability | Antigravity (Native) | Cross-Agent Fallback |
| --- | --- | --- |
| **Living interactive board** | Full-height Side-Pane Artifact (`crystallize-board.html`, light/dark synced) | Self-contained `.html` opened in default browser with automatic light/dark fallback |
| **One-by-one decisions** | Structured interactive choices via `ask_question` | Concise numbered options in plain chat |
| **Prior-art, public links & best-practice deepening** | Live web lookup via `search_web` for verified public term links and Phase 4 top-10% craft standards | Explicitly flagged recall-based suggestions + exact queries to verify |
| **Visuals & images** | Playable DOM/Canvas demos + inline SVGs by default; base64 workspace images; optional `image-generator` for moodboards | Playable DOM/Canvas demos + inline SVGs + base64 local images |

---

## Repository Structure

```text
crystallize/
├── SKILL.md                            # Core visual-first 4-phase workflow and trigger metadata
├── assets/
│   └── board-template.html             # Zero-CDN, CSP-safe living HTML board shell
├── references/
│   ├── visual-board.md                 # Visual board delivery, demo, image & CSP blueprint
│   ├── ui-motion.md                    # UI aesthetics, motion, scroll & live demo lens
│   ├── product-ux.md                   # Product flows, disclosure, speed & live demo lens
│   ├── systems-architecture.md         # Sync, reliability, storage & live simulator lens
│   └── data-quant.md                   # Time semantics, hybrid search, quant & live demo lens
├── README.md                           # Installation and usage guide
└── LICENSE                             # GNU General Public License v3.0
```

## License

This project is licensed under the [GNU General Public License v3.0](LICENSE).
