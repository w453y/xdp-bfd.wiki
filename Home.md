# xdp-bfd

xdp-bfd is a Bidirectional Forwarding Detection (BFD) data plane for FRR. It runs session transmission and failure detection in the Linux kernel with XDP, so sub-second BFD sessions stay up when the host is under load.

## How it works

FRR's bfdd remains the control plane. It owns the configuration, the session state and the `show bfd` output, and hands each session to xdp-bfd over its data-plane socket. xdp-bfd answers the peer's packets from the network driver, runs the detection timers in the kernel, and reports state changes back to bfdd.

```
  FRR bfdd  ── data-plane socket (TCP 50700) ──  xdp-bfd engine
                                                     │
                                                XDP program on the interface
                                                     │
                                                  BFD peers
```

## Features

- Asynchronous mode, Poll/Final and demand mode (RFC 5880)
- Single-hop IPv4 and IPv6 (RFC 5881) and multihop (RFC 5883)
- Echo function
- Simple password, keyed SHA1 and meticulous keyed SHA1 authentication, with key chains and key rollover
- Up to 8192 sessions per host
- Restart and upgrade without session loss
- Drop of malformed, spoofed and unsolicited BFD traffic in the driver

## Documentation

| Page | Contents |
|---|---|
| [Requirements](Requirements) | Supported kernels, distributions and FRR releases |
| [Installation](Installation) | Packages, installed files, building from source |
| [Configuration](Configuration) | Connecting to FRR, restart, authentication, tuning |
| [Verification](Verification) | Confirming that sessions are offloaded |
| [Monitoring](Monitoring) | Statistics, session fields and counters |
| [Command reference](Command-reference) | Options, signals, exit status, files |
| [Troubleshooting](Troubleshooting) | Symptoms, causes and actions |
| [Limitations](Limitations) | Restrictions and differences from FRR bfdd |
| [Standards compliance](Standards-compliance) | RFC support and deviations |
| [Security considerations](Security-considerations) | Packet filtering, rate limits, privileges |
