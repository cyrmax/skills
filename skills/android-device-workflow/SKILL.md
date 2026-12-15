---
name: android-device-workflow
description: Work with a live Android device or emulator, or diagnose access to one. Use for APK deployment, live UI inspection or interaction, device logcat, and on-device tests over local or remote ADB. Do not use for source-only changes, offline artifact or log analysis, or builds, lint, previews, and tests that do not need a device.
metadata:
  version: '1.0.0'
---

# Android device and emulator workflow

Use this workflow to complete a task on the intended Android device or emulator and verify the outcome there. Use the same checks whether commands run on a workstation, a server, or inside a sandbox.

## Confirm the route and target

1. Identify where commands run, where the target is, and which ADB server or authorized route reaches it. Use [local ADB](references/local-adb.md) for a device reached by the local server, including USB, paired wireless debugging, or a local emulator. Use [external access](references/external-access.md) if the task crosses a host or sandbox boundary, or the route is unknown.
2. Before contacting an existing ADB server, confirm that the client is compatible with it. An incompatible client can stop the server even during discovery. If compatibility is unknown, use the approved client on the host or report the block; do not probe with an unverified client.
3. Resolve the intended device to a serial on that server and confirm its state is `device`. Check boot or app readiness as the task needs. If there are multiple plausible targets or the intended one is offline or unauthorized, stop before acting; do not switch to a different device.
4. Keep the same server and explicit serial through diagnostics, actions, and verification. Check how each tool selects its server and device. An ADB `-s` flag or shell variable does not constrain a separate Android CLI or Gradle call. If the tool cannot be scoped to the intended target, use a verified alternative or report the block.

## Act and verify

- Reuse a suitable running emulator or attached device. Stay within the authorized task. Obtain approval before changing device, emulator, ADB server, or network configuration, or before destructive actions such as clearing logs, uninstalling apps, or wiping data. Do not change SDK tools, build caches, or Gradle daemon settings to work around an unrelated access problem.
- Use Android CLI only if it is installed, provides a useful capability, and can reach the same target. Check the installed command's `--help` for syntax. If it is missing, do not install it: use a verified ADB alternative where sufficient, and tell the operator what capability is missing if it matters to the task.
- For live UI work, prefer structured inspection and stable semantic selectors when supported. Use an ADB-native diagnostic or UI dump if needed. Use a screenshot when the visual result matters or structure is insufficient; resolve coordinates from current evidence, not from an earlier screen. Narrow UI output and logs to the relevant elements, time, process, or tags.
- For on-device tests, use the project's actual task or known instrumentation package and runner. Confirm the test tool's device scope before running it: a connected Gradle task may target multiple devices. Inspect the resulting test report or instrumentation output rather than relying on an exit code.

Report which target was verified and what evidence supports the result. Distinguish an observed app or test failure from a blocked check: an unknown or unreachable route, unavailable device, or unverified tool scope is a block, not a failed test. If evidence is insufficient, report what remains unverified.
