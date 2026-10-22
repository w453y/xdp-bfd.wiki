# Installation

## Installing the package

Packages are available for Debian 12 and 13, Ubuntu 24.04 and Fedora.

```
sudo dpkg -i xdp-bfd_*.deb
sudo dnf install ./xdp-bfd-*.rpm
```

The installation checks that the XDP program loads on the running kernel and prints the result:

```
xdp-bfd: the XDP object loads and is ABI-matched on this kernel (6.8.0-31-generic).
```

The installation succeeds even when the program cannot load. In that case, check the kernel against [Requirements](Requirements).

The service is installed disabled. Configure it as described in [Configuration](Configuration) before enabling it.

## Installed files

| Path | Purpose |
|---|---|
| `/usr/sbin/xdp-bfd` | Engine |
| `/usr/sbin/xdp-bfd-observe` | Debugging tool; see [Command reference](Command-reference) |
| `/usr/lib/xdp-bfd/bfd_xdp.o` | XDP program |
| `/etc/xdp-bfd/engine.conf` | Engine arguments |
| `/usr/lib/systemd/system/xdp-bfd.service` | Engine service |
| `/usr/lib/systemd/system/xdp-bfd-pin.service` | bpffs mount for restart without session loss |
| `/usr/lib/sysctl.d/50-xdp-bfd.conf` | Reserves the data-plane port |
| `/usr/share/doc/xdp-bfd/examples/frr-daemons.snippet` | Example FRR `daemons` lines |

The service runs as the `xdp-bfd` user with `CAP_BPF`, `CAP_PERFMON`, `CAP_NET_ADMIN`, `CAP_NET_RAW`, `CAP_SYS_NICE` and `CAP_CHOWN`.

## Building from source

```
make
sudo make install
```

Build requirements are listed in [Requirements](Requirements).

## Upgrading

Install the new package over the old one. A running engine configured for restart without session loss (see [Configuration](Configuration)) is reloaded without its peers noticing; otherwise it is restarted.
