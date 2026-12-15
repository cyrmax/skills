# Python

With pytest, check collected node IDs when parametrization or markers matter. Parameters are passed without copying: construct fresh mutable inputs per case. Keep `pytest.raises` around the failing action alone and check structured exception details, not incidental wording. In unittest use the analogous `assertRaises` context.

Patch where a name is looked up, not necessarily where defined. A mock's `spec` limits attribute lookup but does not enforce method signatures at call time. For inspectable signatures use `create_autospec(Worker, instance=True)` or `patch(..., autospec=True)` to reject incompatible calls. For `AsyncMock`, a call does not prove an await; check the resulting effect or `assert_awaited_once_with` when that interaction is required.

Verify the installed async runner actually executes coroutines and matches fixture loop lifetime. Await tasks and surface their exceptions before loop teardown. For partial setup, use `ExitStack`, `addCleanup` or register finalizers after each acquisition: pytest teardown below `yield` won't run if setup fails before yielding. Scope environment patches tightly; worker processes can still share directories and databases.
