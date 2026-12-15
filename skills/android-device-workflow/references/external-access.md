# Device reached across a host or sandbox boundary

Use this path when commands cannot reach the target through a local ADB server, or when the route has not been established. A server may run its own emulator via [local ADB](local-adb.md) but require a different route to a physical phone. In a sandbox without suitable emulator acceleration or device access, use an existing external device or emulator rather than starting an emulator or forwarding USB by default.

## Confirm the authorized route

1. Identify where the ADB server runs, how it reaches the device, and how commands in the current environment may reach that server. A confirmed route might instead run the device commands on an approved host. Host-side access does not prove that the sandbox can use the same endpoint, SDK, environment variables, or file paths.
2. If the route is unknown, ask the operator for an approved way to reach the intended device. Do not guess a hostname, port, tunnel, or transport, or run plain `adb devices` to discover a nonlocal server. It can start a local server that cannot see the target. Reaching a host ADB server is not the same as attaching a USB device to the sandbox.
3. Check that the approved route is available from the command runner. Do not expose or rebind an ADB server, change firewall or routing settings, or establish new forwarding without authorization. If a forwarded endpoint is down, report that rather than letting an ADB client start a local substitute.
4. Confirm client compatibility with the operator or the documented route setup before sending any ADB command. `adb version` identifies the local client only; it does not establish server compatibility. An incompatible client can stop a remote server even when listing devices. If no compatible client is available, use the approved host-side client or report the block.

## Keep the endpoint and serial on every call

For an already confirmed, directly reachable nonlocal ADB server and a compatible client, set the host and port to the approved values. First list its devices, then set the serial of the intended target in state `device`. The examples check boot readiness; use the same host, port, and serial for the operation and its verification. Do not replace these with `adb -s` alone unless the approved server is already pinned for those invocations.

```bash
adb -H "${adb_host:?Set the approved ADB host}" -P "${adb_port:?Set the approved ADB port}" devices -l
# After confirming the intended device, set serial before the next command.
adb -H "${adb_host:?Set the approved ADB host}" -P "${adb_port:?Set the approved ADB port}" \
  -s "${serial:?Set the confirmed device serial}" shell -n getprop sys.boot_completed
```

```powershell
if (-not $adbHost -or -not $adbPort) { throw 'Set the approved ADB host and port' }
$adbServer = @('-H', $adbHost, '-P', $adbPort)
adb @adbServer devices -l
# After confirming the intended device, set $serial before the next command.
if (-not $serial) { throw 'Set the confirmed device serial' }
adb @adbServer -s $serial shell -n getprop sys.boot_completed
```

These examples do not configure a server or a tunnel. If the approved route uses a client environment, a local forwarded socket, or host-side execution, use that route's documented setup and confirm it is active before discovery. Do not assume Android CLI or Gradle uses the endpoint from an ADB command. Verify equivalent routing and device scope before switching tools; otherwise use the scoped ADB path or report the block.

Report separately whether the route was reachable, whether the intended device was authorized and online, and whether the requested operation was verified. Offline, unauthorized, or ambiguous targets and missing routes are blocks; do not switch to a different device or report an app failure.
