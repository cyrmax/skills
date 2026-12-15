# State across boundaries

## Transactions and retries

Use a disposable instance with the relevant engine, migrations, constraints and isolation level for locking or durability claims. Namespace each run and worker; give competing clients independent connections with access to the same committed setup. A test-wide rollback can hide commits or leave other sessions' writes behind. Clean up after clients stop; never point destructive fixtures at shared data.

For an idempotent write, contrast failure before commit with loss of the reply after commit. At the response boundary, signal a successful commit but withhold the reply from the client. Retry with the same key, including overlapping attempts. Inspect committed rows, aggregate balance and outgoing events from outside the writer. Check allowed conflict or replay results and a distinct key as a control against rejecting everything. A timeout alone does not tell whether the write persisted.

For network behavior use a controlled peer to split frames, close mid-body or delay acknowledgement. Check parsing, retry budget and cancellation, not real internet timing. Verify protocol compatibility against a real provider or agreed fixtures separately. Duplicate and reorder deliveries where permitted; distinguish durable enqueue from consumption. Bound eventual assertions by the stated convergence requirement and retain the last observed state.

## Caches and files

- Compare cold and warm reads, stale entries after writes and expiry at the exact boundary. Pause a cache fill, update the source, then resume: can stale data overwrite an invalidation? Check tenant separation. Account for the permitted staleness window.
- Use unique temporary roots. For atomic replacement, inject failure before publication and reopen from a new handle. Require the previous contents (or continued absence) when the operation must leave the target untouched. Accept either complete version only if publication is uncertain and the contract permits both; never accept partial data. Check leftover files and closed handles. Atomic visibility is not crash durability; test restart or persistence separately on the supported filesystem.
- Acquire ports through a live bound socket rather than probing then rebinding. Register release immediately after each allocation, unwind partial setup in reverse order and expose cleanup errors alongside the primary failure.
