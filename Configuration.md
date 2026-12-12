# Configuration

## Before you begin

- xdp-bfd is installed; see [Installation](Installation).
- FRR is installed with bfdd enabled, at a release listed in [Requirements](Requirements).
- You know the interface the BFD peers are reached over. The examples use `eth0`.

## Configuring the data-plane connection

bfdd connects to xdp-bfd on TCP port 50700 on the loopback address. The package reserves this port so the kernel never assigns it as an ephemeral port (`/usr/lib/sysctl.d/50-xdp-bfd.conf`).

1. Point bfdd at the data plane. In `/etc/frr/daemons`:

   ```
   bfdd=yes
   bfdd_options="  --daemon -A 127.0.0.1 --dplaneaddr ipv4c:127.0.0.1:50700"
   ```

2. Set the engine arguments. In `/etc/xdp-bfd/engine.conf`:

   ```
   XDP_BFD_ARGS="--dplane 50700 --kernel-tx eth0"
   ```

   `--kernel-tx` attaches the XDP program to `eth0`. When bfdd places a session on another interface, the program is attached there as well. Without `--kernel-tx`, the engine runs every session in software.

3. Start xdp-bfd, then restart FRR so bfdd connects:

   ```
   sudo systemctl enable --now xdp-bfd
   sudo systemctl restart frr
   ```

   Start xdp-bfd first; the service is ordered before `frr.service`. Until bfdd connects, the engine runs none of its sessions. bfdd retries the connection, so starting the engine later also works, but sessions on interfaces other than the `--kernel-tx` one can then run in userspace; see [Limitations](Limitations).

4. Configure BFD peers in FRR as usual. No per-session configuration is needed in xdp-bfd.

5. Verify the offload; see [Verification](Verification).

## Configuring restart without session loss

By default, stopping the engine takes its sessions down. With a hold time and pinned state, the engine can be restarted or upgraded without its peers seeing a change.

1. Add to `XDP_BFD_ARGS`:

   ```
   XDP_BFD_ARGS="--dplane 50700 --kernel-tx eth0 --dp-hold 30 --pin /run/xdp-bfd-pin"
   ```

   - `--dp-hold 30` keeps sessions running for 30 seconds while bfdd is disconnected.
   - `--pin /run/xdp-bfd-pin` keeps the XDP program and its session state on a bpffs mount, which `xdp-bfd-pin.service` provides.

2. Restart the service once to apply the arguments:

   ```
   sudo systemctl restart xdp-bfd
   ```

From then on, use `systemctl reload xdp-bfd` to restart the engine. A new engine starts, takes over the sessions from the running one, and the old engine exits. Package upgrades reload automatically.

`systemctl restart` and `systemctl stop` always take the sessions down, sending AdminDown to every peer.

A new engine whose XDP program layout differs from the running one cannot take over: after an upgrade that changes the layout, or after changing `--max-sessions`. The reload fails, the running engine is unaffected, and a `systemctl restart` is required.

With FRR 10.7 and earlier, see [Limitations](Limitations) before relying on reload.

## Configuring authentication

Authentication requires FRR 10.8 or later; see [Requirements](Requirements). Keyed SHA1 also requires FRR built with OpenSSL: `show version` lists `--with-crypto=openssl` among the configure options. Otherwise FRR rejects `cryptographic-algorithm sha-1` and `hmac-sha-1`, together with the rest of the configuration loaded with it. Simple password authentication works with any build.

Configure authentication in FRR with a key chain. xdp-bfd receives the keys and their lifetimes from bfdd, and performs key rollover itself.

Each key must set its algorithm explicitly: `sha-1` or `hmac-sha-1` for keyed SHA1, or `cleartext` for a simple password. bfdd cannot use a key without one. If no key in the chain is usable, the session stays down, and bfdd logs `has keychain <name> but no key it can use`.

The two keyed SHA1 algorithms compute different digests, and both ends of a session must use the same one:

- `sha-1` computes the digest defined in RFC 5880 and interoperates with other BFD implementations. It requires FRR master; see [Requirements](Requirements). The key is at most 20 bytes.
- `hmac-sha-1` computes an HMAC-SHA1, as FRR releases do. It interoperates only with FRR using `hmac-sha-1`.

```
key chain BFD-KEYS
 key 1
  key-string secret
  cryptographic-algorithm hmac-sha-1
  send-lifetime 00:00:00 Jan 1 2026 infinite
  accept-lifetime 00:00:00 Jan 1 2026 infinite
 exit
exit
!
bfd
 peer 192.0.2.2 interface eth0
  authentication key-chain BFD-KEYS
  authentication algorithm meticulous
 exit
exit
```

`authentication algorithm meticulous` selects meticulous keyed SHA1; omit it for keyed SHA1. Lifetimes are optional. To roll over, add the next key with overlapping lifetimes.

To change existing sessions from `hmac-sha-1` to `sha-1`, change the key on both ends; the session goes down until both use the same algorithm.

## Configuring echo

Configure echo in FRR as usual. The peer must forward IPv4 traffic, because IPv4 echo packets are addressed to the sender itself and return only through the peer's forwarding. xdp-bfd sends echo no faster than the peer's Required Min Echo RX Interval.

Echo measures the path only. Losing echo packets never takes a session down; sessions go down on control packets alone.

## bfdd in a container

Over TCP the engine admits only root, its own account and the host's `frr` account. If bfdd runs in a container under another UID, give that UID with `--dp-peer`:

```
--dp-peer 100
```

The engine logs the accounts it admits at start:

```
dplane: accepting root and uid 999
```

## Tuning

The defaults suit most deployments. All options are described in [Command reference](Command-reference).

| Option | Default | Change it when |
|---|---|---|
| `--max-sessions` | 1024 | More than 1024 sessions are needed (up to 8192) |
| `--dp-hold` | 0 | Sessions must survive a bfdd restart |
| `--deadman-us` | 3000000 | A different bound is needed for an unresponsive engine |
| `--demand-poll-us` | 1000000 | Demand-mode sessions should verify the path more or less often |
| `--spread-pass` | off | The interface may be flooded with non-BFD traffic |
| `--sched-deadline` | 1000/10000 (service) | The kernel refuses the reservation, or another policy is wanted |

### Hosts exposed to traffic floods

Non-BFD traffic is processed on the same CPU that receives BFD. To keep a flood of other traffic from delaying BFD:

- Add `--spread-pass`, which moves the processing of non-BFD traffic to other CPUs. It changes the receive path for all traffic on the interface.
- On Intel igb interfaces, disable flow control and hash UDP on ports:

  ```
  sudo ethtool -A eth0 autoneg off rx off tx off
  sudo ethtool -N eth0 rx-flow-hash udp4 sdfn
  sudo ethtool -N eth0 rx-flow-hash udp6 sdfn
  ```

## Standalone mode

Without FRR, the engine runs one static session, intended for testing:

```
XDP_BFD_ARGS="192.0.2.1 192.0.2.2 --kernel-tx eth0"
```

The `--auth`, `--demand` and `--demand-poll-us` options apply to this session.
