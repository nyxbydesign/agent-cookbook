# UI coherence

Make every change look and behave like it belongs in the same project. Read this before creating or changing any user interface, including one screen, control, keyboard, dialog, or visual state.

## Start with the project

Read the current project design guide, approved designs, theme and tokens, shared components, and relevant neighboring screens. Use the actual project and target platform as the reference. Reuse its components, tokens, variants, and interaction patterns. If guidance and implementation disagree, use known approved patterns for unaffected work and bring the ambiguity to the design owner instead of inventing another default.

## OPS owns the design guide

If no guide exists, project OPS coordinates an inventory of the real UI and drafts the tracked project design guide with the user, normally as DESIGN.md or in the repository's existing design-doc location. A specialist can collect examples or prototype alternatives, but OPS takes material choices to the user and turns the agreed choices into a project-wide reference. A new project starts from actual user-approved design decisions, not assumed defaults. Use the designated design owner when there is no OPS coordinator; if none is designated, clarify ownership instead of choosing a new design unilaterally.

Link the guide from the project's normal agent or contributor entry point. Separate patterns already in use, choices the user has approved, and proposals still open. Keep work on established patterns moving while open choices are resolved; don't treat proposals as decided. OPS ownership of the guide does not authorize implementation or a retrofit of unrelated screens.

## What the guide records

- Foundations: font families and fallbacks; typography roles, weights, sizes and line heights; semantic colors and themes; spacing and sizing scale; layout, insets, radii, elevation, icons and motion, as applicable. Link to the actual theme and token sources and call out intentional platform differences.
- Components: canonical navigation, headers, cards, buttons, inputs, toggles, dialogs, and feedback. Link to representative implementations, variants, and when to use them.
- Behavior: focus, keyboard and touch, accessibility, responsive layouts, and supported loading, empty, error, disabled, and interactive states. Record the expected first paint and any layout stability rules.

Implementers use the guide and shared components as the contract. Propose new reusable patterns or deliberate exceptions to OPS; update the guide and component source together once the design owner has accepted the decision. Verify the affected UI against its closest approved example in the relevant state and target size. A small visual change usually needs one focused check, not a full-project screenshot sweep.
