# Values and interfaces

## Inputs that vary by environment

- Separate elapsed time from civil time. Advance a monotonic test clock just before, at and after a deadline. For calendar rules specify zone and offset; cover a skipped or repeated local hour. Restore global clock and locale overrides and isolate them from parallel tests.
- Inject draws to reach rare branches. Log seed, generator version and minimized input for replay. A fixed sequence is not a fairness test. For a distribution requirement derive sample size and acceptance bounds from a stated error budget, not an expectation that every small sample looks uniform.
- For numbers derive absolute tolerance near zero and relative tolerance at scale from the error model. Test sign, rounding ties, overflow and non-finite values according to the contract. Use exact units for exact quantities.
- Distinguish bytes, code units, code points, grapheme clusters and display columns. Try composed and decomposed text, combining marks, emoji sequences and locale-sensitive case mappings. Normalize only if equivalence is promised.
- For serialization test old fixtures with the new reader and, where required, new output with an old reader. Include missing, null, unknown and malformed fields. A round trip can preserve a shared encoding bug. Assert bytes only for a wire-level guarantee.

## User-observable effects

Exercise UI actions by role and accessible name when they identify the intended control. Assert resulting state, focus and keyboard recovery on failure as well as success. A semantic tree can expose a missing name but does not prove speech or reading order on a particular assistive technology. Use specialist guidance when available for broader reviews; keep automation claims bounded.

For CLI contracts capture exit status, stdout and stderr separately, with explicit input, encoding and working directory. Use a pseudo-terminal for TTY-dependent behavior; vary width and test interruption and terminal restoration. Compare screen state instead of escape byte sequences unless the protocol itself matters.

## Performance regressions

Prefer stable work bounds such as queries per page when they are requirements or validated proxies. For latency budgets compare equivalent builds on matched hardware and data, separate cold and warm runs, interleave samples and report variation and effect size against the threshold. Treat noise near the budget as inconclusive. A local benchmark is not a capacity claim.
