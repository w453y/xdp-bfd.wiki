# Testing

```
make check              # ABI pins, FSM table, bfddp parser, XDP program
sudo make check-netns   # end-to-end on veth and network namespaces
sudo make check-frr     # scenarios against stock FRR bfdd in containers
```

`make check` needs no NIC and no testbed: it drives the XDP program
through `BPF_PROG_TEST_RUN` and the engine's objects directly. The rigs
in `tests/` need root, and some need a second host.

## What each suite covers

| target | needs | covers |
|---|---|---|
| `make check-host` | nothing | ABI pins, HMAC vectors, the state machine, the bfddp parser, the receive decision, the tx_cfg derivation |
| `make check` | root, a BPF kernel | the above plus the XDP program through `BPF_PROG_TEST_RUN` |
| `sudo make check-netns` | root | the userspace drains through real sockets, then the end-to-end suite on veth and namespaces |
| `sudo make check-frr` | root, a container runtime | scenarios against stock FRR bfdd, including graceful restart and a poll sequence |

`tests/testbed/` holds rigs that assert but need hardware: the injection
matrix against a live mesh, and the IPv6 echo originator, which needs a
neighbour whose forwarding sysctl can be flipped.

The injection matrix also runs as a pre-push hook. It skips when there is
no testbed, because a hook that fails on an unrelated machine gets
disabled, and a disabled hook catches nothing.
