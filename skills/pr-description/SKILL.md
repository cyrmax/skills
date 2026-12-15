---
name: pr-description
description: Draft or revise a pull request title, description, or comment, including follow-up updates. Use for text intended for PR participants, not for code review alone, internal reports, commit messages, or posting text that is already written.
metadata:
  version: "1.1.0"
---

# Pull request text

Draft or revise the requested text for the repository maintainer and other PR participants. Do not mix it with an operator-facing completion report. This skill does not authorize implementation, testing, review, Git operations, or publication.

Use available evidence for the relevant revision and, for replies and updates, the existing PR discussion. Follow applicable repository templates and requirements, including documentation, screenshots, and review reporting. Preserve explicitly requested detail.

## Draft

For a PR description, explain the problem, observable impact, purpose, final changes, and rationale. Include verification and limitations when they matter to reviewers or are explicitly required.

Leave routine CI status to the PR's checks panel. Include CI information only when it adds material context not shown there or the requested text explicitly requires it. Absent, pending, or unknown CI is not a reason to delay a draft or review, including when checks run only after the PR is opened.

For a follow-up comment, communicate relevant new information without unnecessarily repeating the existing description or previous comments.

Include architectural decisions, alternatives, standards, measurements and reproduction steps when they help reviewers evaluate the change.

## Acceptance checklist

Before returning the final draft, verify that:

### Audience and scope

- [ ] A maintainer can understand the text from the repository and PR discussion without access to the implementation session or internal task plan.
- [ ] Internal task identifiers, temporary terminology and unpublished references are absent or replaced with meaningful descriptions.
- [ ] Machine-specific paths, configuration and environment details appear only when relevant to the change, reproduction or verification.
- [ ] The text uses author-neutral language and does not refer to the account owner as an external contributor.

### Information value

- [ ] Each statement adds information useful for understanding, evaluating, reproducing or safely merging the change.
- [ ] Information readily available in the hosting platform's interface, metadata, commit history, diff, check results or existing discussion is not restated unless the requested text explicitly requires it or it adds useful interpretation, rationale, or context.
- [ ] Related mechanical and generated changes are omitted or summarized unless their implications matter to the reviewer.
- [ ] Numbers and numerical precision are included only when they materially explain behavior, impact, coverage, comparisons, thresholds or reproducibility. Prefer concise qualitative statements when exact figures add no useful information.
- [ ] Commit hashes and other identifiers appear only when needed to identify relevant evidence, distinguish revisions or reproduce results.
- [ ] The title, when applicable, identifies the primary change and is not duplicated as a body heading.
- [ ] The text contains no unnecessary repetition, filler or defensive explanations.

### Evidence and verification

- [ ] When included, verification describes completed checks, their scope and outcomes rather than execution logistics.
- [ ] The text describes final changes rather than implementation chronology. Resolved intermediate failures, routine retries, tool usage, agent coordination and review logistics are omitted unless they materially affect correctness, coverage or reproducibility.
- [ ] Material failures, unresolved findings, limitations, compatibility concerns and verification gaps are disclosed.
- [ ] Human observations, automated checks, reported results and hypotheses are distinguished accurately.
- [ ] Native platform testing, cross-compilation, automated accessibility checks and real assistive technology testing are not treated as equivalent evidence.
- [ ] Every claim is supported by available evidence. No unperformed checks are claimed. Any reported status is current or explicitly tied to the relevant revision or observation.

## Final check

Read the complete draft and evaluate every applicable checklist item.

Remove unnecessary details without removing required template content, explicitly requested detail, or material evidence and limitations. Fix issues that editing can resolve, then recheck the affected items. The draft is complete when it meets the applicable checklist items and mandatory requirements for the text.

Omit unsupported claims that are not essential and disclose material verification gaps. If a mandatory item cannot be satisfied with available evidence, return the parts that can be drafted reliably and note the unmet item outside the PR text. Ask only for missing input that is needed and can be supplied. Do not present the draft as complete while a mandatory item is unmet.

Keep the checklist and its evaluation out of the PR text. Keep messages to the operator separate.
