# C and C++

Verify the intended build configuration and test registration. With CTest inspect `ctest -N` and enable failure output. Standard `assert` can disappear under `NDEBUG`, including any calls inside it. Execute actions separately and use runner checks active in the tested build. Compare meaningful fields and lengths, not padding bytes or pointer identity for content.

In C, test zero-length and capacity boundaries within the API's legal memory requirements. Inject allocation failures at successive acquisitions and check documented output ownership and release on each path. Use cleanup paths that survive the runner's fatal-assertion semantics. Do not depend on undefined behavior producing a particular result.

In C++, use RAII guards for fixtures and worker lifetime. A fatal GoogleTest assertion in a helper returns from that helper, not necessarily its caller. Propagate failure before dereferencing results. Check moved-from values only against promised guarantees.

Where supported, exercise instrumented builds with AddressSanitizer for memory faults, UndefinedBehaviorSanitizer for covered undefined operations and a separate ThreadSanitizer build for races. Confirm diagnostics fail the run; some checks recover by default. Also run the relevant normal build since instrumentation changes timing and layout.
