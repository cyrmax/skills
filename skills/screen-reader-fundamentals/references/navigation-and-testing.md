# Screen Reader Navigation and Focused Testing

Adapted in English from Community-Access/accessibility-agents, `skills/testing-coach/references/screen-reader-testing.md` (MIT, Taylor Arndt). See `../UPSTREAM.md` and `../LICENSE-community-access.md`. This version replaces the upstream mandatory full-page workflow with a task-scoped reference and clarifies navigation versus focus. Key assignments below are examples in default layouts/settings; consult the version-specific guide before prescribing a command.

## NVDA (Windows)

In supported web documents, browse mode offers a reading representation and structural navigation. Focus mode lets keystrokes interact directly with controls. The user may switch modes with NVDA+Space. The NVDA modifier is usually Insert or a configured Caps Lock key.

| Action | Typical keys (browse mode unless stated) |
|---|---|
| Stop speech | Ctrl |
| Read adjacent line | Down / Up |
| Next/previous heading | H / Shift+H |
| Next/previous heading of a level | 1–6 / Shift+1–6 |
| Next/previous landmark | D / Shift+D |
| Next/previous form field | F / Shift+F |
| Next/previous button | B / Shift+B |
| Next/previous table | T / Shift+T |
| Navigate table cells | Ctrl+Alt+Arrow keys |
| Open elements list (separate optional dialog) | NVDA+F7 |
| Move keyboard focus | Tab / Shift+Tab |
| Toggle browse/focus mode | NVDA+Space |

Normal keyboard commands, such as Enter and Space, activate controls according to the interaction pattern. In editable text, arrows and editing commands typically operate the real control rather than the virtual document. Read the official NVDA User Guide for object navigation, review cursor, terminal support, laptop layout, and precise commands.

## JAWS (Windows)

JAWS provides a virtual cursor and structural navigation in supported web documents. H/Shift+H is typical heading navigation; JAWS+F6 opens a separate heading list, and JAWS+F7 opens a link list. JAWS+Z toggles the virtual cursor where supported. Forms-mode behavior can vary by settings and context.

## VoiceOver (macOS and iOS)

On macOS, VO generally means Control+Option (or another configured modifier). VO+Left/Right navigates items, VO+Space activates, VO+U opens the rotor; interaction with a group/web area can use VO+Shift+Down/Up. The rotor is an optional way to navigate by structure. Do not conflate it with all VoiceOver navigation.

On iOS, swipe right/left typically moves accessibility focus among items, and a double-tap activates the selected item. The rotor selects navigation categories or actions; its exact options depend on the content and settings. Touch accessibility focus is not necessarily the input focus.

## Other screen readers

Windows Narrator uses its own navigation and scan mode. Android TalkBack exposes touch exploration, sequential navigation, actions, and reading controls. Orca supports desktop accessibility navigation and, in supported browsers, document navigation. Linux console screen readers and terminal screen readers may use substantially different mechanisms from graphical desktop AT. Consult their own documentation rather than extrapolating NVDA commands.

## Focused checks for a reported defect

Select only checks relevant to the changed behavior:

- Read and navigate naturally through the affected content, using the AT's appropriate reading and interaction modes. Check meaningful text boundaries, heading structure, labels, and relevant status values. A logical heading structure matters; exactly one H1 or a fixed set of landmarks is not a universal WCAG requirement.
- Operate the relevant controls with keyboard or standard touch AT gestures. Check useful focus order, visible focus where applicable, state changes, entry/exit, and recovery. Not every interactive descendant of a composite widget is supposed to be a Tab stop.
- For dialogs, verify name, appropriate initial focus, modal/non-modal behavior, close path, and logical return. Do not require a focus trap for a non-modal component.
- For forms, verify names, relevant instructions, native state, discoverable errors, and recovery. Do not mechanically announce every event or duplicate labels through placeholders or descriptions.
- For dynamic updates, check whether the necessary information is available and whether meaningful changes are perceivable without redundant speech or lost context. A live region is one mechanism, not a mandatory solution for every update.
- For a complete task, observe whether a user can achieve the goal, whether they need a workaround, and whether the interaction is unreasonably verbose or inefficient.

In a simulated user test, avoid programmatic activation or direct tree inspection as a substitute for normal user interaction. Those are useful in a later diagnostic pass. Record the AT/browser or app/OS versions and relevant settings where the result depends on them. Do not claim a universal speech string or a product-wide pass from a single setup.

## Authoritative guides

- [NVDA User Guide](https://api.nvaccess.org/documentation/userGuide.html)
- [JAWS documentation](https://support.freedomscientific.com/Products/Blindness/JAWSdocumentation)
- [VoiceOver User Guide for Mac](https://support.apple.com/guide/voiceover/welcome/mac)
- [iPhone User Guide](https://support.apple.com/guide/iphone/welcome/ios) (VoiceOver chapters)
- [TalkBack Help](https://support.google.com/accessibility/android/topic/3529932)
- [Orca Help](https://help.gnome.org/users/orca/stable/)
- [W3C WAI: Involving Users in Evaluating Web Accessibility](https://www.w3.org/WAI/test-evaluate/involving-users/)
