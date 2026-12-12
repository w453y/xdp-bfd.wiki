# Limitations

## FRR

- Authentication and demand mode require FRR 10.8 or later. See [Requirements](Requirements).
- With FRR 10.7 and earlier, bfdd offloads only about 58 sessions each time it connects to the data plane, including after an engine restart or reload, and the rest stay down. To bring them up, remove and re-add those peers through `vtysh` while bfdd is connected.
- For the same reason, with FRR 10.7 and earlier a reload keeps only the sessions bfdd offloads again; the rest go down when `--dp-hold` expires.
- FRR 10.7 offloads authenticated sessions without their keys. xdp-bfd does not run such a session unauthenticated, so it stays down. Keep authenticated sessions off the data plane with FRR 10.7.
- The data-plane connection over a Unix socket requires FRR 10.8 or later. Use TCP with earlier releases.
- If bfdd is running sessions in software when the engine connects, as it does when FRR starts before xdp-bfd, it sends those sessions without their interface. The engine logs `came without an interface` for each one, and sessions on interfaces other than the `--kernel-tx` one then run in userspace. Start xdp-bfd before FRR, or restart FRR while xdp-bfd is running.

## Authentication

- Keys with `cryptographic-algorithm hmac-sha-1` use an HMAC-SHA1 rather than the digest defined in RFC 5880, as FRR bfdd does. They interoperate with FRR, not with other implementations. `sha-1` keys use the RFC 5880 digest but require FRR master.
- Keyed MD5 and meticulous keyed MD5 are not supported.

## Sessions

- Two sessions with the same local and peer addresses on different interfaces or VRFs cannot both be offloaded. The first keeps running; the second is refused and the engine does not run it. This includes the same link-local pair on two interfaces.

## Scale

- Up to 8192 sessions per host, 1024 by default; see `--max-sessions`.
- At several thousand sessions, raise the kernel neighbour table limits (`net.ipv4.neigh.default.gc_thresh3` and the IPv6 equivalent) to cover every peer.

## Interfaces

- One XDP program per interface. xdp-bfd cannot share an interface with another XDP program.

## Behaviour that differs from FRR bfdd

- Echo measures the path only. Losing echo packets never takes a session down, as it does in FRR bfdd.
- Demand-mode sessions verify the path at least every `--demand-poll-us` (1 s by default). FRR bfdd never does. Set `--demand-poll-us 0` for bfdd's behaviour.
- Rate limits apply to Poll packets, echo packets and authenticated packets. They are set above what a conforming peer sends. See [Standards compliance](Standards-compliance).

## xdp-bfd on both ends

- Both ends of a session can run xdp-bfd. An engine does not answer a packet that arrives within half an interval of its own last packet, because from another engine that packet is the answer to its own. The `tx-spaced` counter counts these; see [Monitoring](Monitoring).
- Run a current release on both ends. Older releases answer each other's answers: the sessions stay up, but the packet rate rises and part of the traffic is dropped as `too-fast`.
