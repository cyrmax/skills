---
name: clarify-project
description: Turn an unclear product idea or feature into a small, testable outcome. Use when the user wants help deciding what to build, not for implementation with clear requirements or for technical design alone.
metadata:
  version: "1.0.0"
---

# Clarify a product idea

Define the smallest useful result and how to check it. Work from the current project and request. Reuse answers already given, and do not assume that another project's stack, constraints, or decisions apply here.

Find out who needs the result, which workflow matters, what must not change, and how to tell whether the result helps. Ask up to three questions at a time, and only if the answers change the next step. Explain the options in plain language and recommend one. Suggest reversible technical choices yourself, but do not assume the user's product preferences.

Separate user requirements, verified facts, and working assumptions. For important behavior, give one example of success and one unacceptable outcome. Propose a small end-to-end result and a way to test the most important unknown. Preserve existing project constraints. Do not require a complete specification before a useful experiment, settle architecture just to fill a template, or create documents when a short response will do.

State the acceptance criteria as observable behavior. Identify what code or configuration must enforce, what can be checked automatically, and what needs manual verification. Do not present an assumption as evidence that the behavior works.

Clarification is complete when you can propose a useful, testable result. If a missing decision prevents that, explain what it blocks and ask the focused question needed to proceed. Report the goal, the proposed result, its acceptance criteria, and any material unknowns.

For a discussion-only request, stop after proposing the next step. If implementation is already authorized, continue within that scope once the outcome is clear. Clarifying the outcome does not grant permission to implement it.
