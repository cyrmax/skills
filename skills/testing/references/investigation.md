# Investigation paths

## Compare a regression

Prefer running the new test before touching the implementation. If already fixed, identify the actual affected revision or saved input state; the preceding commit may be unrelated. Use an authorized disposable copy of that state and bring across only the test and necessary fixtures. Never reset, stash or overwrite someone else's changes. Check whether uncommitted dependencies make the copy unrepresentative.

Keep runner, configuration, seed and dependency versions comparable. Confirm discovery and inspect the failing assertion: a missing fixture, stale binary, incompatible API or build error is not the reported defect. If the public API changed, compare through a stable boundary or disclose why the probes differ. Run the fixed case, adjacent boundaries and the relevant suite. If the original is unavailable, label any simulated fault as sensitivity evidence only.

## Separate symptoms from causes

Preserve the first failure, revision, inputs, worker count and order. Compare a focused run with the failing suite order, then vary one factor at a time. If only a preceding case matters, reduce that prefix and inspect leaked state. If only parallel runs fail, separate shared fixtures from application races by giving workers distinct resources without serializing the operation under test. Passing in isolation proves neither diagnosis.

Check the actual runtime and services against supported versions. Trace an apparent contract change to an approved requirement or version boundary, not just the diff. A changed error message can invalidate a literal match while the promised error category still matters. Replace the unsupported constraint and retain the category check. When evidence conflicts, report competing explanations and the observation that would distinguish them.

## Audit a claim

Trace setup → executed path → result observed → assertion. Could an empty collection, swallowed exception, unreachable callback, unconsumed iterator or a mock returning the expected answer pass? Could a different valid order, equivalent representation or harmless batching fail? Compare overlapping tests by distinct failures detected and diagnostic value before suggesting removal. Show cost with measurements where possible.

Example finding: `test_export` checks each row's shape but accepts zero rows for a known nonempty input. Dropping every row would silently lose data. Verify with an empty-output substitution in isolation or label it a predicted escape; assert the expected record identities as well as shape.
