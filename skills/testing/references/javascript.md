# JavaScript and TypeScript

Return or await promises, including `.rejects` assertions in Jest or Vitest. A bare `catch` assertion can pass on unexpected success. For event callbacks subscribe first, propagate errors to the runner and remove listeners even on timeout. Do not mix callback completion and a returned promise.

When timers schedule promise continuations, use the installed runner's async advancement where supported and await the observable outcome. Advancing timers alone need not drain promises or I/O. Restore real timers and spies after each case; clearing call history does not restore an implementation or reset module state.

Exercise a real browser for layout, focus traversal or browser APIs a DOM simulator lacks. Separate TS compile-time guarantees from runtime validation: run the project's type checker for negative type fixtures, isolate the intended error under `@ts-expect-error` and include a valid neighbor. Transpilation alone can silently accept both.
