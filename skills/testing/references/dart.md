# Dart and Flutter

Await `expectLater` for asynchronous matchers, including failed futures. For broadcast streams install the expectation before emission; include completion when required. Cancel subscriptions and close owned controllers in teardown, taking care not to await closure while a listener remains paused.

Use pure Dart tests for rules, widget tests for interaction and rendered state, device integration for plugin or operating-system behavior. In `testWidgets`, trigger the action, `pump` for the first frame and advance defined durations to check transitions. `pumpAndSettle` can time out on continuous animations and miss an extra frame; it waits for scheduled frames, not arbitrary external work. Check semantics where relevant with semantics enabled and dispose the handle. A golden image cannot establish operability.
