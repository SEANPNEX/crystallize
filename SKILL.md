---
name: crystallize
description: >-
  Scout canonical industry terminology, contrasting patterns, and existing
  off-the-shelf solutions before walking the user through one-by-one
  decision-tree confirmation to produce a sharp, implementation-ready brief.
  Use whenever the user starts from a vague feeling, rough analogy, broad
  project goal, or unfamiliar domain ("something sleek like Linear", "that
  Apple scroll feel", "make it resilient to crashes", "I don't know what this
  pattern is called", "help me figure out what I actually want to build") —
  even if they don't name this skill. Covers UI/motion, product UX,
  systems/architecture, and data/quant workflows. Do not use for already
  well-specified implementation tasks, stress-testing a concrete plan with
  no vocabulary ambiguity (use grilling), deep single-topic research
  (use research), or internal repo glossary modeling (use domain-modeling).
---

# Crystallize

Users can only ask an AI for requirements they already know how to name. When a request starts from a rough vibe, loose analogy, or unfamiliar problem space, jumping straight into code causes the model to collapse ambiguity into generic defaults, while asking raw open-ended questions puts the vocabulary recall burden back on the user.

`crystallize` inverts that dynamic: scout **outward** first for canonical professional terms, sharp contrasting pairs, real-world benchmarks, and existing off-the-shelf solutions, then walk **inward** one decision at a time until intent is locked into a compact, high-density **Crystallized Brief**. Each canonical term acts as a compression key that sharpens every downstream search, plan, and implementation.

**Stop-before-acting rule:** Do not write production code, modify application files, or scaffold project directories until the user confirms the Crystallized Brief (or explicitly tells you to skip discovery and build immediately).

## Tool Adaptation (Cross-Agent)

Adapt gracefully to whichever agent harness is running this skill:

- **Structured questions:** Prefer the host's interactive multiple-choice question tool (such as `ask_question`) when available, placing the recommended choice first and prefixed with `(Recommended)`. Fall back to concise numbered options in plain chat when no question tool exists.
- **Live prior-art scouting:** Use live web search (such as `search_web`) whenever evaluating actively maintained libraries, frameworks, standards, or benchmarks so recommendations reflect current ecosystems rather than stale memory. If web search is unavailable, explicitly flag library or product recommendations as recall-based.
- **Optional micro-previews:** Only when the user opts into a visual or motion comparison, use an inline interactive widget tool (such as `generative_ui`) if available, or fall back to a minimal self-contained HTML preview.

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

- **Separate timeless concepts from fast-moving solutions.** Draw on conceptual judgment to map vague descriptions onto canonical industry terms and **contrasting pairs**—especially close look-alikes that people routinely conflate, because contrast sharpens taste far faster than textbook definitions. Run live web search for actively maintained libraries, platform primitives, standards, and real-world product benchmarks instead of guessing from training memory.
- **Curate tightly (anti-buzzword-soup).** Narrow each decision branch to **2–4 cohesive options** (or a crisp contrasting pair plus a hybrid) that cleanly divide the design space along the axis that matters most right now. Never dump a flat glossary menu of ten terms.
- **Scout reuse vs. build early.** Surface mature libraries, native browser/OS primitives, or standard protocols before assuming bespoke code is needed.

## Phase 3: Discovery-Augmented Grilling (One Decision at a Time)

Walk down the decision tree in **dependency order**, resolving upstream experiential or architectural axes before downstream details (for instance, lock the interaction model before animation easing; lock the state/sync model before table schemas).

- **One decision per turn.** Ask a single decision, present its options clearly, and wait for the user's answer before branching to the next upstream choice. Bundling unrelated decisions blurs trade-offs and turns discovery into a tedious form. *(Only compress into a single-pass summary if the user explicitly asks for a fast overview.)*
- **Use compact Translation Cards.** Right before each question, present **2–4 Translation Cards** kept to 3–4 tight lines each so the user can scan them in seconds:

```markdown
**[Option Label] — `<Canonical Term>`**
- **Feels like / Solves:** Zero-jargon description of the user experience or mechanism.
- **Benchmark:** Recognizable real-world product or pattern (for example Apple product pages, Linear, Stripe).
- **Existing solution & trade-off:** Current library, primitive, or standard to reuse (or native approach), plus when to skip it.
```

- **Always recommend one option.** Mark the strongest fit as `(Recommended)` and give a one-sentence rationale tied directly to the user's stated goal and workspace constraints.
- **Treat negative constraints (`NOT X`) as first-class outputs.** Whenever the user rejects a close look-alike—or when a common default would betray their intent—explicitly record it as an anti-pattern (for example, "`Progressive Disclosure`, explicitly NOT a multi-step wizard" or "`Optimistic UI + Undo Toast`, explicitly NOT blocking confirmation modals"). Explicit exclusions keep downstream execution from drifting back toward generic defaults.
- **Optional visual or motion micro-preview (opt-in only).** Stay chat-only by default. Only when scouting an ambiguous visual, spatial, or motion feel where prose genuinely misleads (such as spring physics vs. ease-out tween, or scroll scrubbing vs. scroll snap), briefly offer: *"Want a quick side-by-side interactive preview of these feels before locking this in?"* If the user says yes, build a tiny, focused 2–3 tile interactive comparison labeled with canonical terms, let them react, and resume grilling.
- **Stop once intent is sharp.** Most sessions converge in **2–5 focused rounds**. Stop grilling as soon as the core vocabulary, key anti-patterns, build-vs.-reuse choices, and primary architectural or UX branches are settled; leave low-stakes implementation defaults for execution.

## Phase 4: Crystallized Brief & Handoff

Once the key branches are resolved, emit a compact **Crystallized Brief** directly in chat using this structure so it can serve as a clean compression key for planning or downstream skills:

```markdown
## Crystallized Brief: <Title>

**Goal & Constraints:** <1–2 sentences summarizing confirmed outcome and hard constraints>

### Locked Vocabulary & Patterns
- **`<Canonical Term>`** — <concrete behavior or mechanism this locks in>

### Explicit Anti-Patterns (NOT This)
- **NOT `<Rejected / Trap Term>`** — <what to avoid and why>

### Prior Art, Benchmarks & Existing Solutions
- **Benchmark:** <real-world product or reference> (borrow: <specific trait>)
- **Selected libraries / standards:** `<tool/lib/primitive>` — <role> *(or native/bespoke + reason)*

### Resolved Decisions
1. **<Decision Axis>:** <Chosen option> *(brief rationale)*

### Vocabulary Unlocked *(include 2–4 bullets when new terms were surfaced)*
- **`<Term>`:** <one-line mental model for future prompts>
```

**Ephemeral by default, persistent on request.** Do not write files to disk unprompted. Right after emitting the brief, ask whether the user would like to:
1. Proceed directly into planning or implementation (or hand off to a specialized downstream skill), or
2. Save the brief as a markdown file in the workspace (such as `crystallize-brief.md` or a path they choose) for reuse in another session.

## Guardrails

- **No buzzword soup:** Cap every confirmation round at 2–4 sharp options; never overwhelm the user with a wall of jargon.
- **No textbook definitions:** Anchor every canonical term in felt experience or concrete problem-solving paired with a recognizable benchmark.
- **No stale library guesses:** Live-search fast-moving packages, frameworks, and browser/platform specs; disclose clearly if search is unavailable.
- **No asking what the repo already answers:** Check workspace files first, and stop grilling as soon as remaining choices are safe execution defaults.
- **No unrequested implementation:** Keep discovery cleanly separated from editing code until the brief is confirmed.
