---
name: crystallize
description: >-
  Scout canonical industry terminology (with full definitions, common usage,
  and verified public-source examples), contrasting patterns, and existing
  off-the-shelf solutions, presenting every discovery round on a living
  interactive HTML board (with live playable demos, inspectable example files,
  diagrams/images, and public links) while keeping chat light, then actively
  research domain best practices to produce a top-10% implementation-ready
  brief. Use whenever the user starts from a vague feeling, rough analogy,
  broad project goal, or unfamiliar domain ("something sleek like Linear",
  "that Apple scroll feel", "make it resilient to crashes", "I don't know what
  this pattern is called", "help me figure out what I actually want to build")
  — even if they don't name this skill. Covers UI/motion, product UX,
  systems/architecture, and data/quant workflows. Do not use for already
  well-specified implementation tasks, stress-testing a concrete plan with
  no vocabulary ambiguity (use grilling), deep single-topic research
  (use research), or internal repo glossary modeling (use domain-modeling).
---

# Crystallize

Users can only ask an AI for requirements they already know how to name—and popping up walls of unfamiliar terms in direct chat still leaves abstract concepts hard to grasp. Meanwhile, unassisted AI planning regresses toward the median, producing average boilerplate plans.

`crystallize` solves both problems by making discovery **visual-first** and **research-backed**. Before asking you to commit to decisions, the agent scouts **outward** for canonical terms, sharp contrasting pairs, existing solutions, concrete example files, and verified public links, then renders them on a **living interactive HTML board** (`crystallize-board.html`) with playable live demos and crisp diagrams while keeping chat brief. Once core choices lock, it actively **researches authoritative domain best practices** so the resulting **Interactive Crystallized Brief** sets a **top-10% craft bar** for downstream planning and implementation.

**Stop-before-acting rule:** Do not write production code, modify application files, or scaffold project directories until the user confirms the Crystallized Brief (or explicitly tells you to skip discovery and build immediately).

## Tool Adaptation (Cross-Agent)

Adapt gracefully to whichever agent harness is running this skill:

- **Living interactive HTML board (default — every round):**
  - *Antigravity:* Read [Visual Board Blueprint](./references/visual-board.md) and start from [Board Template](./assets/board-template.html). Write and update a single living standalone artifact at `<artifact_dir>/crystallize-board.html` via `write_file` (`ArtifactMetadata: { UserFacing: true, RequestFeedback: false }`, `Overwrite: true` on later rounds) so it opens full-height in the Side Pane. Do not use `<agent-embed>`.
  - *Other agents (Claude Code, Codex, Cursor):* Write and update a single self-contained `.html` file (such as `/tmp/crystallize-<slug>.html`) and open it in the user's browser on Round 1.
- **Structured questions:** Prefer the host's interactive multiple-choice question tool (such as `ask_question`) when available, placing the recommended choice first and prefixed with `(Recommended)`. Fall back to concise numbered options in plain chat when no question tool exists.
- **Live prior-art & best-practice scouting:** Use live web search (such as `search_web`) to (1) verify current libraries, primitives, and standards, (2) obtain verified canonical public links for introduced terms, and (3) actively research domain best practices before locking the brief. If web search is unavailable, explicitly flag recommendations and craft standards as recall-based and suggest exact queries to verify.
- **Link integrity:** Emit only clean, canonical public URLs (official docs, specs, GitHub repos, respected engineering blogs, live demos) confirmed in search results. Never paste opaque search-engine redirect blobs or fabricate guessed deep URLs; when a tool only surfaces opaque redirects without exposing a canonical URL, cite the exact public source title and domain cleanly instead of guessing a path.
- **Visuals & images:** Default to playable DOM/Canvas demos plus crisp inline SVG diagrams/wireframes. Embed local workspace screenshots or files as base64 data URIs (`data:image/...;base64,...`)—never raw `file://` image paths or unverified remote `<img>` URLs. Call raster image generation (`image-generator` / `generate_image`) only when comparing visual/aesthetic moodboards where raster texture truly aids judgment.
- **Frontend studio & skill pairing:** When installed frontend design/motion skills (such as `animate`, `dashboard-craft`, `ui-styling`, `impeccable`) or a local design template catalog exist in the environment, consult them during UI, motion, or dashboard rounds so interactive board demos reflect production craft rather than rough mockups.

## Phase 1: Fuzzy Input Triage & Local Reconnaissance

1. **Inspect local facts first.** Before asking the user anything, inspect the active workspace (manifests, dependencies, design tokens, directory structure, existing docs) to uncover factual constraints automatically. Never ask the user about facts already sitting in their codebase.
2. **Decompose the prompt silently** into three buckets:
   - *Desired feel or outcome* (what the user wants it to feel like or achieve)
   - *Hard constraints* (explicit stack, platform, budget, latency, or non-negotiables)
   - *Ambiguity hotspots* (axes where two competent engineers would build completely different things)
3. **Load the board blueprint and only the relevant domain lens.** Read [Visual Board Blueprint](./references/visual-board.md) and [Board Template](./assets/board-template.html) on Round 1, plus one primary domain lens (and optionally one secondary lens if the request spans two areas):
   - [UI & Motion Lens](./references/ui-motion.md) — visual aesthetics, materiality/lighting, motion physics, scroll and pointer interactions, typography, layout rhythm.
   - [Product & UX Lens](./references/product-ux.md) — user flows, navigation/information architecture, onboarding, feedback/undo, progressive disclosure, error recovery.
   - [Systems & Architecture Lens](./references/systems-architecture.md) — state and sync models, reliability/retries, concurrency, caching, storage/API design, local-first vs. distributed trade-offs.
   - [Data & Quant Lens](./references/data-quant.md) — data pipelines, search/retrieval, analytics, financial/quantitative modeling, evaluation rigor, chart grammar.

   If the request sits outside these four areas (for example developer CLIs, audio/video workflows, or operations), apply the same visual-first workflow without forcing an ill-fitting lens.

## Phase 2: Outward Vocabulary, Demo & Prior-Art Scouting

Before posing the first decision, scout the option space outward:

- **Separate timeless concepts from fast-moving solutions.** Map vague descriptions onto canonical industry terms and **contrasting pairs**—especially close look-alikes that people routinely conflate, because direct contrast sharpens taste faster than isolated labels.
- **Prepare complete visual & public grounding for every candidate term.** For each option you plan to render on the board, prepare:
  1. A **playable interactive demo** (clickable, scrollable, or toggleable DOM/CSS/SVG/Canvas interaction) so the user can feel or observe the behavior directly;
  2. A clear practitioner **definition** and **common real-world usage**;
  3. An **inspectable example file** (code, SQL, CSS, JSON, schema, or a real excerpt/snippet from the user's workspace);
  4. An **inline SVG diagram** (or base64 image where relevant) plus a **verified public reference link**;
  5. Mature off-the-shelf libraries or native primitives vs. bespoke trade-offs.
- **Curate tightly (anti-buzzword-soup).** Narrow each decision branch to **2–4 cohesive options** that cleanly divide the design space along the axis that matters most right now.

## Phase 3: Visual-First Discovery Grilling (One Decision at a Time)

Walk down the decision tree in **dependency order**, resolving upstream experiential or architectural axes before downstream details (for instance, lock the interaction model before animation easing; lock the state/sync model before table schemas).

- **Build or update the living board FIRST on every round.** Before asking the user anything in chat, write/update `crystallize-board.html`:
  - Pin every previously locked choice (`✓ Axis: Term`) and rejected exclusion (`✕ NOT Term`) into the top `#locked-rail` (hidden on Round 1).
  - Render **2–4 visual Option Cards** on `#active-stage`, marking the best fit `(Recommended)` with a one-sentence rationale tied to the user's goal and workspace constraints.
  - Ensure every card includes its working playable demo, crisp Definition + Common Usage, inspectable Example File drawer, inline SVG or base64 visual when helpful, Existing Solution & Trade-off, and verified Public Link chips.
- **Keep direct chat whisper-light.** Never dump full markdown Translation Cards, term lists, or long code blocks into chat. Send only:
  1. **2–3 sentences** framing the current decision axis and telling the user what to try on the board,
  2. A clickable link to the updated `crystallize-board.html`, and
  3. The single decision via `ask_question` (recommended option first as `(Recommended)`).
- **One decision per turn.** Wait for the user's answer before branching to the next upstream choice. *(Compress only if the user explicitly asks for a single-pass summary.)*
- **Capture negative constraints (`NOT X`) as first-class outputs.** Pin rejected look-alikes and common traps into `#locked-rail` (for example, `NOT Multi-Step Wizard` or `NOT Blocking Confirmation Modal`) so downstream execution never drifts back toward generic defaults.
- **Stop once intent is sharp.** Most sessions converge in **2–5 focused rounds**. Stop grilling once core vocabulary, key anti-patterns, build-vs.-reuse choices, and primary architectural or UX branches are settled; leave low-stakes implementation defaults for execution.

## Phase 4: Top-10% Best-Practice Deepening & Interactive Crystallized Brief

### Step 4A: Active Best-Practice Search (Top-10% Craft Bar)

Before locking the brief or pinning down an implementation plan, **do not rely on model memory alone**. Take the now-locked canonical terms, chosen stack/libraries, and target use case, and run **1–3 targeted live web searches** hunting for authoritative domain best practices, official architecture/HIG/RFC guides, production invariants, performance or correctness budgets, and subtle pitfalls.

*Why:* Unassisted AI planning produces average, generic blueprints. Searching domain best practices *after* locking exact canonical vocabulary surfaces the specific craft standards—interruptibility, accessibility semantics, idempotency lifecycles, point-in-time invariants, edge-case guards—that elevate the plan into the **top 10%**. *(If web search is unavailable, explicitly flag craft standards as recall-based and list 2–3 exact queries to verify before implementation.)*

### Step 4B: Transform the Living Board into the Interactive Crystallized Brief

Update the **same living `crystallize-board.html`** into the complete **Interactive Crystallized Brief**:
- Hide `#active-stage`, unhide `#brief-stage` and `#copy-brief-btn`, and update `#phase-pill` to `Phase 4 · Crystallized Brief`.
- Retain the **winning playable demos** alongside **Goal & Constraints**, **Top-10% Best Practices & Craft Standards (Researched)** with verified public links, **Explicit Anti-Patterns (`NOT X`)**, **Prior Art & Selected Solutions**, **Inspectable Example Files**, **Resolved Decisions**, and **Vocabulary Unlocked** cards (definition + common usage + verified public link).
- Populate `#crystallize-brief-md` with the clean Markdown version of the brief so the user can copy it in one click.

Post a **compact summary** in chat linking the finalized `crystallize-board.html`. Keep the brief **ephemeral by default** (do not write workspace files unprompted), and ask whether the user wants to:
1. Proceed directly into planning or implementation (or hand off to a specialized downstream skill), or
2. Save a standalone `crystallize-brief.md` (or copy of `crystallize-board.html`) into the workspace for reuse across sessions.

## Guardrails

- **Visual-first every time:** Always render and update `crystallize-board.html` before asking each decision; never dump walls of unfamiliar terms in direct chat.
- **Real playable demos & example files:** Every option card must include a genuinely interactive demo and inspectable example file/snippet—zero static placeholders, zero broken `<img>` tags, zero non-allowlisted CDNs.
- **Full public-source term grounding:** Every introduced term includes its clear definition, common practitioner usage, and a verified public reference link.
- **Beat median AI plans with active best-practice search:** Always run targeted domain best-practice searches in Phase 4A before locking the brief so downstream execution hits top-10% craft.
- **Clean verified links only:** Emit canonical public URLs confirmed via live search (never fabricate deep links or paste opaque search-engine redirect blobs); disclose clearly if web search is unavailable.
- **Inspect first, act only on confirmation:** Check workspace files before asking, and never write production code until the Crystallized Brief is confirmed.
