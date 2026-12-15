# Device reached through the local ADB server

Use this path when commands can use the ADB server on the same host as the command runner. This includes an attached phone, a phone already paired for wireless debugging, or an emulator running on that host. Linux and Windows use the same device checks; use examples for the actual shell.

## Check the connection before acting

- Identify the installed SDK Platform Tools and inspect any ADB server overrides before using defaults. If the task requires a nonlocal server, use [external access](external-access.md) instead.
- Before discovery, verify that the client is compatible with any existing server, for example by using the Platform Tools installation that started it. A version mismatch can stop the server. If no server is running, `adb devices -l` can start one; proceed only if starting a local server is acceptable. Do not restart a shared server as a troubleshooting shortcut.
- For USB, check the device's debugging authorization and the host's USB access. On Linux this can involve permissions for the device node; on Windows it can involve an ADB driver. Do not change host permissions or drivers, or accept a trust prompt on the operator's behalf.
- For wireless debugging, verify the existing pairing and device identity. If setup is needed, ask the operator to authorize pairing and provide the device's current connection details; the pairing and connection endpoints can differ. This is a phone connection to the ADB server, not a way to select an ADB server on another host.
- On a workstation or server, prefer a running emulator. If booting a stopped emulator is authorized, confirm the intended AVD and host acceleration requirements before starting it. Do not create, wipe, or reconfigure an AVD to recover a missing target.

List devices with `adb devices -l` after those checks. Set `serial` (Bash) or `$serial` (PowerShell) to the confirmed serial of the target in state `device`. Check readiness only when needed. For example:

```bash
adb -s "${serial:?Set the confirmed device serial}" shell -n getprop sys.boot_completed
```

```powershell
if (-not $serial) { throw 'Set the confirmed device serial' }
adb -s $serial shell -n getprop sys.boot_completed
```

`shell -n` keeps this noninteractive check from consuming the caller's input. A result of `1` means Android has finished booting; it does not prove that the app is running or that a test passed. If the task requires app readiness, verify the expected package or foreground activity on the same serial.

## Keep the target when switching tools

- For `android layout` or Android CLI actions, confirm the CLI reaches the same server and use its explicit device selector. If structured inspection is unavailable, choose an ADB diagnostic that can answer the question. A visual defect can require a screenshot; a package or activity check usually does not.
- Use the project's wrapper for instrumented tests (`./gradlew` on POSIX shells or `./gradlew.bat` in PowerShell). Confirm the project's Android Gradle Plugin version and supported device-selection method; do not assume setting a shell variable or naming a connected test task limits it to one device. Inspect the results for the selected target.
- To run a specific test with ADB instead, first discover installed runners with `adb -s <serial> shell pm list instrumentation`, then use `adb -s <serial> shell am instrument -w` with the known test package, runner, and any needed selector. Do not guess runner or package names. Read the instrumentation result to establish pass, failure, or a blocked run.
