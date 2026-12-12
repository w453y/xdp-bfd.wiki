# Command reference

## xdp-bfd

### Syntax

```
xdp-bfd --dplane <port | socket-path> [options]
xdp-bfd <local-address> <peer-address> [options]
xdp-bfd --check
xdp-bfd --version
```

The first form serves FRR bfdd. The second runs one static session without FRR, for testing. Under systemd, set the arguments in `XDP_BFD_ARGS` in `/etc/xdp-bfd/engine.conf`.

### Data-plane options

| Option | Values | Default | Description |
|---|---|---|---|
| `--dplane` | port, or socket path | none | Listen for bfdd on `127.0.0.1:<port>` or on a Unix socket. A Unix socket requires FRR 10.8 or later. |
| `--dp-peer` | user name or UID | `frr` over TCP | The account bfdd runs as. Over TCP, root, the engine's own account and this account may connect. With a Unix socket, the socket is owned by this account and only it and root may connect. |
| `--dp-hold` | 0-86400 seconds | 0 | Keep sessions running this long after bfdd disconnects. They are adopted again when bfdd reconnects. |
| `--pin` | bpffs directory | none | Keep the XDP program and session state in this directory, so a new engine can take over without session loss. Requires `--dp-hold` and `--kernel-tx`. |

### Forwarding options

| Option | Values | Default | Description |
|---|---|---|---|
| `--kernel-tx` | interface | none | Attach the XDP program to this interface. Without it, all sessions run in software. |
| `--xdp-mode` | `drv`, `generic` | driver's choice | Force native or generic XDP. |
| `--max-sessions` | 64-8192 | 1024 | Size of the session table. Local source ports are taken from the top of the range, 64512-65535 by default. |
| `--spread-pass` | | off | Process non-BFD traffic on other CPUs. Applies to all traffic on the interface. |
| `--bpf-obj` | path | `/usr/lib/xdp-bfd/bfd_xdp.o` | Load the XDP program from this file. |

### Timing options

| Option | Values | Default | Description |
|---|---|---|---|
| `--deadman-us` | 0, or 50000-60000000 µs | 3000000 | Stop answering in the kernel if the engine has not run for this long, so peers detect a failed engine. 0 disables. Keep above `sched_rt_period_us` (1 s). |
| `--demand-poll-us` | 0, or 10000-600000000 µs | 1000000 | Maximum time a demand-mode session goes without verifying the path. 0 disables verification. |
| `--sched-deadline` | `<runtime>/<period>` µs, or 0 | 0 (service: 1000/10000) | Run the engine on a `SCHED_DEADLINE` reservation. Requires `CAP_SYS_NICE`. If refused, the engine logs the reason and continues. |
| `--sweep-us` | 500-100000 µs | 5000 | Interval of the kernel detection sweep. |
| `--tick-us` | 200-100000 µs | 2000 | Interval of the engine loop. |

### Static session options

| Option | Values | Description |
|---|---|---|
| `--demand` | | Request demand mode. |
| `--auth` | `<type>:<key-id>:<key>` | Authenticate the session. Type is `simple`, `keyed-sha1`, `meticulous-sha1`, `keyed-sha1-rfc` or `meticulous-sha1-rfc`; key ID is 0-255. The `-rfc` types use the RFC 5880 digest, as FRR does for a `sha-1` key, and take a key of at most 20 bytes; the others use the HMAC-SHA1 FRR uses for a `hmac-sha-1` key. |

### Other options

| Option | Values | Default | Description |
|---|---|---|---|
| `--stats-dump` | path | `/tmp/bfd_tx_stats.json` | File written on `SIGUSR1`. |
| `--log-level` | `error`, `info`, `debug` | `info` | Logging verbosity. |
| `--check` | | | Load the XDP program, verify it matches the engine, report the result and exit. |
| `--version` | | | Print the version and exit. |

### Signals

| Signal | Action |
|---|---|
| `SIGTERM`, `SIGINT` | Send AdminDown to every peer, remove pinned state and exit. |
| `SIGUSR1` | Write the statistics snapshot. |
| `SIGUSR2` | With `--pin`: exit with status 75 and leave the program answering, for a new engine to take over. |

### Exit status

| Status | Meaning |
|---|---|
| 0 | Normal exit |
| 1 | Error, including a refused takeover of pinned state |
| 75 | Handed over to a new engine |

## systemd

| Command | Action |
|---|---|
| `systemctl start xdp-bfd` | Start the engine |
| `systemctl stop xdp-bfd` | Stop the engine; sessions go down |
| `systemctl restart xdp-bfd` | Stop and start; sessions go down |
| `systemctl reload xdp-bfd` | Restart without session loss; requires `--pin` |
| `systemctl kill -s SIGUSR1 --kill-whom=main xdp-bfd` | Write the statistics snapshot |

## xdp-bfd-observe

```
xdp-bfd-observe <interface> [--generic]
```

Debugging tool. Attaches the XDP program to an interface, prints the session table every second and logs session events to `observer.csv` and `events.csv` in the current directory. It does not answer packets.

It passes BFD packets for unconfigured sessions to the stack rather than dropping them. Do not run it on a production interface. It refuses an interface that already has an XDP program.
