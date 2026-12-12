# Security considerations

## Use authentication

Unauthenticated BFD cannot protect against a host on the same link. Because every field is visible on the wire, such a host can forge packets that keep a failed session Up or bring a working session Down. Configure authentication on any session where this matters; see [Configuration](Configuration#configuring-authentication).

## Packet filtering

The XDP program inspects packets before the kernel network stack does. Packets to the BFD ports (UDP 3784, 3785 and 4784) are accepted only if they pass every check below; anything else is discarded in the driver and counted. Traffic to other ports is not affected.

| Check | Counter |
|---|---|
| TTL or hop limit of 255 on single-hop sessions (GTSM, RFC 5881) | `rejected` |
| Minimum TTL on multihop sessions | `rejected` |
| No IPv4 options, IPv6 extension headers or fragments | `ip-options`, `v6-exthdr`, `rejected` |
| Valid BFD header and length | `malformed` |
| A configured session for the address pair | `unknown-session` |
| Your Discriminator matches the session | `rejected` |
| Authentication matches the session's configuration | `auth-mismatch`, `auth-bad` |
| No unsupported flags | `unsupported-flags` |

Sessions are created only by bfdd or by the static configuration, never by a received packet. Received traffic cannot add state to the engine or cause it to allocate memory.

## Rate limits

Rate limits stop forged packets that pass the checks above from consuming CPU. Each limit applies to one session or one peer, so a flood aimed at one session cannot affect the others. The limits are listed in [Standards compliance](Standards-compliance#rate-limits).

After repeated authentication failures on a session, further authenticated packets are discarded without verification until the detection interval ends. A sustained flood of forged packets at one session can therefore bring that session down, but no other.

## Echo reflection

Echo packets are returned only for peers of sessions with echo enabled, and within each peer's rate limit. The host cannot be used to reflect or amplify traffic.

## Engine failure

If the engine stops running, the XDP program stops answering after `--deadman-us` (3 s by default), and peers detect the failure on their own timers. Sessions are never held Up by a stopped engine.

If the engine is killed without `--pin`, the XDP program is detached and peers detect the failure in the same way. With `--pin`, the program stays attached for a new engine to take over, and stops answering after `--deadman-us`.

## Privileges

The packaged service runs as the unprivileged `xdp-bfd` user with only the capabilities it needs, under systemd sandboxing. It gives up `CAP_SYS_NICE` and `CAP_CHOWN` once it no longer needs them.

Over TCP, the engine accepts the data-plane connection only from root, its own account and the bfdd account: `frr`, or the account given with `--dp-peer`. With a Unix socket, use `--dp-peer` so only the bfdd account can connect.

## Debugging tool

`xdp-bfd-observe` disables the unknown-session filter so that unconfigured traffic can be inspected. Do not run it on a production interface.
