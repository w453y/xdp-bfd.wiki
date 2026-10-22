# Limitations

## FRR

- Authentication and demand mode require FRR 10.8 or later. See [Requirements](Requirements).
- With FRR 10.7 and earlier, bfdd offloads only about 58 sessions each time it connects to the data plane, including after an engine restart or reload, and the rest stay down. To bring them up, remove and re-add those peers through `vtysh` while bfdd is connected.
- For the same reason, with FRR 10.7 and earlier a reload keeps only the sessions bfdd offloads again; the rest go down when `--dp-hold` expires.
- FRR 10.7 offloads authenticated sessions without their keys. xdp-bfd does not run such a session unauthenticated, so it stays down. Keep authenticated sessions off the data plane with FRR 10.7.
- The data-plane connection over a Unix socket requires FRR 10.8 or later. Use TCP with earlier releases.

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

## Unsupported deployments

- Both ends of a session must not be xdp-bfd. Each answers the packets it receives in the kernel, so two engines facing each other transmit as fast as they can. The peer must be another BFD implementation, such as FRR bfdd running in software.
