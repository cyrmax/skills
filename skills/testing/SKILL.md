---
name: testing
description: Design, write, change or audit automated tests. Use also for implicit regression protection in bug fixes, behavior preservation in refactors, and deciding whether a failing check or the implementation is wrong. Limit reviews to affected behavior. Not for a passing mention of tests, just running a command, general debugging, profiling, load campaigns, CI setup or a full accessibility audit.
metadata:
  version: "1.0.0"
---

# Test behavior, not implementation history

Build checks that fail for meaningful violations and survive permitted changes. For an audit, deliver evidence and remedies instead of edits. Stay within the original task: testing does not authorize a production change, a wider review or a new test platform.

## Decide what would count as evidence

- Inspect the affected contract, nearby tests and project runner. For each important check be able to name the source of truth, a plausible fault it would catch and a legal variation it would accept. No per-test write-up required.
- Derive expectations from requirements, invariants, worked examples or an independent reference, not a second copy of the algorithm. Separate assumptions from facts. If interpretations change the verdict, test their common guarantees and flag the decision. Characterization before refactoring records behavior, not correctness.
- Choose cases by impact and likelihood, not count. Contrast success with rejection and the exact boundary. Consider repeats, reordered events, cancellation, partial failure and recovery. Check forbidden effects too: after a rejected transfer, inspect both balances, not just the error.
- Use the simplest level that exposes the fault: unit for local rules, integration for real interactions, contract for agreements across implementations, end-to-end for wiring through a user path. Double only dependencies outside the claim. Assert internal call counts or order only when required by contract.

## Act within scope

- **Audit only:** leave the project untouched. Use read-only inspection or a disposable copy even for commands that write caches. In a change review trace only affected paths. Look for undetected wrong results, false failures on legal changes, vacuous assertions, duplication and disproportionate cost. Coverage locates gaps; even full coverage says nothing about whether a wrong result fails the test.
- **Failure:** compare contract, actual result and assertion before editing. Distinguish product regression, bad test, contract change, environment, interference and intermittent behavior; leave cause open if necessary. Change expectations, snapshots or baselines only with independent justification. Never hide a failure by weakening a valid check, skipping, retrying to green, adding arbitrary waits, mocking away the risk or inserting test-only production behavior.
- **Regression:** where feasible run the same check before and after the fix under comparable conditions. Verify the original failure is the intended violation, then verify the fix and related cases. Preserve others' work. A green run alone does not demonstrate reproduction.
- **All runs:** check permissions and side effects first. Use isolated resources and register cleanup as acquired, including on failure. Control relevant clocks, locale, randomness and dependencies. Avoid order and parallel-worker coupling. Make failures identify the case, expected and actual effects, and replay inputs without secrets.

## Read only what changes the decision

Stay here for simple work. Combine relevant sections for compound risks; e.g. for concurrent Go database retries use regression comparison, Go, scheduling and storage together. Paths are relative to this skill, not the target project.

- [Investigation](references/investigation.md): baseline comparison, intermittent failures and audit evidence.
- [Scheduling](references/scheduling.md): async completion, interleavings, parallel workers and race searches.
- [Storage and delivery](references/storage.md): database transactions, caches, network retries, files and resource lifetime.
- [Values and interfaces](references/interfaces.md): time, randomness, compatibility, numbers, text, UI, terminals and performance budgets.
- [Methods](references/methods.md): choose stronger evidence when examples are insufficient.
- Runner-specific traps: [JS/TS](references/javascript.md), [Python](references/python.md), [Go](references/go.md), [Rust](references/rust.md), [Kotlin](references/kotlin.md), [Dart and Flutter](references/dart.md), [C#](references/dotnet.md), [C and C++](references/native.md).

For an unfamiliar stack, follow the project's versions, discovery rules and smallest working example. Verify uncertain lifecycle or assertion semantics in matching official documentation. Confirm the selected case actually runs before relying on it.

## Close the task

For changes, report behavior protected, commands and observed results, including which baseline or integration evidence is missing. Distinguish designed, collected, skipped and executed checks. If blocked, give the next discriminating check; do not claim verification. For audits, rank findings by risk, cite location and evidence, distinguish demonstrated defects from hypotheses and give a reproduction or repair. If none, state the scope and remaining blind spots.
