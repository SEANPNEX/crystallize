---
name: crystallize
description: >-
  Scout canonical industry terminology (with full definitions, common usage,
  and public-source examples), contrasting patterns, and existing off-the-shelf
  solutions, then walk the user through one-by-one decision-tree confirmation
  and actively research domain best practices to produce a top-10%
  implementation-ready brief. Use whenever the user starts from a vague
  feeling, rough analogy, broad project goal, or unfamiliar domain ("something
  sleek like Linear", "that Apple scroll feel", "make it resilient to crashes",
  "I don't know what this pattern is called", "help me figure out what I
  actually want to build") — even if they don't name this skill. Covers
  UI/motion, product UX, systems/architecture, and data/quant workflows. Do not
  use for already well-specified implementation tasks, stress-testing a
  concrete plan with no vocabulary ambiguity (use grilling), deep single-topic
  research (use research), or internal repo glossary modeling (use
  domain-modeling).
---

# Crystallize

Users can only ask an AI for requirements they already know how to name. When a request starts from a rough vibe, loose analogy, or unfamiliar problem space, jumping straight into code causes the model to collapse ambiguity into generic defaults, while asking raw open-ended questions puts the vocabulary recall burden back on the user.

Equally important, unassisted AI planning regresses toward the median—an average, boilerplate plan. `crystallize` solves both problems: scout **outward** first for canonical professional terms (explained clearly with definitions, common usage, and real public-source examples), contrasting pairs, and existing off-the-shelf solutions; walk **inward** one decision at a time; then actively **research authoritative domain best practices** for the locked decisions so the resulting **Crystallized Brief** sets a **top-10% craft bar** for downstream planning and implementation.

**Stop-before-acting rule:** Do not write production code, modify application files, or scaffold project directories until the user confirms the Crystallized Brief (or explicitly tells you to skip discovery and build immediately).

## Tool Adaptation (Cross-Agent)

Adapt gracefully to whichever agent harness is running this skill:

- **Structured questions:** Prefer the host's interactive multiple-choice question tool (such as `ask_question`) when available, placing the recommended choice first and prefixed with `(Recommended)`. Fall back to concise numbered options in plain chat when no question tool exists.
- **Live prior-art & best-practice scouting:** Use live web search (such as `search_web`) for three core purposes: (1) verifying current libraries, primitives, and standards, (2) finding authoritative public reference URLs for terms and examples, and (3) actively researching domain best practices before locking the brief and implementation direction. If web search is unavailable, explicitly flag recommendations and craft standards as recall-based and suggest exact search queries to verify.
- **Link integrity:** Emit only clean, canonical public URLs (official documentation, W3C/IETF specs, GitHub repos, respected engineering blogs, live demos) verified in search results. Never paste opaque search-engine redirect blobs or fabricate guessed deep URLs; when a tool only surfaces opaque redirects without exposing a canonical URL, cite the exact public source title and domain cleanly instead of guessing a path.
- **Optional micro-previews:** Only when the user opts into an interactive visual or motion comparison, use an inline widget tool (such as `generative_ui`) if available, or fall back to a minimal self-contained HTML preview.

## Phase 1: Fuzzy Input Triage & Local Reconnaissance

1. **Inspect local facts first.** Before asking the user anything, inspect the active workspace (manifests, dependencies, design tokens, directory structure, existing docs) to uncover factual constraints automatically. Never ask the user about facts already sitting in their codebase.
2. **Decompose the prompt silently** into three buckets:
   - *Desired feel or outcome* (what the user wants it to feel like or achieve)
   - *Hard constraints* (explicit stack, platform, budget, latency, or non-negotiables)
   - *Ambiguity hotspots* (axes where two competent engineers would build completely different things)
3. **Load only the relevant domain lens.** Pick one primary lens (and optionally one secondary lens if the request genuinely spans two areas) and read only those reference files:
   - [UI & Motion Lens](./references/ui-motion.md) — visual aesthetics, materiality/lighting, motion physics, scroll and pointer interactions, typography, layout rhythm.
   - [Product & UX Lens](./references/product-ux.md) — user flows, navigation/information architecture, onboarding, feedback/undo, progressive disclosure, error recovery.
   - [Systems & Architecture Lens](./references/systems-architecture.md) — state and sync models, reliability/retries, concurrency, caching, storage/API design, local-first vs. distributed trade-offs.
   - [Data & Quant Lens](./references/data-quant.md) — data pipelines, search/retrieval, analytics, financial/quantitative modeling, evaluation rigor, chart grammar.

   If the request sits outside these four areas (for example developer CLIs, audio/video workflows, or operations), apply the same core workflow without forcing an ill-fitting lens.

## Phase 2: Outward Vocabulary & Prior-Art Scouting

Before posing the first decision, scout the option space outward:

- **Separate timeless concepts from fast-moving solutions.** Draw on conceptual judgment to map vague descriptions onto canonical industry terms and **contrasting pairs**—especially close look-alikes that people routinely conflate, because contrast sharpens taste faster than isolated labels.
- **Gather complete public grounding for every term you plan to introduce.** For each candidate term, prepare its clear practitioner **definition**, **common real-world usage**, and a **concrete public example with a verified link** (official docs, specs, engineering posts, design systems, or live demos—no need to fabricate synthetic examples when public sources illustrate it directly).
- **Curate tightly (anti-buzzword-soup).** Narrow each decision branch to **2–4 cohesive options** (or a crisp contrasting pair plus a hybrid) that cleanly divide the design space along the axis that matters most right now. Never dump a flat glossary menu of ten terms.
- **Scout reuse vs. build early.** Surface mature libraries, native browser/OS primitives, or standard protocols via live search before assuming bespoke code is needed.

## Phase 3: Discovery-Augmented Grilling (One Decision at a Time)

Walk down the decision tree in **dependency order**, resolving upstream experiential or architectural axes before downstream details (for instance, lock the interaction model before animation easing; lock the state/sync model before table schemas).

- **One decision per turn.** Ask a single decision, present its options clearly, and wait for the user's answer before branching to the next upstream choice. Bundling unrelated decisions blurs trade-offs and turns discovery into a tedious form. *(Only compress into a single-pass summary if the user explicitly asks for a fast overview.)*
- **Explain every introduced term via compact Translation Cards.** Right before each question, present **2–4 Translation Cards** so the user understands every term completely without needing synthetic throwaway demos:

```markdown
**[Option Label] — `<Canonical Term>`**
- **Definition:** Plain-language explanation of what this concept or pattern actually is.
- **Common usage:** How and where practitioners typically apply it in real products or systems (and when it fits vs. misfires).
- **Public example:** Concrete real-world example backed by a verified public link — e.g., `[Source Title](https://...)` *(prefer public docs, specs, demos, or engineering posts rather than generating synthetic examples)*.
- **Existing solution & trade-off:** Current library, native primitive, or standard to reuse, plus when to skip it.
```

- **Always recommend one option.** Mark the strongest fit as `(Recommended)` and give a one-sentence rationale tied directly to the user's stated goal and workspace constraints.
- **Treat negative constraints (`NOT X`) as first-class outputs.** Whenever the user rejects a close look-alike—or when a common default would betray their intent—explicitly record it as an anti-pattern (for example, "`Progressive Disclosure`, explicitly NOT a multi-step wizard" or "`Optimistic UI + Undo Toast`, explicitly NOT blocking confirmation modals"). Explicit exclusions keep downstream execution from drifting back toward generic defaults.
- **Optional visual or motion micro-preview (opt-in only).** Public source links are the default for illustrating terms, and sessions stay chat-only by default. Only when scouting an ambiguous visual, spatial, or motion feel where static references still leave doubt (such as spring physics vs. ease-out tween, or scroll scrubbing vs. scroll snap), briefly offer: *"Want a quick side-by-side interactive preview of these feels before locking this in?"* If the user says yes, build a tiny 2–3 tile interactive comparison labeled with canonical terms, let them react, and resume grilling.
- **Stop once intent is sharp.** Most sessions converge in **2–5 focused rounds**. Stop grilling as soon as the core vocabulary, key anti-patterns, build-vs.-reuse choices, and primary architectural or UX branches are settled; leave low-stakes implementation defaults for execution.

## Phase 4: Top-10% Best-Practice Deepening & Crystallized Brief

### Step 4A: Active Best-Practice Search (Top-10% Craft Bar)

Before emitting the brief or pinning down an implementation plan, **do not rely on model memory alone**. Take the now-locked canonical terms, chosen stack/libraries, and target use case, and run **1–3 targeted live web searches** hunting for authoritative domain best practices, official architecture/HIG/RFC guides, production invariants, performance or correctness budgets, and subtle pitfalls (for example: `"<locked term>" "<stack>" production best practices` or respected practitioner engineering writeups).

*Why:* Unassisted AI planning produces median, generic blueprints. Searching domain best practices *after* locking the exact canonical vocabulary surfaces the specific craft details—interruptibility, accessibility semantics, idempotency lifecycles, point-in-time invariants, edge-case guards—that lift the implementation plan into the **top 10%**. *(If live search is unavailable in the host harness, explicitly mark the craft standards as recall-based and list 2–3 exact queries to verify before implementation.)*

### Step 4B: Emit the Crystallized Brief

Emit a compact **Crystallized Brief** directly in chat using this structure so every researched craft standard and canonical term carries cleanly into planning or downstream skills:

```markdown
## Crystallized Brief: <Title>

**Goal & Constraints:** <1–2 sentences summarizing confirmed outcome and hard constraints>

### Locked Vocabulary & Patterns
- **`<Canonical Term>`** — <concise definition + concrete behavior locked in here> ([Reference](https://...))

### Top-10% Best Practices & Craft Standards (Researched)
- **<Craft Standard / Invariant>:** <specific domain best practice found via live search that elevates execution above an average plan, and how to apply it here> ([Source](https://...))

### Explicit Anti-Patterns (NOT This)
- **NOT `<Rejected / Trap Term>`** — <what to avoid and why>

### Prior Art, Benchmarks & Existing Solutions
- **Benchmark:** <real-world product or public reference> — borrow: <specific trait> ([Link](https://...))
- **Selected libraries / standards:** `<tool/lib/primitive>` — <role> *(or native/bespoke + reason)*

### Resolved Decisions
1. **<Decision Axis>:** <Chosen option> *(brief rationale)*

### Vocabulary Unlocked *(for newly introduced terms)*
- **`<Term>`** — *Definition:* <clear definition>. *Common usage:* <how teams typically use it>. *Example:* <[Public Source](https://...)>.
```

**Ephemeral by default, persistent on request.** Do not write files to disk unprompted. Right after emitting the brief, ask whether the user would like to:
1. Proceed directly into planning or implementation (or hand off to a specialized downstream skill), or
2. Save the brief as a markdown file in the workspace (such as `crystallize-brief.md` or a path they choose) for reuse in another session.

## Guardrails

- **No buzzword soup:** Cap every confirmation round at 2–4 sharp options; never overwhelm the user with a wall of jargon.
- **Explain every term completely with public sources:** Whenever introducing a canonical term, state its clear definition, common practitioner usage, and a concrete public example with a verified link rather than vague hand-waving or throwaway generated examples.
- **Beat median AI plans with active best-practice search:** Before finalizing a brief or implementation plan, actively search domain best practices so the resulting plan embodies top-10% craft instead of average unassisted defaults.
- **Clean verified links only:** Include only canonical public URLs confirmed via live search (never fabricate deep links or paste opaque search-engine redirect blobs); disclose clearly if web search is unavailable.
- **No asking what the repo already answers:** Check workspace files first, and stop grilling once remaining choices are safe execution defaults.
- **No unrequested implementation:** Keep discovery cleanly separated from editing code until the brief is confirmed.
