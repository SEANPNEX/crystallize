# Product & UX Scouting Lens

Load this lens when a user describes a rough workflow feeling or product goal—such as "easy onboarding," "power-user friendly without clutter," "feels instant," "clean way to edit items," or "graceful error handling"—without naming the interaction architecture or UX patterns.

## High-Leverage Contrast Axes

Lock the user's primary mental model and navigation shape before refining individual screens or forms:

- **Complexity Disclosure**
  - `Progressive Disclosure` (surface core controls first; reveal advanced options contextually when needed)
  - `Guided Multi-Step Wizard` (linear sequential steps with explicit progress; helpful for rare, high-stakes setup, tedious for repeat work)
  - `Opinionated Defaults + Escape Hatch` (ship smart defaults that work immediately, with an unobtrusive override for edge cases)
  - `Command Palette First` (keyboard-invoked action bar like `Cmd+K` consolidating deep commands without toolbar clutter)
- **Perceived Speed & Action Feedback**
  - `Optimistic UI + Undo Toast` (apply changes immediately in the UI and offer a timed undo banner instead of making the user wait or confirm)
  - `Stale-While-Revalidate` (render cached state instantly on navigation while refreshing quietly in the background)
  - `Skeleton Shimmer` (preserve spatial layout during genuine cold loads to prevent jarring content jumps)
  - `Blocking Confirmation Modal` (interrupt flow to verify intent—reserve strictly for destructive or irreversible actions)
- **Navigation & Workspace Topology**
  - `Master-Detail Split View` (browse list on one side, inspect/edit selected item inline without losing scroll context)
  - `Peek Drawer / Side Sheet` (slide secondary details over the current view so users stay anchored in their primary canvas)
  - `Stacked Breadcrumb Drilldown` (deep hierarchical focus with explicit path back up; suits nested documents or file trees)
  - `Tabbed Multi-View Workspace` (parallel contexts for users switching rapidly across distinct tasks)
- **Creation & Editing Flows**
  - `Inline Direct Manipulation` (click to edit in place with automatic save; lowest friction for frequent tweaks)
  - `Quick-Capture Modal / Popover` (global shortcut opens a lean creation box from anywhere without leaving the current view)
  - `Slash-Command Canvas` (freeform editor where `/` inserts structured blocks on demand)
  - `Structured Form with Smart Defaults` (explicit submit boundary when validation, review, or multi-field consistency matters)
- **Empty, Partial & Error States**
  - `Actionable Empty State` (starter templates, one-click sample data, or direct primary CTA instead of a blank screen)
  - `Inline Non-Blocking Recovery` (field-level guidance or retry action right where failure occurred, preserving user input)
  - `Graceful Degradation` (keep read/local workflows usable when a secondary integration or network call is down)

## Live-Search Targets: Public Examples & Top-10% Best Practices

Use live search both when grounding introduced terms and during Phase 4 before finalizing the implementation direction:

- **Public term examples & canonical references:** Pull clean, verified public links from the WAI-ARIA Authoring Practices Guide (APG), Nielsen Norman Group UX pattern guides, the Linear Method, Stripe/Figma/Raycast design-engineering writeups, and accessible headless component docs (such as Radix, Base UI, or React Aria) rather than inventing synthetic examples.
- **Top-10% best-practice queries before finalizing the plan:** Actively search for high-craft interaction invariants matching the workspace stack—keyboard roving `tabindex` and focus restoration on close for custom widgets (comboboxes, drawers, tabs, dialogs), optimistic UI rollback and conflict-recovery UX, perceived-latency budgets (100ms instant feedback and 1s flow continuity), actionable empty-state activation flows, and non-destructive validation that preserves user input on error.

## Common Traps & Negative Constraints to Probe

Explicitly verify which common UX anti-patterns the user wants ruled out:
- **NOT confirmation-dialog spam:** asking "Are you sure?" on reversible actions trains users to click through blindly; prefer `Optimistic UI + Undo Toast`.
- **NOT hover-only critical controls:** hiding essential actions behind hover breaks touch devices, keyboard users, and discoverability.
- **NOT settings-screen escape hatches:** adding ten toggles instead of choosing one strong default pushes product design onto the user.
- **NOT dead-end empty states:** landing a new user on an empty table with no guided first action stalls activation.
- **NOT premature setup walls:** forcing lengthy configuration or account creation before demonstrating core value.

## Interactive Board Demo & Example-File Blueprints

Make every UX pattern immediately clickable on `crystallize-board.html` instead of describing flows in prose:

- **Perceived speed & feedback:** Render a mini list of 3 items with an Archive/Delete action so the user can click through `Optimistic UI + Undo Toast` (instant removal + timed Undo banner) vs. a `Blocking Confirmation Modal` ("Are you sure?" dialog) and feel the friction gap immediately.
- **Complexity disclosure:** Build a live mini settings/filter panel comparing `Progressive Disclosure` (1 primary control + "Advanced" reveal) against a stepped `Guided Multi-Step Wizard` or a keyboard-triggered `Command Palette` (`Cmd+K` / button).
- **Workspace topology:** Render a compact clickable mini-canvas letting the user select rows to feel `Master-Detail Split View` vs. a slide-over `Peek Drawer / Side Sheet`.
- **Inserted example files:** Include realistic, inspectable artifacts (`undo-toast.tsx`, `aria-focus-checklist.md`, or a real component/route excerpt from the user's workspace) plus crisp inline SVG user-flow diagrams when states branch.
