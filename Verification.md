# Verification

`show bfd peers` reports the same whether a session is offloaded or run by bfdd in software. Use the steps below to confirm that xdp-bfd is running the sessions.

## Confirm the engine started and bfdd connected

```
sudo journalctl -u xdp-bfd -b
```

```
kernel-tx: XDP attached to eth0 (native mode, link)
dplane: listening on 127.0.0.1:50700 (bfdd: ipv4c:127.0.0.1:50700)
dplane: accepting root and uid 999
dplane: bfdd connected
```

| Line | Meaning |
|---|---|
| `XDP attached to eth0 (native mode ...)` | The program is attached in the driver. `generic mode` means the driver lacks native XDP; sessions still work. |
| `dplane: accepting root and uid 999` | Over TCP, the accounts that may connect: root and bfdd's. |
| `dplane: bfdd connected` | bfdd is offloading sessions. Without it, bfdd runs every session in software. |

## Confirm the connection from FRR

```
sudo vtysh -c 'show bfd distributed'
```

```
                  Data plane
                  ==========
             File descriptor: 16
                 Input bytes: 89511
              Input messages: 2558
                Output bytes: 377808
             Output messages: 3002
          Output full events: 0
```

bfdd is connected when `File descriptor` is a number other than `-1`. `-1` means no data plane is connected, and the offloaded sessions are not running.

## Confirm the program is attached

```
ip link show dev eth0 | grep -o 'prog/xdp id [0-9]*'
```

```
prog/xdp id 265
```

No output means no XDP program is attached.

## Confirm the sessions are offloaded

Request a statistics snapshot and compare the session counts with bfdd's:

```
sudo systemctl kill -s SIGUSR1 --kill-whom=main xdp-bfd
python3 -c 'import json; d = json.load(open("/tmp/bfd_tx_stats.json")); print(d["kernel_tx"], d["sessions_up"], "/", d["sessions_configured"])'
```

```
True 64 / 64
```

```
sudo vtysh -c 'show bfd peers brief' | head -1
```

```
Session count: 64
```

The engine is running the sessions when:

- `kernel_tx` is `True`
- `sessions_configured` equals the number of sessions bfdd has
- `sessions_up` equals the number bfdd reports Up

If these do not match, see [Troubleshooting](Troubleshooting). The fields are described in [Monitoring](Monitoring).
