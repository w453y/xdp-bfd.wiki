# Deployment

- **Reserve the dplane port** from the ephemeral range
  (`net.ipv4.ip_local_reserved_ports = 50700`). A bfdd dplane client
  retrying against a missing listener can TCP self-connect and
  permanently steal the port, which `SO_REUSEADDR` does not recover. Do
  not also reserve 65472-65535: the engine binds its own session slots
  there, and `ip_local_reserved_ports` blocks explicit `bind()` too.
- **`--dp-hold <sec>`** keeps wire sessions alive across a bfdd restart,
  adopting them again by address pair with discriminator continuity and
  tearing them down at the deadline if bfdd never returns. Default 0
  preserves drop-and-recreate.
- **`--deadman-us <usec>`** bounds how long the fast path will answer for
  an engine that has stopped making progress. Default 1s; 0 disables.
- **`--demand-poll-us <usec>`** bounds how long a demanding session may go
  without verifying its path. Default 1s; 0 disables.
- **Echo needs the neighbour to forward.** An echo packet is
  self-addressed, so the far end loops it back only with forwarding
  enabled for that family.
- **A keychain key needs its algorithm set explicitly.** bfdd selects
  only `cleartext` or `hmac-sha-1`, and a key defaults to neither.
  Configuring `key-string` alone leaves the session unauthenticated
  while `show bfd peer` still reports authentication configured.

Several bfdd fixes this work depends on are upstream but absent from
packaged releases up to 10.5.1. On those, prefer the TCP transport
(`unixc:` client mode fails every connect), and with more than about 20
peers add them via vtysh after the data plane connects rather than from
`frr.conf`.
