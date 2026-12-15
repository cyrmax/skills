# C# / .NET

Return `Task` from async tests and await the operation and async assertion. Avoid `async void`, `.Wait()` and `.Result` as test completion mechanisms. Check the installed framework's exact versus derived exception matching and whether its assertion returns an awaitable. Verify cancellation of the intended operation rather than a timeout in the test wrapper.

Use `TaskCompletionSource<T>` with `RunContinuationsAsynchronously` for explicit phase signals when inline continuations would distort scheduling. Exercise both already-completed and deferred tasks where reentrancy matters. Dispose async resources with `await using` or the runner's supported async teardown. Check fixture lifetime and parallel grouping before sharing static state. An in-memory EF Core provider cannot establish relational constraints or provider-specific query translation; run those cases on the target provider.
