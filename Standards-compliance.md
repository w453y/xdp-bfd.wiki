# Standards compliance

## Supported standards

| Standard | Title | Support |
|---|---|---|
| RFC 5880 | Bidirectional Forwarding Detection | Supported, with the deviations below |
| RFC 5881 | BFD for IPv4 and IPv6 (Single Hop) | Supported, with the deviation below |
| RFC 5883 | BFD for Multihop Paths | Supported |
| RFC 7419 | Common Interval Support in BFD | Supported: any interval is accepted |
| RFC 8562, RFC 8563 | Multipoint BFD | Not supported; packets with the Multipoint bit are discarded |
| RFC 7130 | BFD on LAG Interfaces (micro-BFD) | Not supported |
| RFC 7880 - 7882 | Seamless BFD | Not supported |

## RFC 5880 features

| Feature | Support |
|---|---|
| Asynchronous mode | Yes |
| Demand mode | Yes |
| Echo function | Yes, single-hop only |
| Poll sequence | Yes |
| Passive role | Yes |
| Simple password authentication | Yes |
| Keyed MD5, meticulous keyed MD5 | No |
| Keyed SHA1, meticulous keyed SHA1 | Yes (see deviation 1) |
| Key rollover with send and accept lifetimes | Yes |
| Demultiplexing by Your Discriminator | Yes |

## Deviations

**1. Keyed SHA1 digest with `hmac-sha-1` keys (RFC 5880 section 6.7.4).** For a key with `cryptographic-algorithm hmac-sha-1`, the digest is computed as HMAC-SHA1 over the packet, as FRR bfdd computes it, rather than SHA1 over the packet with the key in place. These sessions interoperate with FRR only. Keys with `cryptographic-algorithm sha-1` use the digest RFC 5880 defines.

**2. Final packets (RFC 5880 section 6.8.7).** Polls are answered up to 32 per session in each 100 ms. A Poll sequence from a conforming peer stays well below this.

**3. Authentication processing (RFC 5880 section 6.7).** Authenticated packets are verified at up to twice the rate the peer is permitted to send. Packets above that rate are discarded without verification.

**4. Echo source address (RFC 5881 section 4).** Echo packets are sent from the session's local address, as FRR bfdd sends them.

**5. Demand mode (RFC 5880 section 6.6).** A session in demand mode starts a Poll sequence at least every `--demand-poll-us` to verify the path.

## Rate limits

The following limits protect the host from forged traffic. A conforming peer never exceeds them.

| Traffic | Limit |
|---|---|
| Control packets per session | Twice the rate permitted by the local Required Min RX Interval |
| Poll packets per session | 32 per 100 ms |
| Authenticated packets per session | One verification per half the Required Min RX Interval, burst of 2 |
| Echo packets per peer | Four times the rate permitted by the local Required Min Echo RX Interval, plus 16 per 100 ms |
| Packets from an unknown address naming a local discriminator | 256 per 100 ms per CPU |
