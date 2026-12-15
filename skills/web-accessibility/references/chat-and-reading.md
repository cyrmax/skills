# Chat, streaming content, and reading order

Use when building conversational interfaces, activity feeds, transcript/history views, status popovers, and streaming output.

## Transcript navigation

- Keep messages in meaningful DOM reading order. If headings identify genuine message or turn sections, give them a useful, concise name and a level that fits the existing document structure. Users of screen readers can move through headings directly in document navigation; an element list is only one optional screen-reader command. Do not create a separate headings list or implement H/Shift+H yourself.
- Use ordinary text for read-only message content. It is not inherently inaccessible merely because it cannot receive Tab focus. Preserve code blocks, tables, lists, links, and other meaningful structure. Avoid a synthetic `aria-label` on an entire message that replaces its contents.
- Keep the Tab sequence useful: interactive message actions should be keyboard operable, but do not insert Tab stops into every paragraph, heading, or status value. An optional action to move to a region may be warranted for a long transcript; do not add one automatically.
- Avoid remounting entire message lists or unrelated controls during streaming. Maintain stable identities for unaffected items and avoid moving focus or forcing scroll while users are reading older content. A stable DOM helps, but cannot guarantee preservation of a particular screen reader's reading cursor; verify the supported environment.
- When collapsing a section, ensure its hidden content is not exposed as if still visible or operable. Use the appropriate disclosure behavior for the toggle. Restore or retain focus logically if an action removes the focused element.

## Streaming and status

- Distinguish content users can read on demand from a status update they need to notice while doing something else. Expose a concise status when meaningful, such as a request being blocked, a confirmation becoming necessary, or a response finishing. Do not automatically announce every token, spinner frame, timer tick, tool call, or unchanged status.
- Use an appropriate live region or native platform mechanism only when needed. Consider a transcript log pattern when append-only announcements are genuinely useful, but avoid repeatedly announcing the entire history or long unfinished messages. Do not combine multiple live regions for the same event without justification.
- Do not force focus onto each new message or auto-focus a read-only panel just to make its content discoverable. Let the user continue typing or reading. When a genuinely modal interaction opens, use its focus contract instead.
- Do not promise exact speech or announcement timing from code inspection. Speech can vary by screen reader, browser, focus, verbosity, punctuation settings, and event timing.

## Text runs and label/value pairs

- Visual gaps, margins, `gap`, and separate DOM nodes do not guarantee a spoken space or useful boundary in every accessibility representation. Inspect a failing example before adding markup.
- Preserve natural reading and data relationships. For example, if `Week` and `Resets in 2 days` are read as `WeekResets in 2 days`, introduce real textual separation or a suitable structural relationship (such as a term and description), consistent with the existing UI. Verify the computed result and the actual reported failure where possible.
- Do not concatenate labels and values into one oversized accessible name if the content has useful internal structure. Do not make every value a button or focusable just to make it readable.
- A clickable context indicator should use the existing native button pattern with a concise accessible name. If it opens a disclosure, expose expanded state; if it opens a dialog, use the dialog's actual interaction and focus behavior. Choose based on what the component does, not the word “popup”.
- Preserve layout and styling for a semantic-only fix. An appropriate visible focus indicator is an accessibility requirement, not unnecessary visual redesign.

## Sources

- [WAI-ARIA APG: Names and descriptions](https://www.w3.org/WAI/ARIA/apg/practices/names-and-descriptions/)
- [WAI-ARIA APG: Disclosure](https://www.w3.org/WAI/ARIA/apg/patterns/disclosure/)
- [WAI-ARIA APG: Modal dialog](https://www.w3.org/WAI/ARIA/apg/patterns/dialog-modal/)
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/) — especially information and relationships, meaningful sequence, keyboard, focus order, name/role/value, and status messages as applicable.
- [NVDA User Guide](https://api.nvaccess.org/documentation/userGuide.html) — browse mode, single-letter navigation, and review.

These are practical design recommendations, not a claim that every conversational interface has the same interaction contract or that each recommendation maps to a WCAG violation.
