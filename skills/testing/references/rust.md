# Rust

Use integration tests under `tests/` to check the public crate surface and local `#[cfg(test)]` modules for internal invariants. Match specific `Result` or enum variants and relevant payloads. Broad `#[should_panic]` can pass on a setup panic; isolate the expression and narrow the expected panic when panic is the contract.

Check Cargo target, features and ignored tests. The harness can run cases concurrently; one test thread is a diagnostic for global interference, not a fix. Dropping a thread or Tokio join handle can detach work. Join and inspect both task failure and the inner result. For Tokio, distinguish current-thread scheduling from a multi-thread runtime; use paused time only with supported runtime and features. For small synchronization algorithms, Loom explores schedules only through modeled primitives and within configured bounds.
