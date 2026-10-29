# Monitoring

## Statistics snapshot

On `SIGUSR1`, the engine writes a JSON snapshot of its state to `/tmp/bfd_tx_stats.json`, or to the path given with `--stats-dump`.

```
sudo systemctl kill -s SIGUSR1 --kill-whom=main xdp-bfd
python3 -m json.tool /tmp/bfd_tx_stats.json
```

The snapshot is written only when the signal is received. Check the file's modification time before relying on it.

## Engine fields

| Field | Description |
|---|---|
| `kernel_tx` | `true` if the XDP program is attached; `false` if every session runs in software |
| `sessions_configured` | Sessions received from bfdd |
| `sessions_up` | Sessions in the Up state |
| `xdp_ifindex` | Interface index the program is attached to |
| `deadman_us` | Dead-man interval in effect, in microseconds |
| `demand_poll_us` | Demand-mode verification interval in effect, in microseconds |
| `loop_gap_us` | Histogram of the interval between engine loop passes; counts in the upper buckets indicate the engine is not being scheduled |

## Session fields

| Field | Description |
|---|---|
| `last_ktx_us` | Time the XDP program last transmitted for the session. `0` on an Up session means the session is answered from userspace, not offloaded |
| `last_reason` | Reason for the last state change |
| `last_overshoot_us` | How far past the detection time a timeout was declared. Large values indicate the host was overloaded rather than the path failed |

## Counters

Counters are kept by the XDP program per CPU and reported as totals. They count packets as received by the driver.

| Counter | Description |
|---|---|
| `seen` | Packets inspected |
| `well-formed` | Valid BFD control packets |
| `malformed` | Invalid header or length; dropped |
| `rejected` | Failed TTL (GTSM), discriminator or fragment checks; dropped |
| `unknown-session` | Valid packets for no configured session; dropped |
| `v6-exthdr` | IPv6 packets to a BFD port with an extension header; dropped |
| `ip-options` | IPv4 packets to a BFD port with header options; dropped |
| `auth-mismatch` | Authentication present when not configured, or absent when configured; dropped |
| `auth-bad` | Authentication failed (key, digest or sequence number); dropped |
| `auth-ratelimited` | Dropped without verification after repeated authentication failures |
| `verify-limited` | Authenticated packets above the session's verification rate; dropped |
| `too-fast` | Packets arriving faster than the peer is permitted to send; dropped |
| `moved-ratelimited` | Packets from an unknown address naming a local discriminator, above the rate limit; dropped |
| `reflected` | Peer echo packets returned |
| `echo-returns` | Local echo packets received back |
| `echo-ratelimited` | Peer echo packets above the rate limit; dropped |
| `declined` | Echo packets from a host that is not an echo peer; passed to the stack, not returned |
| `not-self` | Echo packets not self-addressed and not for a local session; passed to the stack |
| `unsupported-flags` | Packets with an unsupported flag, such as Multipoint; dropped |
| `deadman-hold` | Replies withheld because the engine stopped responding |
| `tx-spaced` | Replies withheld because this end sent a packet less than half an interval earlier. From another xdp-bfd, such a packet is the answer to that one; from a software peer, a few percent of its packets arrive that close |
| `sweep-init-fail` | Kernel detection timer failed to start. Detection is not running in the kernel |
| `changes-lost` | State-change notifications lost; the engine recovers automatically |

In normal operation only `seen`, `well-formed` and, with echo, `reflected` and `echo-returns` increase. A steady increase in `malformed`, `rejected` or `unknown-session` indicates BFD traffic not intended for this host; see [Security considerations](Security-considerations).
