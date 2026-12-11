# netdiag, a network diagnostics CLI (netcheck-cli)

A compact tool written in C11 that resolves addresses, reads the summaries printed by the system ping, and checks
whether TCP connections can be made. It works on Windows, Linux and macOS, relying on native sockets and on the `ping`
command of the operating system. The diagnostic executable depends on no third-party libraries.

## Building and verifying

You need CMake 3.20 or newer, a compiler for C11 (GCC, Clang or a recent MSVC), and Python 3.9 or newer for the tests
and the demo. If the ping utility of the OS is missing, install it (`iputils-ping` on Debian and Ubuntu).
No packages are downloaded by the build.

On Linux and macOS:

```sh
cmake -S . -B build -DCMAKE_BUILD_TYPE=Release
cmake --build build --parallel 2
ctest --test-dir build --output-on-failure
./build/netdiag dns localhost --json
python3 scripts/demo.py
```

On Windows, using the C tools from Visual Studio:

```powershell
cmake -S . -B build
cmake --build build --config Release --parallel 2
ctest --test-dir build -C Release --output-on-failure
.\build\Release\netdiag.exe dns localhost --json
python scripts/demo.py
```

With MinGW, configure using `-G "MinGW Makefiles" -DCMAKE_BUILD_TYPE=Release`, and the executable will be
`build/netdiag.exe`. To build just the diagnostic tool, without Python, configure using `-DBUILD_TESTING=OFF`.

The demo brings up an HTTP `/health` endpoint on loopback, on a port that is free, checks what it responds, and then runs
a report with one packet that scans only that port. No target on an external network is needed.
The HTTP health check is part of the demo; netdiag on its own checks TCP connectivity, not the health of an HTTP
application.

## Commands

```text
netdiag ping <host> [count] [--json]
netdiag dns <host> [--json]
netdiag scan <host> [start [end]] [--json]
netdiag report <host> [count start end] [--json]
netdiag help
```

- By default ping sends 4 packets, and counts from 1 to 100 are accepted.
- By default scan covers ports 1 to 1024. Giving one port scans only that port, and giving two defines an inclusive range (from 1 to 65535, with start ≤ end).
- Report performs DNS, ping and scan. To get a bounded custom report, provide all three numeric values, for example `report 127.0.0.1 1 8000 8000 --json`.
- `--json` can be placed anywhere after the host. Before any network operation happens, unknown options, repeated flags, extra arguments, numbers that are malformed and overflow are all rejected.
- A host may contain ASCII letters and digits, dots, hyphens, underscores and colons, with a maximum of 253 characters, and one that starts with a hyphen is rejected. Whether an allowed token really names a host is decided by the resolver. Write IPv6 literals without brackets (`::1`). Scope identifiers for IPv6 (`%eth0` or `%3`) and IDNs in Unicode are not supported, so convert IDNs to ASCII punycode on your own. On macOS, pinging an IPv6 literal uses `ping6`.

For each port, scan tries every resolved IPv4 or IPv6 address until one of them connects.
The host is resolved a single time, and scanning proceeds sequentially, allowing up to 300 ms for each address and port.
Ranges that are large, and endpoints that are filtered, can take minutes, so a small explicit range is preferable.

## The JSON and exit-code contract

When a valid command is given `--json`, stdout holds exactly one JSON object followed by a newline, and this includes
failures during operation. Errors in usage go to stderr, leave stdout empty and exit with **2**.
A diagnostic exits with **0** if the requested operations finish successfully, and with **1** if an operation fails.
`help` exits with 0.

```json
{"schemaVersion":1,"command":"ping","host":"127.0.0.1","count":1,"status":"ok","systemExitCode":0,"lossPercent":0,"rttMs":{"min":0.027,"max":0.072,"avg":0.042}}
```

The example shows the contract; what is measured depends on the OS and on the target.

| Field | What it holds |
| --- | --- |
| `schemaVersion` | The integer `1`, which is present on every top-level diagnostic object. |
| `command`, `host` | The command and the target; DNS uses `name` rather than `host`. |
| `status` | Either `ok` or `failed`, describing whether the operation completed. Report is `failed` if any component fails. |
| DNS `records` | An array of unique `{family: "IPv4"\|"IPv6", ip: string}` addresses. No more than 32 are stored, and `truncated` reports omitted addresses. This concerns resolving host addresses, not an arbitrary DNS record query. |
| Ping `count`, `systemExitCode` | The requested packet count and the normalized OS exit code. The POSIX wait status is decoded, and termination by a signal is `128 + signal`. `-1` means the command could not be launched, or could not be reaped. If the utility is missing, this normally yields a shell exit code that is nonzero. |
| Ping `lossPercent`, `rttMs` | Numbers, or `null` when unavailable or unrecognized. The RTT contains `min`, `max` and `avg` in milliseconds and preserves fractional values. Loss is between 0 and 100. |
| Scan `startPort`, `endPort`, `openPorts` | The requested range and the sorted ports that were observed to be open on at least one resolved address. No more than 128 ports are stored in the list. |
| Scan `openPortCount`, `truncated` | The total of observed open ports, counting those beyond the stored list, plus whether that list was capped by the limit. |
| Scan `probeErrors` | Count of local errors in socket setup, select or connect. Such errors fail the scan. Outcomes such as refusal, timeout, reset and unreachable are ordinary ports that were not observed open. |
| Report `dns`, `ping`, `scan` | Full component objects, each with its own `status` and the fields above. |

A scan marked `ok` may list no open ports at all: that tells you the probes finished, not that the host is reachable.
A port missing from `openPorts` might have been refused, filtered, unreachable or timed out.
If the ping command succeeds, that does not prove packet loss was zero, so look at its metrics.
Output that is localized and unsupported can come with `status: "ok"` and `null` metrics.
On Linux and macOS, ping is run with `LC_ALL=C`, and English summaries from Windows are supported, at the precision
reported by the OS. ICMP may be blocked or limited even when TCP is not.

In schema version 1, the earlier `-1` sentinels used for JSON metrics are replaced by `null`, and counts that appeared
only in reports are replaced by the full results of each component. Scripts that consume the previous output have to be
adapted. The `trace` stub, which was never implemented, is no longer in the list of commands.

## Evidence and scope

Under CTest, deterministic fixtures for the CLI and its output are run, as are fixtures of English ping summaries from
Windows, Linux and macOS (covering loss, fractions, malformed lines and localized lines), cases where local socket
errors are injected, and native integrations over loopback. Those integrations cover IPv4 listeners backed by HTTP,
ports that are closed, fallback between addresses of a hostname, IPv6 where it is available, 130 open ports, reports,
ping that is missing or localized, and exit codes of subprocesses. Only IPv6 is skipped conditionally, when loopback is
not supported at runtime.

CI defines builds for Windows with MSVC, Linux with GCC and macOS with Clang, treating compiler warnings as errors.
While this upgrade was validated locally, Windows with MinGW was used; results from CI establish the other native
platforms. Fixtures for the parser on their own do not prove how every OS or runtime behaves.

The tool works sequentially on purpose, and its result arrays are bounded, with truncation made explicit.
It offers no traceroute, no queries for arbitrary DNS records, no command for probing HTTP, no asynchronous scan engine,
no fingerprinting of services and no health score. Whether system ping is available, which ICMP privileges exist, how
the resolver behaves and what the firewall policy is all remain responsibilities of the OS.
