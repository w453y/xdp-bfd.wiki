# Requirements

## Kernel

Linux 6.1 or later. Enterprise kernels with a backported BPF stack are supported where the XDP program loads; `xdp-bfd --check` reports this on the target host.

| Distribution | Kernel | Status |
|---|---|---|
| Debian 12 | 6.1, 6.12 (backports) | Supported |
| Debian 13 | 6.12 | Supported |
| Ubuntu 24.04 | 6.8 | Supported |
| Ubuntu 22.04 | 6.8 (HWE) | Supported |
| Fedora | 6.14 | Supported |
| AlmaLinux / RHEL 9 | 5.14 | Supported |
| AlmaLinux / RHEL 10 | 6.12 | Supported |
| Ubuntu 22.04 | 5.15 (GA) | Not supported |
| Debian 11 | 5.10 | Not supported |

## Network interface

Any interface that supports XDP. Drivers with native XDP support give the best performance; other interfaces use generic XDP. The interface must not already have another XDP program attached.

## FRR

FRR 10.1.2 or later, with bfdd connected over TCP. Some features need a newer FRR:

| Feature | FRR 10.1.2 - 10.6 | FRR 10.7 | FRR 10.8 | FRR master |
|---|---|---|---|---|
| Session offload over TCP | Yes | Yes | Yes | Yes |
| Echo function | Yes | Yes | Yes | Yes |
| All sessions offloaded when bfdd connects | No (1) | No (1) | Yes | Yes |
| Restart without session loss | Partial (1) | Partial (1) | Yes | Yes |
| Data-plane connection over a Unix socket | No | No | Yes | Yes |
| Demand mode | No (2) | No (2) | Yes | Yes |
| Authentication | No (2) | No (3) | Yes | Yes |
| Data-plane capability negotiation | No | No | No | Yes |
| Keyed SHA1 as RFC 5880 defines (`sha-1` keys) | No | No | No | Yes |

1. bfdd offloads about 58 sessions each time it connects to the data plane; see [Limitations](Limitations).
2. Not supported by bfdd in this release.
3. bfdd offloads authenticated sessions without their keys, and they stay down.

Keyed SHA1 authentication also requires FRR built with `--with-crypto=openssl`; see [Configuration](Configuration#configuring-authentication).

FRR 10.8 has not been released. Until it is, the features in its column need FRR master.

## Build host

Only to build from source: a C compiler, libbpf, and clang 17 or later for the XDP program.
