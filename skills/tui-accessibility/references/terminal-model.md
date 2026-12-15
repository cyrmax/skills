# Understanding the Terminal Accessibility Model

## Rendering layers

A command-line or TUI program produces text and terminal control sequences. The terminal emulator, console, or text environment interprets the output and displays it. The host and AT together determine what is available for reading, reviewing and tracking. A remote application over SSH does not automatically inherit the accessibility object tree of the client system.

Two common models:

- Stream-oriented CLI: an append-oriented textual record, often with scrollback and normal redirection. Progress redraws, carriage returns and interactive prompts can still complicate speech and history.
- Full-screen TUI: a grid of character cells, with cursor positioning, text attributes, and partial or full updates. A TUI library may know which widget or row is selected, while the terminal exposes mostly rendered text and cursor/state information. A web terminal can use additional DOM/accessibility support, but its rendered terminal content is still different from ordinary HTML controls.

AT can use a text interface, an accessible terminal provider, a review mechanism, screen content, or a combination depending on OS, terminal and screen reader. Some follow new output or the terminal cursor; some provide independent review. There is no universal rule that a redraw is always spoken, or that cursor movement always announces the line.

## Common defects and fixes to investigate

| Observation | Possible cause | Approach |
|---|---|---|
| Up/down changes a highlighted item but nothing useful is spoken | Selection exists only as visual styling or internal state; terminal cursor does not track the item | Inspect cursor movement and accessible representation. Make the active item perceivable using the existing terminal and interaction mechanism; test against the actual host/AT. |
| Cursor jumps or speech repeats during streaming | Unrelated screen updates, full repaint, cursor restoration sequence, or progress updates | Isolate updating regions and preserve position/state where practical. Reduce irrelevant updates without suppressing important output. |
| Reading older messages becomes impossible | A fixed viewport, automatic scrolling, alternate screen behavior, or application history is inaccessible | Keep the existing history navigable and stable; investigate host scrollback/review behavior. Add an explicit history interaction only if required by the task. |
| Status or selection cannot be interpreted | Color or decorative symbols carry the only information | Expose a concise readable status/selection marker or another supported mechanism. Keep existing visuals and avoid redundant wording. |
| Input does not behave like an editor | App selection differs from real caret, renderer rewrites the line, or key handler overrides editing | Preserve the actual text caret, normal editing commands, selection behavior, and predictable cursor reporting. |
| Adjacent columns/labels appear merged | Visual alignment alone separates text; wrapping changes cell position | Provide meaningful whitespace, separators, or a readable structured representation without creating needless output. |

These are diagnostic hypotheses, not automatic fixes. A screen reader may behave differently in Windows Terminal, Windows console, GNOME Terminal, a Linux virtual console, an embedded web terminal, or another host. Test the relevant combination before claiming success.

## Standards and source selection

- [WCAG2ICT](https://www.w3.org/TR/wcag2ict/) — section 6, “Text / Command-Line / Terminal Applications and Interfaces”, and Appendix B. The W3C Group Note of 11 December 2025 discusses text applications, rendering and applying WCAG concepts in this environment. It is informative.
- [WCAG 2.2](https://www.w3.org/TR/WCAG22/) — consider relevant criteria such as meaningful sequence, use of color, keyboard access, no keyboard trap, focus order, and status information. Use WCAG2ICT's applicability guidance rather than declaring every web criterion directly applicable.
- [NVDA User Guide](https://api.nvaccess.org/documentation/userGuide.html) — review cursor, object navigation, and applicable terminal support. Check the installed version's actual behavior.
- [Orca Help](https://help.gnome.org/users/orca/stable/) — AT navigation and terminal behavior where supported.
- Consult the actual TUI framework's renderer, focus, cursor, and terminal input documentation for implementation. Do not introduce a new dependency or speech integration solely because a framework has no accessibility setting.
