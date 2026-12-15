---
name: tui-accessibility
description: >-
  Apply accessibility guidance when designing, changing, debugging, or reviewing a
  human-facing CLI or terminal TUI: prompts, errors, text output, navigation, cursor
  tracking, and redraws. Use even without an accessibility request. Not for running
  commands, internal logs, machine-only output, or screen readers outside terminals.
metadata:
  version: "1.0.0"
---

# Terminal and CLI Accessibility

Make the affected task operable and its output readable in the terminal. Identify whether the application, terminal host, or assistive technology (AT) causes a barrier; make or recommend a focused correction and verify the affected interaction and recovery where possible.

## Baseline

Use WCAG 2.2 principles and applicable criteria interpreted through [WCAG2ICT](https://www.w3.org/TR/wcag2ict/), especially section 6 and Appendix B on text and terminal applications. WCAG2ICT is informative guidance, not a standalone conformance standard. Do not blindly apply web-specific ARIA patterns to terminal text. Use the project's actual terminal library, terminal host, OS, and screen-reader support. See the [terminal model](references/terminal-model.md) when diagnosing rendering, cursor tracking, or output issues.

Distinguish a stream-oriented CLI from a full-screen, character-cell TUI. A terminal host may expose text, cursor position, updates, attributes, and scrollback to AT, but usually not the application-level widget roles or selected states of a native GUI or web accessibility tree. Do not assume that a library's internal focus or a visible highlighted row is automatically observable to a screen reader.

If the task also depends on how a screen reader handles reading, navigation, announcements, or braille, use `screen-reader-fundamentals` when available. For terminals embedded in a browser, use `web-accessibility` when available if the task also concerns browser controls or the DOM accessibility representation. Terminal text, cells, and cursor behavior are a separate layer.

## Interaction and output

- Make functionality operable through keyboard and predictable, discoverable interaction. Keep existing familiar key bindings, editor conventions, and navigation patterns. Provide relevant cancellation and recovery. Do not invent a parallel set of screen-reader shortcuts when existing interaction can be made usable.
- Represent essential information as understandable text or an actual supported semantic mechanism; do not rely on color, inverse video, border art, spatial position, animation, or icons alone. Keep labels and values distinguishable and reading order coherent. Avoid unnecessary decorative text in the reading stream.
- Distinguish internal selection, editing caret, visible terminal cursor, and screen-reader review position. Where supported and appropriate, synchronize terminal cursor location with the active editable field or selected item, so cursor-tracking AT can follow it. Do not move it indiscriminately on every update; maintain actual text editing, selection, and application behavior.
- Minimize unrelated screen changes during navigation and streaming. Avoid needless full-screen clears, redraws, disappearing content, repeated status output, or rewriting a region that the user is reading. Preserve a stable readable representation and logical access to history. The best rendering strategy depends on the terminal/AT combination; full-screen rendering, alternate screens, and differential redraws are not inherently inaccessible or guaranteed accessible.
- Keep current selection, errors, busy state, confirmation requests, and other actionable changes perceivable. Prefer ordinary text and existing mechanisms; avoid flooding the terminal or duplicating speech. Progress spinners and timers should not repeatedly interrupt reading.
- Preserve usable text editing: caret movement, insertion, deletion, selection, multiline input, history, and completion. Avoid swallowing keys unrelated to the active interaction. Screen readers or terminal hosts can intercept some shortcuts; do not assume every key reaches the app.
- Respect terminal resizing, line wrapping, scrollback, Unicode display width, text contrast, and user terminal settings. Meaningful values must not become unreadable when layout changes. Do not assume the user can interpret adjacent visual columns or symbol-only states.
- For ordinary CLI, use clear, structured, human-readable output; stable prompts, errors and exit statuses; and supported plain output, non-interactive, or machine-readable options where relevant. Do not force users to parse JSON to complete a normal human task.

## Scope of fixes

Prefer fixing the existing interface. A dedicated screen-reader mode, streaming/plain-text alternative, direct speech engine, new terminal protocol, or separate GUI may be useful if a real task cannot be made accessible through the existing interaction and host support. Do not create such architecture as a default response to a local cursor, focus, label, or output bug. Do not treat a full-screen TUI as impossible to make usable.

If a specific terminal host or screen reader cannot expose essential information, distinguish an app defect from a host/AT limitation. State the affected combination and trade-offs, and propose the smallest viable correction. Do not silently change other supported interfaces or impose one user's AT settings on all users.

## Focused verification

1. Reproduce the reported user action or inspect the relevant event/render path when interactive tools are unavailable.
2. Inspect text output, cursor state, selection changes, navigation, update frequency, and recovery for the affected states; use the existing tests or a focused test where practical.
3. Test actual terminal and screen-reader behavior when available. Capturing PTY bytes or a screenshot does not establish what an AT can read, announce, or navigate. Report actual evidence and untested combinations separately.

For routine changes, no new framework, mandatory audit, dedicated subagent, or external service is needed. Read only the applicable reference and make the smallest coherent fix.
