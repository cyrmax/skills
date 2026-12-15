---
name: project-instructions
description: Draft, revise, or audit repository instructions for coding agents, such as AGENTS.md. Use when those instructions are the requested deliverable or subject of review, not for routine coding, product architecture, or configuring the agent harness.
metadata:
  version: "1.0.0"
---

# Prepare project instructions

Create or review the smallest set of instructions that helps an agent work correctly in this project. Preserve the user's request, the team's requirements, and existing approval boundaries. Do not turn this task into product implementation or architecture design.

## Establish what applies

Confirm the workspace, applicable instructions, branch, and uncommitted changes. Read only the manifests, check configuration, product summary, and current decisions relevant to the request. Distinguish adopted decisions from proposals and historical notes. Use Git to establish their order only if it matters.

Identify the project's stage, confirmed stack, domain, audience, and constraints that affect the instructions. A project name does not establish its technology, medical purpose, or compliance obligations. Ask only questions that change the instructions. If the goal is unclear, clarify just enough to identify a user and one relevant workflow; do not start a separate design process.

## Select the rules

For each candidate rule, ask what decision it changes, where it applies, and which source backs it. Remove generic advice that does not change behavior, but retain important constraints even when they take space.

- In the root instructions, state the project's purpose, product and architecture rules that must not be broken, how to verify work, and where to look for task-specific guidance.
- Keep personal preferences and machine-specific settings out of shared guidance. Do not remove team rules from a shared or third-party repository just because they also appear in a personal instructions file.
- Put rules for a specific subtree near that subtree when it reduces unnecessary reading. Point to the path and its scope from the root; do not assume nested files are always loaded.
- Before suggesting a skill for a repeated procedure, check whether one already exists. Do not create or install a skill outside the requested scope. Team instructions must not depend on a personal skill others cannot access; use a shared procedure or link to a project source instead.
- Link to existing runbooks or focused documentation when a procedure needs detail. Say when to read each link; avoid making every reference required reading.
- Point to the configuration or actual command that governs formatting, lint, builds, and tests. Do not invent commands or change the toolchain for a documentation task.
- Keep discussion history, one-off tasks, and short-lived status out of durable instructions. Do not delete existing documents just because they are not suitable for this purpose.

Use the [rule selection guide](references/selection.md) only when drafting or trimming rules about the stack, domain, or architecture. It contains questions, not rules to copy.

## Act within the request

For an audit, report findings and propose specific changes without writing files. For an authorized update, edit only the requested instructions. If a file is protected or cannot be changed within the allowed scope, provide the proposed wording and name the blocker.

For a new project, create only the necessary files. Leave out empty sections and speculative architecture. For an existing project, prefer targeted changes over replacing the instructions with a template.

Preserve the checks, review requirements, and Git approval boundaries that apply to the project, including any rules for its primary integration branch. State when they apply and where they are defined rather than copying a personal policy into the repository. Where a requirement can be enforced reliably by tooling, point to the existing mechanism. If it is missing, report that gap instead of expanding the task into changes to tools or infrastructure.

## Verify and report

Check that the result preserves important requirements, contains no conflicting rules, and points to real files and commands. Compare the required reading before and after, including required references. Do not present byte counts as token or cost savings. If the harness limits how much it reads, account for that limit rather than raising it as a substitute for trimming the instructions.

Walk through a small edit and a substantial change using the instructions, or the first intended workflow for a new project. Run a broader trial only if needed; do not build the product just to check the instruction text. Distinguish static checks and walkthroughs from behavior actually tested with an agent.

Report what changed or is proposed, which requirements were preserved, how you checked the result, and any blocker or next step. Do not reproduce the whole file.
