# Select a method by the missing evidence

Use the least costly probe that discriminates the plausible fault. Bound generated work, time and storage. Preserve small reproducible examples instead of requiring a large search on every run.

## Too many inputs or histories

- **Properties:** generate valid and targeted invalid inputs separately. For sorting, require both order and preservation of multiplicities; empty output satisfies order alone. Check that filters do not discard the hard cases and shrink failures while retaining preconditions.
- **Fuzzing:** for parsers, seed structured and truncated inputs, bound allocations and time, and distinguish permitted rejection from crashes, hangs or invariant violations. Minimize and save failing inputs. No crash within budget is not semantic validation.
- **Model-based:** for stateful APIs generate sequences against a simpler independent transition model. Compare observable state and outcomes after each step, including invalid transitions. Shrink the history, not just the final input. Include intermediate effects that later operations might undo.

## Hard to compute the answer

- **Differential:** run the same corpus against independent implementations with aligned options and supported versions. Resolve disagreements against the contract; neither majority nor agreement excludes a shared bug.
- **Metamorphic:** transform inputs under a known relation, e.g. permuting a multiset must preserve an exact integer total absent overflow. Check the relation and anchor it with known values; a constant result could satisfy invariance.
- **Snapshots and golden files:** use compact, reviewable artifacts for stable rich output. Normalize only irrelevant variation, retain meaningful ordering and pair broad diffs with focused checks. Inspect the diff against an independent requirement before updating any reference; do not bulk-accept output.

## Would the checks notice?

- **Mutation:** only in an authorized isolated copy with a passing baseline, change one plausible behavior, e.g. replace an inclusive limit with a strict one. Confirm a relevant assertion fails for that reason. Build errors and unrelated failures do not count. For survivors check selection, reachability, observability and equivalence on the supported domain before alleging a gap. Discard only the disposable copy.
- **Fault injection:** in a sandbox fail a dependency at one named phase, verify the failure reached the subject and inspect rollback, retries and recovery after restoration. Keep the recovery logic real. A simulated outage demonstrates handling of that signal, not the real service's failure distribution.
