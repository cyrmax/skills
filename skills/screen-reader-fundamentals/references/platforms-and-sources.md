# Platform guidance and standards

Use this reference when platform-specific implementation details matter. The default technical target for web work is WCAG 2.2 Level A/AA unless the project establishes a different requirement. For other software, use WCAG2ICT to interpret applicable criteria and follow the actual platform accessibility APIs and design conventions. Do not claim legal compliance or WCAG conformance from a partial fix.

| Platform | Starting point |
|---|---|
| Web | [WCAG 2.2](https://www.w3.org/TR/WCAG22/), [WAI-ARIA](https://www.w3.org/TR/wai-aria-1.2/), [APG](https://www.w3.org/WAI/ARIA/apg/), [HTML](https://html.spec.whatwg.org/) |
| Non-web software | [WCAG2ICT](https://www.w3.org/TR/wcag2ict/) (informative guidance) |
| Windows | [Microsoft accessibility](https://learn.microsoft.com/en-us/windows/apps/design/accessibility/), [UI Automation](https://learn.microsoft.com/en-us/dotnet/framework/ui-automation/ui-automation-overview) |
| macOS and iOS | [Apple Accessibility](https://developer.apple.com/accessibility/), [Accessibility developer documentation](https://developer.apple.com/documentation/accessibility) |
| Android | [Accessibility in apps](https://developer.android.com/guide/topics/ui/accessibility), [Compose accessibility](https://developer.android.com/develop/ui/compose/accessibility) |
| Flutter | [Accessibility](https://docs.flutter.dev/ui/accessibility-and-internationalization/accessibility) |
| Linux GUI | [AT-SPI2 documentation](https://gnome.pages.gitlab.gnome.org/at-spi2-core/), [Orca](https://help.gnome.org/users/orca/stable/) |
| Terminal apps | [WCAG2ICT](https://www.w3.org/TR/wcag2ict/), section 6 and Appendix B; the `tui-accessibility` skill |
| Accessible games | [Game Accessibility Guidelines](https://gameaccessibilityguidelines.com/) (practical guidance, not a conformance standard) |

Prefer the platform's accessible standard widgets, names, roles, state, value, text, actions, and events. Verify what the chosen toolkit exposes before adding custom semantics. A cross-platform toolkit may map semantics differently on different hosts. A canvas or custom-drawn control may need additional accessibility support that a native control supplies automatically.

When an exact criterion, supported API, event, or command matters, consult the current primary documentation or locally installed references; these links are starting points, not a version-specific guarantee. The bundled skill's core guidance does not require internet access.
