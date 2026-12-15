---
name: resume-project
description: Recover the status of unfinished project work when the current session lacks the relevant context. Use when asked about prior work or to resume an interrupted task, not for routine follow-ups, elapsed time alone, or a backlog review.
metadata:
  version: "1.0.0"
---

# Resume interrupted project work

Recover the state of a prior task and continue only if asked and authorized. If the current session already contains enough context to answer, use it directly, even if the user does not remember the previous result. A pause, a new session, or a switch to another project is not by itself a reason to reconstruct work.

## Recover only the relevant state

Identify the current repository and look for the task in the request, conversation, active plan, or a local handoff. Read applicable instructions and check the current branch and uncommitted changes. If the task or its status is still unclear, check the relevant files and look for evidence in recent local commits in this checkout. If several tasks fit, ask which one the user means rather than broadening the search.

Check claims of completion against the current files and available verification results. Do not review the whole repository, session archive, or Git history to find possible work.

Keep recovery local. Do not search GitHub or another tracker, list the user's pull requests or issues, or inventory unrelated work. If local evidence is insufficient, report the gap. Perform a specific remote check only if separately requested and authorized.

## Report the result or continue

- If work remains, report what is confirmed, the remaining work, and the next step or blocker.
- If the evidence shows no unfinished work in scope, say so plainly and state what supports that conclusion.
- If the evidence is insufficient, say that you could not establish whether work remains. A clean working tree or a missing handoff does not prove that the task is complete.

For a status-only request, stop after reporting. Do not edit project files or update a handoff. Continue toward the original outcome only if the user asked to continue and the task and permitted scope are clear. A plan or handoff does not grant permission to act.

Protect existing and parallel changes. Do not reset the working tree, switch branches over another task's work, or assume uncommitted changes belong to this task. If work overlaps, propose an isolated workspace or a division of files and leave conflicting changes untouched.

Recover the state of applicable checks and review. Prior review does not cover later material changes. Follow the project and agent requirements for its primary integration branch; do not treat a prior agent's report as proof that behavior was verified.

After authorized work, report the result, checks actually run, and remaining blockers. If work remains and an authorized handoff is needed, update the existing handoff with the current state, next step, and how to verify it. Do not create a running journal or a copy of Git status.
