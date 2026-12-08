# UI & Motion Scouting Lens

Load this lens when a user starts from vague visual, spatial, tactile, or motion cues—such as "sleek," "Apple-like," "alive," "tactile," "premium," "smooth scrolling," "editorial," or "snappy"—without naming exact surface treatments, choreography models, or primitives.

## High-Leverage Contrast Axes

Resolve upstream visual/spatial feel before picking micro-details like easing curves or border radii. Surface look-alike terms as contrasting pairs so the user feels the boundary immediately:

- **Surface & Depth**
  - `Flat Hairline Craft` (1px borders, tonal steps, zero blur; crisp dense utility like Linear or Stripe)
  - `Elevated Layered Cards` (soft directional shadow hierarchy separating interactive planes)
  - `Frosted Translucent Glass` (`backdrop-filter` blur + specular edge highlight; requires strict contrast checks)
  - `Tactile Editorial Paper` (warm matte surfaces, subtle grain/texture, print-inspired whitespace)
- **Motion Physics & Continuity**
  - `Spring Physics` (velocity-preserving, naturally interruptible mid-flight; feels alive and physical)
  - `Asymmetric Ease-Out Tween` (fast initiation, calm deceleration; disciplined, calm utility feel)
  - `Shared-Element Spatial Continuity` (FLIP or View Transitions morphing the same element across states instead of popping in/out)
  - `Zero-Latency Snap` (un-animated instant state change; right choice for 100+/day power-user actions and keyboard toggles)
- **Scroll Choreography**
  - `Scroll Scrubbing` (animation timeline bound directly to scroll progress; reverses smoothly when scrolling back)
  - `Scroll-Triggered Reveal` (one-shot threshold entrance when an element enters the viewport)
  - `Scroll Snap` (detented magnetic stops per section or card)
  - `Parallax Depth` (differential layer speed creating foreground/background separation)
- **Pointer & Micro-Interactions**
  - `Tactile Press Detent` (subtle `scale` compression on `:active` + crisp hover state gated to fine pointers)
  - `Directional Hover Spotlight` (cursor-tracked radial highlight along card surfaces or borders)
  - `Magnetic Target Pull` (subtle cursor attraction on primary hero controls—skip on dense UIs)
  - `Inline Contextual Reveal` (secondary actions appear quietly on focus/hover without layout shift)
- **Layout & Information Density**
  - `Bento Grid` (asymmetric modular feature tiles with clear visual focal hierarchy)
  - `Editorial Asymmetric Rail` (generous margins, narrow readable measure, sticky index or marginalia)
  - `Split Master-Detail` (persistent navigation/list pane paired with live detail canvas)
  - `Command-First Minimal Canvas` (uncluttered primary surface with secondary tools tucked behind shortcuts)
- **Typographic Voice**
  - `Editorial Serif + Crisp Sans` (literary warmth paired with utilitarian controls)
  - `Geometric Display + Humanist UI` (modern product clarity with high legibility at small sizes)
  - `Technical Monospace Telemetry` (tabular numbers, aligned readouts, instrument-panel precision)

## Live-Search Targets: Public Examples & Top-10% Best Practices

Use live search both when grounding introduced terms and during Phase 4 before finalizing the implementation direction:

- **Public term examples & canonical references:** Pull clean, verified public links from MDN Web Docs (CSS Scroll-Driven Animations, View Transitions API, WAAPI, Scroll Snap), web.dev motion/performance guides, Apple Human Interface Guidelines, and respected design-engineering writeups (such as Emil Kowalski, Rauno Freiberg, Linear, Stripe, or Vercel) instead of generating synthetic examples.
- **Top-10% best-practice queries before finalizing the plan:** Actively search for current production craft standards matching the workspace stack—compositor-only animation budgets (`transform`, `opacity`, `clip-path`), mid-flight spring interruptibility and retargeting, progressive-enhancement fallbacks for newer CSS APIs, contrast and scrim math on translucent surfaces, `prefers-reduced-motion` opacity fallbacks, and fine-pointer hover gating—preferring native platform/browser primitives before JS runtime libraries.

## Common Traps & Negative Constraints to Probe

Explicitly test whether the user wants to rule out these frequent failure modes:
- **NOT over-animating frequent workflows:** animating 100+/day keyboard shortcuts, tabs, or window resizes feels sluggish fast.
- **NOT scroll-jacking:** overriding native scroll inertia breaks trackpad feel and accessibility.
- **NOT low-contrast translucency:** frosted glass over busy backgrounds fails legibility without controlled scrims.
- **NOT ignoring reduced motion:** every displacement motion needs a `prefers-reduced-motion: reduce` opacity fallback.
- **NOT runtime bloat:** avoid pulling a large animation framework when GPU-composited CSS (`transform`, `opacity`, `clip-path`) handles the job.

## Micro-Preview Guidelines (Opt-In Only)

Keep discovery chat-only by default. Offer an inline micro-preview only when words genuinely risk miscommunication—most often when choosing between motion physics (spring vs. ease-out), scroll feel (scrubbing vs. snap), or surface materiality (hairline vs. elevated vs. frosted).

When the user accepts:
1. Build a compact **2–3 tile side-by-side comparison** using `generative_ui` (or a minimal self-contained HTML snippet).
2. Label each tile directly with its **canonical term** and make every tile immediately interactive (click/hover/scroll inside the tile).
3. Keep it focused purely on the single decision axis being resolved—no fake marketing copy or unrelated layout chrome.
