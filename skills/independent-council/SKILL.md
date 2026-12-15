---
name: independent-council
description: "Convene a council of independent experts to resolve an open decision. Use only when the user explicitly asks to convene a council or directly invokes this skill. Do not infer a council request from a difficult decision, a request for independent reviews, or other parallel work."
metadata:
  version: "1.0.0"
---

# Independent council

Bring independent expert judgment to one open decision. The coordinator returns a recommendation with reasons or explains what prevents a decision and what check would resolve it.

## Set the scope and choose experts

Proceed only on an explicit request to convene a council or a direct invocation of this skill. Mentioning or editing the skill, requesting independent opinions, or facing a difficult decision is not enough. Establish the question, goal, constraints, and criteria. If the question is missing, ask what needs to be decided before starting any experts.

Honor any expert types and counts the user specifies, within the applicable rules and limits. For any unspecified seats, select the strongest available experts suited to the decision; start with two experts in total unless the user specifies otherwise. Compare capabilities against the work needed, not role names alone. For example, weighing a finished proposal and developing a new design may call for different expertise. If the task and available capabilities do not resolve a choice that would materially affect the council, ask one focused question before starting. Otherwise, make the choice yourself. Add experts only for a material question the initial group cannot cover.

Before starting, check that you can get at least two independent assessments and satisfy the requested composition. Only the coordinator starts experts. If independent contexts or the required experts are unavailable, explain the blocker and ask before using a different composition. Do not present a solo assessment or a simulated panel as a council.

## Gather and compare assessments

Get each initial assessment in a separate context. Give each expert the same decision question, material facts, user requirements, criteria, and sources. Omit unrelated history, the coordinator's preferred answer, and other experts' conclusions. Do not withhold an explicit user requirement or assign a position to defend. Experts using the same model can make the same mistakes: agreement is not evidence.

Ask each expert for a concise recommendation, evidence with sources, the main risk, an unresolved question, and what would change their recommendation. If fewer than two independent assessments arrive or the requested composition is not met, mark the council incomplete. Explain what is missing and distinguish any partial findings from a council conclusion.

Check factual disputes against available evidence. If a disagreement could change the decision, run one round of mutual critique. Prefer the original contexts. If they cannot be resumed, give the same experts the original proposals and evidence in fresh contexts. If critique is not possible, report the unresolved disagreement. Do not force consensus or debate differences that have no practical effect. Run another round only if new evidence could change the choice.

## Report the outcome

Stop when the evidence supports a recommendation or progress depends on missing evidence. Report the recommendation and reasons, the strongest remaining objection, uncertainty, and the next verifiable step. If evidence is missing, say what would resolve the uncertainty and propose a small check. The coordinator owns the conclusion; do not decide by vote or recap the full discussion.

Verify material claims where possible. Expert agreement does not replace an executable check or any required independent review before integration. Convening a council does not authorize implementation. Keep any follow-up within the user's authorization and record the decision only if the project calls for it and writing it is in scope.
