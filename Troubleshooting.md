# Troubleshooting

## Quick reference

| Symptom | Likely cause | Action |
|---|---|---|
| Session stays Down | Peer not configured on the remote side | Configure the peer on both ends |
| All sessions Down; `show bfd distributed` shows `File descriptor: -1` | Engine not running | Start xdp-bfd |
| bfdd never connects; `control connection from uid N, only root and uid M may connect` in the log | bfdd runs under another account, as in a container | Add `--dp-peer N`; see [Configuration](Configuration#bfdd-in-a-container) |
| `no frr account; only root may connect` in the log | The host has no `frr` account | Add `--dp-peer` with bfdd's account |
| `refused: lid=N has the same addresses on another interface or VRF` in the log | Two sessions with the same addresses on different interfaces or VRFs | Give them different local addresses; see [Limitations](Limitations) |
| bfdd cannot connect; port 50700 in use | Port taken as an ephemeral port before it was reserved | See [Port 50700 in use](#port-50700-in-use) |
| `dplane: session table full` in the log | More sessions than `--max-sessions` | Raise `--max-sessions` |
| Only about 58 sessions offloaded; `Output full events` above 0 | FRR 10.7 or earlier loses sessions on connect | Re-add the others through `vtysh`; see [Limitations](Limitations) |
| Authenticated session never comes up | Key has no algorithm, or FRR too old | See [Authenticated session never comes up](#authenticated-session-never-comes-up) |
| Echo does not work | Peer does not forward IPv4 | Enable forwarding on the peer |
| `kernel_tx` is `false` | `--kernel-tx` not set | Add `--kernel-tx <interface>` |
| Engine exits: `eth0 already has an XDP program; not replacing it` | Another XDP program on the interface | Remove the other program |
| Sessions down after `systemctl restart` | Expected: restart sends AdminDown | Use `systemctl reload` with `--pin` |
| Reload fails: `pinned state does not fit this object` | Upgrade changed the program layout, or `--max-sessions` changed | Run `systemctl restart xdp-bfd` |
| Some sessions go down 30 s after a reload | FRR 10.7 or earlier re-offloads only about 58 | Re-add them through `vtysh`; see [Limitations](Limitations) |
| `came without an interface` in the log | bfdd ran the sessions in software before the engine connected | Restart FRR while xdp-bfd is running; see [Limitations](Limitations) |

## Session stays Down

1. Confirm the peer is configured on the remote system. A session configured on one side only stays Down.

   ```
   sudo vtysh -c 'show bfd peers brief'
   ```

2. Confirm bfdd is connected to the engine: `sudo vtysh -c 'show bfd distributed'` must show a `File descriptor` other than `-1`.

3. Confirm the engine has the session. Take a snapshot as in [Verification](Verification) and check `sessions_configured`.

4. Check the counters in the snapshot. A rising `rejected` count usually means a TTL mismatch: single-hop peers must send with TTL 255.

## Port 50700 in use

```
sudo ss -tnp | grep 50700
```

If bfdd holds a socket connected to itself, the port was taken as an ephemeral port. Confirm the reservation is active, then restart FRR and xdp-bfd:

```
sysctl net.ipv4.ip_local_reserved_ports
sudo systemctl restart frr xdp-bfd
```

## Authenticated session never comes up

1. Each key in the key chain must set `cryptographic-algorithm`; see [Configuration](Configuration#configuring-authentication). Without a usable key, bfdd logs `has keychain <name> but no key it can use`. If FRR rejects `cryptographic-algorithm sha-1` or `hmac-sha-1` with a validation error, it was built without OpenSSL. If it does not accept `sha-1` at all, the FRR release does not have it; see [Requirements](Requirements).
2. FRR must be 10.8 or later. FRR 10.7 offloads the session without its keys, and xdp-bfd will not run it unauthenticated; earlier releases have no BFD authentication.
3. Both ends must use the same keyed SHA1 algorithm. With `hmac-sha-1` the remote system must be FRR using `hmac-sha-1`; to work with other implementations, use `sha-1` on both ends. See [Configuration](Configuration#configuring-authentication).
4. Check `auth-bad` and `auth-mismatch` in the snapshot. `auth-bad` indicates a key mismatch; `auth-mismatch` indicates authentication is configured on only one side.

## Sessions up, but not offloaded

| Snapshot shows | Cause |
|---|---|
| `kernel_tx: false` | `--kernel-tx` not set |
| `sessions_configured: 0` | bfdd not connected; check `--dplaneaddr` against `--dplane` |
| `sessions_configured` below bfdd's session count | FRR 10.7 or earlier lost sessions on connect, or the session table is full |
| `last_ktx_us: 0` on an Up session | Session answered from userspace |

## Collecting information for a report

```
xdp-bfd --version
uname -r
sudo journalctl -u xdp-bfd -b
sudo vtysh -c 'show version' -c 'show bfd distributed' -c 'show bfd peers'
sudo systemctl kill -s SIGUSR1 --kill-whom=main xdp-bfd; cat /tmp/bfd_tx_stats.json
ip -d link show
```
