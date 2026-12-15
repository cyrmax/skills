# Go

Use named `t.Run` cases and confirm the intended subtest ran (`-run` matches regular expressions). Use `-count=1` for fresh execution when caching could hide a change. For parallel closures check module loop semantics; capture per-case values explicitly on older Go versions. Copy mutable maps or slices separately.

A parallel subtest can resume after the parent function returns. Use `t.Cleanup` for resources shared with descendants, not a parent `defer` that closes them early. Avoid process-wide environment or directory changes in parallel tests.

Send worker results and errors to the test goroutine; `Fatal`/`FailNow` cannot stop the test correctly from a worker. Make blocked sends cancellable and join workers before returning. For `database/sql`, a pool is not a session: pin independent connections or transactions and allow enough pool capacity for all actors and observers. Check iteration errors and commit results.

Use supported `go test -race` runs to search exercised paths, `-shuffle` with the reported seed for order dependence. For compatible toolchains, `testing/synctest` can control time and wait for durable blocking inside its bubble; real database I/O needs separate coordination.
