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

## Interactive Board Demo & Visual Blueprints (Default Every Round)

Render a real, tactile mini-sandbox on every Option Panel in `crystallize-board.html` so the user feels the exact motion, scroll, or surface difference before deciding—avoiding naive linear tweens, toy placeholders, or idle CPU burn:

- **Scroll choreography:** Embed an inner scrollable container (`height: 180px; overflow-y: auto`) where scrolling drives a live progress bar/card transform (`Scroll Scrubbing`), fires a one-shot reveal (`Scroll-Triggered Reveal`), or magnetically locks onto discrete stops (`Scroll Snap`).
- **Motion physics & spatial continuity:** Wire a clickable toggle, segmented control, or drawer that users can rapidly interrupt mid-flight to compare damped `Spring Physics` (sub-stepped `requestAnimationFrame` spring solver with strict `0 fps` idle sleep) against custom-curve `Asymmetric Ease-Out` (`cubic-bezier(0.23, 1, 0.32, 1)`), shared GPU sliding capsules (`cubic-bezier(0.32, 0.72, 0, 1)`), and `Zero-Latency Snap`.
- **Surface, material & telemetry:** Place interactive surfaces over a subtle patterned backdrop with live contrast readouts comparing `Flat Hairline Craft`, `Elevated Layered Cards`, and `Frosted Translucent Glass` (no CSS dark-glow halos or nested bordered cards).
- **Leverage installed frontend skills & local studios:** When curated frontend skills (`animate`, `dashboard-craft`, `ui-styling`, `glisse`, `emil-design-eng`, `impeccable`) or a local design template catalog (such as `~/workspace/frontend_design/INDEX.md`) exist in the environment, draw proven interactive demo mechanics, HiDPI Canvas2D/SVG primitives, and verified palettes directly from them.
- **Inserted example files:** Attach concise, copyable snippets (`scroll-scrub.css`, `spring-drawer.tsx`, `tokens.css`) or a real excerpt from the user's stylesheet/component showing the before/after integration point.
- **Raster images (moodboards only):** Use crisp DOM/CSS/SVG/Canvas demos by default; call `image-generator` (embedded as base64 data URI) only when comparing rich visual/aesthetic moodboards where raster texture genuinely guides taste.
