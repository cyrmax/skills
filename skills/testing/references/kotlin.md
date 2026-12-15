# Kotlin

For `kotlinx-coroutines-test`, use `runTest` with test dispatchers sharing `testScheduler`. Inject dispatchers where appropriate: hard-coded IO or Default work can escape virtual time. With `StandardTestDispatcher`, use `runCurrent()` to start queued collectors, advance to a deadline and run tasks at that instant explicitly. Draining until idle can hide intermediate-state bugs or hang on recurring foreground work.

Own long-lived collectors in `backgroundScope` or cancel and join them. Subscribe before emitting into a non-replaying hot flow. Assert `StateFlow.value` for final state; conflation can skip intermediate values. Restore any replaced Main dispatcher and avoid parallel global replacement. Single-thread virtual scheduling does not exercise true parallelism. Use an Android instrumented target when the claim depends on actual platform lifecycle or system APIs rather than JVM logic.
