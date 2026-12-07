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

## Live-Search Targets

Before locking implementation patterns or components, live-search for:
- Reference products renowned for that exact flow (such as Linear for issue triage, Raycast for command palettes, Stripe for dense financial tables, Notion for block editing, Superhuman for keyboard triage).
- Current WAI-ARIA Authoring Practices Guide (APG) keyboard and focus semantics for any custom widget (combines, drawers, tabs, dialogs).
- Actively maintained accessible headless component libraries matching the workspace's frontend stack.

## Common Traps & Negative Constraints to Probe

Explicitly verify which common UX anti-patterns the user wants ruled out:
- **NOT confirmation-dialog spam:** asking "Are you sure?" on reversible actions trains users to click through blindly; prefer `Optimistic UI + Undo Toast`.
- **NOT hover-only critical controls:** hiding essential actions behind hover breaks touch devices, keyboard users, and discoverability.
- **NOT settings-screen escape hatches:** adding ten toggles instead of choosing one strong default pushes product design onto the user.
- **NOT dead-end empty states:** landing a new user on an empty table with no guided first action stalls activation.
- **NOT premature setup walls:** forcing lengthy configuration or account creation before demonstrating core value.
