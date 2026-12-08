# Crystallize

An outward **vocabulary and prior-art scouting skill** for coding agents. Turn vague feelings, rough analogies, and unfamiliar project goals into sharp, implementation-ready briefs before a single line of code is written.

Works natively with **Antigravity** and degrades gracefully across **Claude Code**, **Codex**, **Cursor**, and any [Agent Skills](SKILL.md)-compatible harness. Licensed under the [GNU General Public License v3.0](LICENSE).

---

## Why Crystallize

You can only ask an AI for requirements you already know how to name. When you begin from a rough intuition (*"that smooth Apple scroll feel"*, *"instant like Linear without annoying popups"*, *"make sure my backtest doesn't cheat with revised numbers"*), three common failure modes happen:

1. **Jumping straight into code** lets the model silently collapse your ambiguity into generic defaults.
2. **Purely inward interviewing** (such as vanilla `/grill-me`) only explores decisions inside your existing vocabulary and local codebase, missing canonical patterns and off-the-shelf solutions outside your mental model.
3. **Relying solely on unassisted AI memory** regresses toward the median—an average, boilerplate plan that misses the craft details separating standout implementations from forgettable ones.

`crystallize` addresses all three. Before asking you to commit to decisions, the agent scouts **outward** for canonical industry terminology—explaining every introduced term with its **definition**, **common practitioner usage**, and a **verified public-source example link** instead of throwaway generated demos—alongside sharp contrasting pairs and existing off-the-shelf solutions. Then, once your choices lock, it actively **researches authoritative domain best practices** so the resulting brief sets a **top-10% craft bar** for downstream planning and implementation.

### Boundaries With Adjacent Skills

| Skill | Role | When to Use Instead of `crystallize` |
| --- | --- | --- |
| **`crystallize`** | Stage-0 outward scouting + one-by-one confirmation | You have a vague feel, rough analogy, or unfamiliar domain goal and want canonical terms, prior art, and a sharp brief before building. |
| **`grilling` / `/grill-me`** | Inward decision-tree stress-testing | You already have a concrete plan, PRD, or architecture in mind and want to stress-test edge cases without vocabulary scouting. |
| **`research`** | Deep primary-source investigation | You already know the exact topic or question and want a thorough markdown report. |
| **`domain-modeling`** | Internal repo ubiquitous language & ADRs | You want to pin down your project's own internal business entities and codebase terminology. |

---

## How It Works

`crystallize` runs a disciplined four-phase loop and stops before writing production code until you confirm the brief:

1. **Phase 1 — Fuzzy Input Triage & Local Reconnaissance**
   Inspects your workspace first (dependencies, stack, existing docs) so it never asks about facts already in your repo, separates desired feel from hard constraints, and loads only the matching domain lens from `references/`.
2. **Phase 2 — Outward Vocabulary & Prior-Art Scouting**
   Maps vague descriptions onto canonical industry terms and **contrasting look-alike pairs**, gathering each term's clear definition, common real-world usage, verified public-source reference links, and current libraries or native primitives via live search.
3. **Phase 3 — Discovery-Augmented Grilling (One Decision at a Time)**
   Walks upstream dependencies one decision per turn using **2–4 Translation Cards** (definition, common usage, public example with a verified link, and existing solution/trade-off), marks one `(Recommended)` pick, records explicit **`NOT X` anti-patterns**, and offers opt-in side-by-side interactive micro-previews when visual or motion vibes remain ambiguous.
4. **Phase 4 — Top-10% Best-Practice Deepening & Crystallized Brief**
   Actively searches authoritative domain best practices for the now-locked terms and stack to lift the plan above average AI defaults, then emits a compact, ephemeral in-chat **Crystallized Brief** (with an option to save it to a markdown file in your workspace) ready to feed straight into planning, implementation, or specialized downstream skills.

---

## Domain Lenses (Progressive Disclosure)

The core [SKILL.md](SKILL.md) stays lean and domain-agnostic. Only the relevant scouting lens is loaded on demand:

