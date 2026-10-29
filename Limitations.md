# Limitations

## FRR

- Authentication and demand mode require FRR 10.8 or later. See [Requirements](Requirements).
- With FRR 10.7 and earlier, bfdd offloads only about 58 sessions each time it connects to the data plane, including after an engine restart or reload, and the rest stay down. To bring them up, remove and re-add those peers through `vtysh` while bfdd is connected.
- For the same reason, with FRR 10.7 and earlier a reload keeps only the sessions bfdd offloads again; the rest go down when `--dp-hold` expires.
- FRR 10.7 offloads authenticated sessions without their keys. xdp-bfd does not run such a session unauthenticated, so it stays down. Keep authenticated sessions off the data plane with FRR 10.7.
- The data-plane connection over a Unix socket requires FRR 10.8 or later. Use TCP with earlier releases.
- When bfdd runs a session in software as the engine connects, as it does when FRR starts before xdp-bfd, it sends the session without its interface. Sessions on interfaces other than the `--kernel-tx` one then run in userspace, and the engine logs `came without an interface`. Start xdp-bfd before FRR: in testing, no session then arrived without its interface. Reloading the engine once bfdd is up makes bfdd send the sessions again, which attached the missing interface in testing, but some sessions still arrived without one.

## Authentication

- Keyed SHA1 and meticulous keyed SHA1 follow FRR bfdd, which computes an HMAC-SHA1 rather than the digest defined in RFC 5880. They interoperate with FRR, not with other implementations.
- Keyed MD5 and meticulous keyed MD5 are not supported.

## Scale

- Up to 8192 sessions per host, 1024 by default; see `--max-sessions`.
- At several thousand sessions, raise the kernel neighbour table limits (`net.ipv4.neigh.default.gc_thresh3` and the IPv6 equivalent) to cover every peer.

## Interfaces

- One XDP program per interface. xdp-bfd cannot share an interface with another XDP program.

## Behaviour that differs from FRR bfdd

- Demand-mode sessions verify the path at least every `--demand-poll-us` (1 s by default). FRR bfdd never does. Set `--demand-poll-us 0` for bfdd's behaviour.
- Rate limits apply to Poll packets, echo packets and authenticated packets. They are set above what a conforming peer sends. See [Standards compliance](Standards-compliance).

## xdp-bfd on both ends

- Both ends of a session can run xdp-bfd. An engine does not answer a packet that arrives within half an interval of its own last packet; from another engine, that packet is the answer to its own. The `tx-spaced` counter counts these; see [Monitoring](Monitoring).
- Both ends need a release with this behaviour. Between two older engines the sessions stay up, but in testing each end received 30 to 45% more packets than between two current engines and dropped a quarter to a third of them as `too-fast`.
- With many sessions at short intervals, sessions can go down together. In testing with 1024 sessions at 10 ms between two virtual machines, the sessions ran at the negotiated rate, but 91 to 616 went down in each 5 minutes, in bursts seen at both ends at once. The cause was not found; in the run checked, neither engine's event loop stalled for 8 ms or more around them. Each engine used a third to a half of a CPU. On the same machines, FRR bfdd in software kept only about 800 of the 1024 sessions up at 10 ms.
