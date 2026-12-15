---
name: screen-reader-fundamentals
description: >-
  Design, implement, diagnose, or review screen-reader interaction on any platform:
  reading, navigation, speech, braille, or accessibility API behavior. Include implied
  symptoms such as repeated reading or lost reading position. Not for routine platform
  keyboard or focus work, or app speech unrelated to screen-reader access.
metadata:
  version: "1.0.0"
---

# Screen Reader Fundamentals

Identify what prevents someone from completing a task with a screen reader. Distinguish application behavior, what the platform exposes, and how the assistive technology (AT) lets the user read or interact. Report the barrier or make a focused correction as the task calls for, then say what the available evidence confirms.

## Mental model

A screen reader is not a text-to-speech function embedded in each application. It obtains text, semantic objects, relationships, states, and events from the platform or application, and supports user-controlled reading and interaction through speech and/or braille. The exact mechanisms vary by platform, application, and screen reader.

Keep these concepts separate:

| Concept | Meaning |
|---|---|
| System/keyboard focus | The object receiving keyboard input. Tab usually moves among interactive controls; composite widgets may use arrows or other keys internally. |
| Text caret | The insertion or selection position in editable text. Screen readers may follow it when reading or editing. |
| Browse/virtual cursor | A screen-reader-controlled reading position in a document representation, often independent of keyboard focus. In web browse mode, static text and structural elements can be navigated without being Tab stops. |
| Review cursor/object navigation | AT-specific ways to examine accessible objects or text without necessarily changing keyboard focus. Not all screen readers expose the same modes. |
| Accessibility focus | A platform/AT navigation target, particularly on mobile, that may differ from input focus. |
| Terminal cursor | The character-cell cursor reported by the terminal; it is not automatically equivalent to the TUI's internal selection, system focus, or the AT's review position. |

In supported web documents, screen readers such as NVDA and JAWS provide direct structural navigation. A heading need not be a Tab stop, appear in an application-created list, or have a custom shortcut. An AT's optional element list is separate from direct navigation. Browse and focus modes are not universal across native desktop and mobile software. See [navigation and testing](references/navigation-and-testing.md) when commands or modes matter.

## Apply by platform

Use a platform skill if it is available and the task also requires a platform-specific design, implementation, or review decision. A platform skill is not a prerequisite for explaining or isolating AT behavior. Routine platform keyboard, focus, and semantic work does not by itself require these fundamentals.

- Web: `web-accessibility` covers WCAG 2.2 A/AA, native HTML semantics, keyboard interaction, and APG patterns. Do not use ARIA as a replacement for actual behavior.
- Terminal/CLI/TUI: `tui-accessibility` covers user-facing terminal output, navigation, and rendering. The app usually exposes text and terminal state through the terminal host, not an HTML-like widget tree.
- Native desktop: use the toolkit's standard accessible controls and platform accessibility APIs; e.g. UI Automation on Windows (some apps also expose MSAA/IAccessible2), NSAccessibility on macOS, AT-SPI on Linux. Check the actual toolkit and AT support before using custom adapters.
- Mobile: use platform controls and semantic APIs; distinguish Android TalkBack and iOS VoiceOver navigation and accessibility focus from keyboard or editing focus. Follow the platform's native interaction patterns.
- Games/custom-rendered surfaces: expose usable navigation, control names, game state and essential feedback using supported APIs or established accessibility interfaces where available. If no viable semantic interface exists, a purpose-built accessible interaction or speech mechanism may be needed; do not add one reflexively or double-speak through both AT and app audio.

WCAG2ICT provides informative guidance for applying WCAG to non-web software. It is not an independent conformance standard. Respect relevant project-specific, contractual, legal, and platform requirements. See [platform guidance and standards](references/platforms-and-sources.md) for further details.

## Quality principles

1. Prefer standard platform semantics and interactions. Accessibility is ordinary product quality, not an optional overlay. Do not assume every disabled user uses a screen reader; preserve keyboard, pointer, touch, visual, and other relevant interaction paths.
2. Keep names concise and meaningful. The AT usually communicates role, state, and value from their own properties. Do not add “button”, “checked”, “dialog starts here”, or generic activation instructions to labels unless that text conveys necessary information unavailable otherwise. Keep the visible label in the accessible name where applicable.
3. Static readable content is not a Tab stop. Interactive controls must be operable through their appropriate pattern; do not force every descendant of a composite into the Tab sequence.
4. Distinguish focus movement from reading navigation. Move focus only for the interaction contract (for example, entering a modal or recovering from removal of a focused control), not merely to make text spoken. Preserve reading context and the user's ability to navigate independently.
5. Use structural relationships and native states before custom labels or announcements. Use live regions/status events for meaningful changes not otherwise conveyed; avoid duplicate announcements, unrequested focus changes, and continuous speech for cosmetic updates. Do not force exact strings or assume an announcement interrupts or queues in the same way everywhere.
6. Keep useful reading granularity. Neither a separate focus stop for every fragment nor a single huge merged accessibility label is automatically better. Let users navigate by the natural units of the task, read details, select/copy text where appropriate, and use familiar commands.
7. Avoid detecting a screen reader to change the default interaction model. Dedicated modes, app-provided speech, shortcuts, or alternative interfaces need a real unmet user need, a technical justification, and a clear interaction contract. They are not a default fix.
8. Preserve visual design and existing functionality during a local semantic or interaction fix, except when a change is necessary to remove the actual barrier. Maintain visible focus and other relevant accessibility requirements. Do not turn an isolated fix into a broad audit or redesign.

## Interpreting a short user report

Treat observations such as “not reachable”, “read as one word”, “loses focus”, “silent”, “reads everything again”, or “can't navigate by heading” as meaningful bug reports. Determine the affected platform, component, expected interaction pattern, and likely layer of failure. Inspect the implementation before choosing a fix. Use a standard pattern and make the smallest coherent correction; ask only when a material interaction or scope decision cannot reasonably be inferred. Do not require the user to specify exact API attributes, key bindings, or speech strings.

Examples:
- A heading is visible but skipped by the screen reader's heading navigation: check whether it is exposed as a heading before changing focus or adding shortcuts.
- Two adjacent values sound merged: check actual text boundaries, accessible names, and structural relationships. Preserve useful text navigation; avoid adding arbitrary hidden instructions.
- An interface reads the same state twice: inspect existing native state, computed name/description, and event/announcement path before adding more speech. Remove the redundant mechanism, not the necessary information.

## Verification and reporting

Separate source review, keyboard interaction, accessibility-tree inspection, terminal rendering, and actual AT interaction. They provide different evidence. An accessibility tree is not a speech transcript, and a programmatic click does not establish user reachability. A model should not claim screen-reader testing without actually using a screen reader or obtaining clearly attributed user test evidence.

For a small fix, use available project tests and focused checks, then report what changed, why, and what was verified or remains untested. If actual AT interaction cannot be checked, report it as unverified, even if other evidence supports the correction. For a larger evaluation, consult the [focused testing guidance](references/navigation-and-testing.md#focused-checks-for-a-reported-defect). No separate agent, automated scanner, new dependency, or full audit is required to apply these fundamentals.
