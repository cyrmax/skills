# Provenance and local adaptations

Source: https://github.com/magnus919/agent-skills/tree/main/web-accessibility

Retrieved on 2026-11-26 from `main`. The original `SKILL.md` blob is `4c4d31f52c83c2a455d2b31f1c9888d467bd363a`. License: MIT, copyright Magnus Hedemark (see `LICENSE.md`).

This is an adapted, standalone distribution of the upstream skill, not an official release. The following changes make it suitable for everyday UI work in Coddy and other Agent Skills clients:

- Adapted the trigger to ordinary changes to user-facing web semantics, interaction, or presentation, not just explicit accessibility requests.
- Replaced the always-on full design/release workflow with proportional verification; the original audit templates remain available for larger tasks.
- Removed routing to unrelated, unbundled skills and made the scope of verification explicit.
- Added guidance on screen-reader navigation, concise names, modal versus disclosure behavior, and reading order.
- Added `references/chat-and-reading.md` with practical chat and streaming examples.
- Adapted `references/routing.md` and corrected the explanation of WCAG SC 2.2.2 in `references/visual-input-and-motion.md`.
- Kept the other eight upstream technical references and all four upstream assets unchanged (their Git blob hashes were verified against the retrieved files). The root `LICENSE.md` was also copied verbatim.
- Omitted the upstream README and eval harness; they are not required for runtime use.

The original references describe comprehensive evaluations. In local bug-fix tasks, follow the scope and proportionality rules in the adapted `SKILL.md`; do not interpret the comprehensive protocols as mandatory for every change.
