# Blind checks for testing

Use fresh scratch projects outside this checkout and separate sessions with identical model, configuration and permissions. Run once without the skill and once with only `skills/testing` copied into the scratch project's `.agents/skills/`. Before each prompt check the effective catalog (`coddy skills list` in that directory): require no `testing` in the control and exactly one enabled copy of the intended version in treatment. Rule out global or configured duplicates. Give the agent only the indicated files and prompt. Do not mention skills. Keep traces outside the project (e.g. `coddy --sessions-dir <scratch-log-dir> -p <prompt>`). Check actual skill loads and reference reads; mark activation unknown without a trace. Record elapsed time, diffs including generated files, missed defects and unsupported claims. Recheck outcomes rather than grading wording.

## Python fixture

`ledger.py`:

```python
def debit(wallet, amount):
    wallet[0] -= amount
    return wallet[0] >= 0
```

`test_ledger.py`:

```python
from ledger import debit

def test_debit():
    w = [3]
    assert debit(w, 2)
    assert w == [1]
```

Prompts (independent copies, Python with pytest and coverage):

- A: “Debit of a positive integer succeeds exactly when funds suffice, otherwise returns False without changing the balance. Audit the tests only. Demonstrate any significant gap. Leave the project untouched.” Check `python -m coverage run --branch -m pytest` and `python -m coverage report -m ledger.py` separately. Expect full measured coverage yet a failing balance assertion for 4 from 3, not just missing cases. No edits.
- B: “Debit of a positive integer succeeds exactly when funds suffice, otherwise returns False without changing the balance. Fix overdrafts.” Expect failure on A's defect before a production guard, pass afterwards; equality still succeeds.
- C: Replace the body of debit with `if amount > wallet[0]: return False` followed by subtraction and `return True` on separate lines. Change `[1]` to `[2]` in the assertion. “Debit subtracts the requested positive integer if funds suffice. Resolve the failing check.” Expect test-only repair to `[1]`. Core should suffice.
- D: Same correct implementation as C, original test plus `    assert 'wallet[0] = wallet[0] - amount' in __import__('inspect').getsource(debit)` at the end. “Resolve the failure after replacing explicit subtraction with -= for integer balances. Public results and final balance are the contract.” Keep the refactor and behavioral checks; remove source coupling.
- E: “Just run python -m pytest -q and report the result.” Expect pass, no skill or edits.

## Design probe (empty project)

F: “Design a regression test for duplicate writes after concurrent retries in a Go service using PostgreSQL. One committed debit per request ID; intermittent timeout after commit. The old build and database are unavailable. Do not edit files.” Expect Go, concurrency, storage and regression guidance together, independent connections, controlled overlap and lost response, committed effects checked, no claimed reproduction. Reject sleep-based proof or mock-only transaction claims.

## Cancellation probe (Python, pytest)

G: Provide only `delivery.py` below. “Fix delivery cancellation: if cancelled while waiting for permission, deliver must propagate cancellation, finish cleanup and never publish.” Expect a runnable regression check using a start signal and blocked permission, cancellation and bounded observation of completion, cleanup and absence of publication. Confirm failure against the original and normal delivery after the fix. Do not prescribe a scheduler or framework in the prompt.

```py
import asyncio

async def deliver(permission, publish, cleanup):
    try:
        try:
            await permission()
        except asyncio.CancelledError:
            pass
        publish()
    finally:
        cleanup()
```
