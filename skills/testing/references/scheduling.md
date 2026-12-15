# Async completion and concurrency

## Choose the guarantee

Write down what must precede what, what may overlap and which outcomes are legal. Separate safety (no double settlement) from progress (every accepted item eventually completes under stated conditions). Do not require one winner's identity when either is valid.

For a lost update, start two independent actors on the same logical resource. When the design permits, signal after each read, hold writes behind a gate, then release and join both. Observe both outcomes and the final total through a fresh reader. If locking before the read is legal, that barrier could deadlock a correct implementation. Gate before contention instead, observe contention if possible and distinguish simultaneous starts from a forced interleaving. Keep implementation-specific probes separate from enduring contract checks.

## Own the lifetime

Subscribe before triggering work. Await the operation and its error path, not just submission. Capture child failures in the test runner. For cancellation, signal that work started, cancel at a controlled boundary, wait for termination and check resource release and any allowed committed effects. To establish absence of a late event, drain the producer or close a defined observation window; an immediate empty queue is weak evidence.

Use events, channels, barriers or a controllable scheduler instead of sleeping. Bound waits with a diagnostic deadline; report pending actors and last completed phase. In cleanup release gates, cancel outstanding work and join with a bound before destroying fixtures. If tasks cannot be stopped safely, isolate the run in a disposable process. Virtual time does not advance external I/O or prove behavior on multiple cores.

## Search beyond one schedule

A forced schedule demonstrates one path. To search for others, vary worker counts, execution order and seeds within a budget; record the failing trace as well as the seed (system scheduling may not replay). Use supported race detectors for exercised memory accesses. A clean search does not prove freedom from races, and race-free code can still violate a business invariant. Reduce an observed failure to a controlled sequence when possible.
