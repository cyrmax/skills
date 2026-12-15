---
name: web-accessibility
description: >-
  Design, implement, debug, or review web UI accessibility: semantics, keyboard and focus,
  forms, dynamic updates, contrast, reflow, motion, and media. Use for ordinary work that
  affects what people perceive, navigate, or operate, even without an accessibility request.
  Not for API, build, or refactor work that leaves the interface unchanged.
license: MIT
metadata:
  version: "1.0.0"
---

# Web Accessibility

Help people complete the affected web task and recover from errors. Find the relevant barrier or interaction requirement, make or recommend a focused change, and verify the affected states rather than aiming for a tool score.

Prefer native platform behavior and usable interaction over elaborate accessibility-specific mechanisms. Use WCAG 2.2 A/AA as the default technical baseline unless the project specifies another target. Apply the relevant criteria, exceptions, and platform guidance. ARIA APG is informative pattern guidance, not a normative checklist or proof of conformance.

Adapted from magnus919/agent-skills (MIT). See [provenance and local adaptations](UPSTREAM.md) for attribution and changes.

## Everyday workflow

1. Understand the user's goal, the affected component, its current behavior, and relevant failure/recovery paths. Interpret short accessibility reports as observations; infer the standard interaction contract instead of requiring the user to prescribe attributes and event handlers. Ask only when a consequential choice cannot be inferred.
2. Inspect the actual component and existing project conventions. Prefer native HTML and maintained accessible primitives. Consult only the references relevant to the changed behavior, using the table below.
3. Choose the correct pattern by behavior, not appearance or component name. Consider accessible name, role, state, value, meaningful reading order, keyboard behavior, and focus entry/exit/return when applicable. Preserve visual design and existing functionality unless a necessary accessibility change conflicts with them. Preserve visible keyboard focus.
4. Implement the smallest coherent fix. Do not add redundant labels, announcements, Tab stops, custom shortcuts, screen-reader instructions, or alternate interfaces to compensate for missing native semantics. Do not override correct native behavior.
5. Perform proportionate verification with available tools. Check the affected states and nearby regression risks. Report actual evidence, limitations, and any remaining issue concisely. Do not claim actual screen-reader testing unless it was performed.

A small bug fix needs a small verification pass, not a release audit, mandatory written acceptance-criteria document, new dependency, or complete redesign. For a high-risk custom widget, verify its interaction pattern across the relevant states, including failure and recovery, without turning a focused check into a product-wide audit. A scanner pass alone does not establish WCAG conformance.

## Load on demand

| Need | Load |
|---|---|
| Standards status and sources | [Primary source index](references/source-index.md) |
| Native semantics, labels, accessible names, landmarks, live updates | [Semantics and names](references/semantics-and-names.md) |
| Tab order, focus visibility, traps, restoration, route changes | [Keyboard and focus](references/keyboard-focus-and-routing.md) |
| Labels, validation, errors, authentication | [Forms and errors](references/forms-errors-authentication.md) |
| Modal dialogs, disclosures, responsive navigation | [Dialogs and disclosures](references/dialogs-disclosures-navigation.md) |
| Tabs, comboboxes, listboxes, grids, menus, other composites | [Composite widgets](references/composite-widgets.md) |
| Contrast, reflow, zoom, targets, drag, motion, media | [Visual layout, input, and motion](references/visual-input-and-motion.md) |
| Automated checks, manual protocols, evidence | [Testing and evidence](references/testing-and-evidence.md) |
| Framework and skill boundaries | [Routing](references/routing.md) |
| Example outcome checks | [Outcome probes](references/outcome-probes.md) |
| Chat, streaming output, reading order, merged text | [Chat and reading](references/chat-and-reading.md) |

If the task also requires understanding screen-reader reading, interaction modes, announcements, or braille, use `screen-reader-fundamentals` when available. Routine keyboard and focus work does not require it. In a browser terminal, use web guidance for surrounding HTML controls or DOM accessibility behavior. If the task also requires understanding or changing terminal text, cell rendering, or cursor behavior, use `tui-accessibility` when available.

## Decision rules

- Treat WCAG criteria, HTML and ARIA specifications, and APG examples as distinct layers. Prefer native semantics. ARIA does not implement keyboard interaction or visual presentation.
- Use the actual Accessible Name and Description Computation algorithm for edge cases; inspect computed results instead of trusting a mnemonic. Do not put the control's role, state, or generic usage instructions in its name.
- Do not make ordinary static headings, paragraphs, or status values tabbable simply to expose them to a screen reader. Document navigation and keyboard focus are different.
- A disclosure normally uses a button with synchronized `aria-expanded`. A modal has dialog semantics, appropriate focus on entry, unavailable background content, an exit path, and logical focus restoration. Do not automatically apply modal focus trapping or `aria-expanded` to every popover.
- Prefer native `<dialog>.showModal()` when it meets the existing interaction contract and support needs. Do not hide an ancestor of the dialog. Do not use `aria-hidden` as a substitute for making background interactions unavailable.
- Do not use `aria-describedby` to flatten a long, structured dialog into one spoken description. Do not turn a normal navigation list into an application menu.
- CSS spacing is not necessarily a text separator. Inspect the reading result for adjacent text runs; introduce meaningful textual separation or correct structural relationships when necessary. Avoid replacing an entire structured block with a synthetic label.
- Preserve visible labels and keyboard focus indicators; do not remove them to achieve pixel-identical pointer-only presentation.
- Target Size (Minimum), WCAG 2.2 AA, is 24 by 24 CSS pixels subject to its spacing, equivalent, inline, user-agent, and essential exceptions.

## Proportionate evidence

For everyday implementation: test the affected behavior and report the methods actually used. Use existing tests first. If browser or assistive-technology access is absent, report that limit rather than installing a large test stack or inventing a test result.

For a requested comprehensive audit or release evaluation: define the scope and supported environment, then follow [testing and evidence](references/testing-and-evidence.md). Select templates by task: [acceptance criteria](assets/acceptance-criteria-template.md) or [design review](assets/review-checklist-design.md) for planning, [implementation review](assets/review-checklist-implementation.md) for implementation checks, and [release evidence](assets/review-checklist-release.md) for release evaluation. Document failed, blocked, and untested cases. Do not issue a general conformance verdict from partial evidence.