| Lens | Focus Areas |
| --- | --- |
| [`references/ui-motion.md`](references/ui-motion.md) | Surface & depth, motion physics, scroll choreography, pointer feedback, layout density, typographic voice, opt-in micro-previews |
| [`references/product-ux.md`](references/product-ux.md) | Progressive disclosure, optimistic UI & undo, navigation topology, creation/editing flows, empty/error recovery |
| [`references/systems-architecture.md`](references/systems-architecture.md) | State & sync topology, idempotency & outbox safety, retries & backpressure, storage shapes, transport protocols |
| [`references/data-quant.md`](references/data-quant.md) | Point-in-time semantics, hybrid retrieval (BM25 + dense + RRF), ELT pipelines, walk-forward/purged validation, chart grammar |

Requests outside these four areas (such as CLIs, audio/video workflows, or operations) still run the full core workflow without forcing an ill-fitting lens.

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

Simply describe what you want in natural, non-jargon language. `crystallize` is designed to activate when intent is exploratory or vocabulary-light:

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

### Opt-In Controls

- **Visual / Motion Micro-Previews:** Sessions stay **chat-only by default**. When prose risks misrepresenting a visual or motion choice, the agent will offer an optional 2–3 tile side-by-side interactive comparison before locking the decision.
- **Saving the Brief:** The **Crystallized Brief** is **ephemeral in-chat by default** so it never clutters your repo. At the end of a session, accept the prompt to save it as a markdown file (such as `crystallize-brief.md`) whenever you want to carry it into another session or commit it as a spec.

---

## Example Walkthrough

### Starting Prompt

> *"I want that smooth Apple product page feel for my macOS app landing page, with crisp tactile buttons that don't feel gimmicky."*

### Sample Translation Card Round (1 Decision at a Time)

> **Option A (Recommended) — `Scroll Scrubbing`**
> - **Definition:** An animation model whose playback progress is tied directly to scroll offset rather than wall-clock time, advancing and reversing in continuous lockstep with scroll movement.
> - **Common usage:** Hardware showcases, interactive storytelling heroes, and reading progress indicators where smooth two-way scroll continuity matters.
> - **Public example:** [MDN — CSS scroll-driven animations](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_scroll-driven_animations) and [web.dev — Animate elements on scroll with Scroll-driven animations](https://web.dev/articles/scroll-driven-animations).
> - **Existing solution & trade-off:** Native CSS `animation-timeline: view()` / `scroll()` running off the main thread; skip on dense long-form reading pages where constant motion distracts.
>
> **Option B — `Scroll-Triggered Reveal`**
> - **Definition:** A one-shot, time-based entrance animation that fires once when an element crosses a viewport visibility threshold and then remains static.
> - **Common usage:** Feature grids, pricing cards, and SaaS marketing sections (such as Stripe and Linear landing pages) that want crisp pacing without continuous motion.
> - **Public example:** [MDN — Intersection Observer API](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API).
> - **Existing solution & trade-off:** Native `IntersectionObserver` + CSS transitions; lowest engineering complexity, less tactile continuity than scrubbing.
>
> **Option C — `Scroll Snap`**
> - **Definition:** A layout behavior that magnetically locks a scroll container onto predefined alignment points when a scroll gesture settles.
> - **Common usage:** Horizontal media carousels, card rails, and discrete slide-style launch microsites.
> - **Public example:** [MDN — CSS scroll snap](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_scroll_snap).
> - **Existing solution & trade-off:** Native CSS `scroll-snap-type` and `scroll-snap-align`; can feel restrictive on full-page vertical layouts when users want to skim freely.

### Resulting Crystallized Brief

```markdown
## Crystallized Brief: macOS Utility App Landing Page

**Goal & Constraints:** Single-page marketing site with continuous, responsive scroll choreography and disciplined, fast-feeling controls; zero heavy motion runtime bloat and full `prefers-reduced-motion` support.

### Locked Vocabulary & Patterns
- **`Scroll Scrubbing`** — Hero hardware showcase binds animation progress directly to scroll offset and reverses smoothly on upward scroll ([MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_scroll-driven_animations)).
- **`Scroll-Triggered Reveal`** — Lower feature sections animate in once on viewport intersection without continuous scroll binding ([MDN](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API)).
- **`Tactile Press Detent`** — Primary CTAs use subtle `:active` scale compression and fine-pointer hover states for crisp feedback.

### Top-10% Best Practices & Craft Standards (Researched)
- **Compositor-only scroll timelines:** Restrict scroll-scrubbed keyframes to GPU-composited properties (`transform`, `opacity`, `clip-path`) so `animation-timeline: view()` runs off the main thread without scroll jank ([web.dev](https://web.dev/articles/scroll-driven-animations)).
- **Progressive enhancement & reduced motion:** Gate `animation-timeline` inside `@supports (animation-timeline: view())` so unsupported browsers stay crisp and readable, and replace displacement motion with ~150ms opacity fades under `prefers-reduced-motion: reduce` ([MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_scroll-driven_animations)).
- **Pointer-gated tactile feedback:** Gate hover motion behind `@media (hover: hover) and (pointer: fine)` so touch devices never get sticky hover states.

### Explicit Anti-Patterns (NOT This)
- **NOT `Scroll-Jacking`** — Never override native trackpad inertia.
- **NOT `Magnetic Target Pull`** — Avoid cursor-chasing buttons that feel gimmicky on utility software.
- **NOT `Scroll Snap`** — Allow free skimming without forcing full-screen detents ([MDN](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_scroll_snap)).

### Prior Art, Benchmarks & Existing Solutions
- **Benchmark:** Apple hardware showcases (scroll-linked hero progression) + Linear (hairline card restraint).
- **Selected libraries / standards:** Native CSS Scroll-Driven Animations (`animation-timeline: view()`), `IntersectionObserver`, and GPU-composited CSS transforms.

### Resolved Decisions
1. **Scroll Choreography:** `Scroll Scrubbing` for the hero showcase, `Scroll-Triggered Reveal` for lower feature sections.
2. **Button & Pointer Feel:** `Tactile Press Detent` gated to fine pointers.

### Vocabulary Unlocked
- **`Scroll Scrubbing`** — *Definition:* Animation progress driven directly by scroll offset rather than elapsed time. *Common usage:* Product showcase heroes and scroll-linked storytelling. *Example:* [MDN — CSS scroll-driven animations](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_scroll-driven_animations).
- **`Scroll-Triggered Reveal`** — *Definition:* One-shot entrance animation triggered when an element enters the viewport. *Common usage:* SaaS feature sections and content feeds. *Example:* [MDN — Intersection Observer API](https://developer.mozilla.org/en-US/docs/Web/API/Intersection_Observer_API).
```

---

## Cross-Agent Tool Adaptation

`crystallize` uses rich host tools when present and degrades cleanly when absent:

| Capability | Antigravity (Native) | Cross-Agent Fallback |
| --- | --- | --- |
| **One-by-one decisions** | Structured interactive choices via `ask_question` | Concise numbered options in plain chat |
| **Prior-art, public links & best-practice deepening** | Live web lookup via `search_web` for verified public term links and Phase 4 top-10% craft standards | Explicitly flagged recall-based suggestions + exact queries to verify |
| **Opt-in micro-previews** | Inline interactive widget via `generative_ui` | Minimal self-contained HTML preview or text |

---

## Repository Structure

```text
crystallize/
├── SKILL.md                            # Core 4-phase workflow and trigger metadata
├── references/
│   ├── ui-motion.md                    # UI aesthetics, materiality, motion & scroll lens
│   ├── product-ux.md                   # Product flows, disclosure, speed & UX lens
│   ├── systems-architecture.md         # Sync, reliability, storage & systems lens
│   └── data-quant.md                   # Time semantics, hybrid search, quant & viz lens
├── README.md                           # Installation and usage guide
└── LICENSE                             # GNU General Public License v3.0
```

## License

This project is licensed under the [GNU General Public License v3.0](LICENSE).
