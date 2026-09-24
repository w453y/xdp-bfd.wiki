# Limitations

What this will not do, and why. Most of these are consequences of sitting
underneath bfdd rather than replacing it.

## Authentication cannot be driven by stock FRR

The data-plane protocol has nowhere to put a key. `bfddp_session_msg`
carries everything else about a session and leaves authentication as a
`TODO` upstream, and bfdd offloads an authenticated session anyway: it
hands it over, the data plane has no key, and the session runs in the
clear while `show bfd peer` reports authentication as enabled.

This engine refuses that. A session it cannot protect never comes up,
which is loud and safe rather than quiet and wrong. Authentication itself
works and is exercised end to end in the test suite; it is the transport
for the keys that is missing.

**Keep authenticated sessions off the data plane until the key extension
lands upstream.** The work to add it is
[FRR #23331](https://github.com/FRRouting/frr/pull/23331).

## Keyed SHA1 follows bfdd, not the RFC

RFC 5880 s6.7.4 places the key in the Auth Key/Hash field, takes a plain
SHA1 over the whole packet, and writes the digest back into that field.
bfdd zeroes the field and computes an HMAC instead. The two do not
interoperate.

bfdd is the control plane on one side of every session here, so this
follows bfdd. Against another FRR it is correct; against a conforming
implementation it will not authenticate. Filed as
[FRR #23274](https://github.com/FRRouting/frr/issues/23274).

## No keyed MD5

Types 2 and 3 are not implemented, because no bfdd keychain algorithm
maps onto them. Nothing that bfdd can configure can reach this path.

## Demand mode verifies the path; stock bfdd does not

A system in demand mode holds its detection timer, which is what demand
mode is for. Taken literally that means nothing can ever bring such a
session down, because the timer that would notice is the one being held.

So a demanding session here polls periodically to confirm the path is
still there. `--demand-poll-us` sets the bound, never faster than the
session's own detection budget; `0` restores bfdd's behaviour exactly.
This is a deliberate deviation from RFC 5880 s6.6 in the safe direction,
and it is the only place this engine sends something bfdd would not.

## 1024 sessions by default, up to 8192

The table holds 1024 sessions unless `--max-sessions` says otherwise
(64-8192); the program's maps and the source-port block are sized from it
at start. bfdd will register more than fit, and the surplus stays in
software or stays down; the engine logs `session table full`.

Measured against a software bfdd peer, 300 ms timers: 2048 sessions at 4%
of a core and 4096 at 6%, with no flaps; at 8192 the engine used 12% but
the peer, running every session in software on one core, fell behind and
38 sessions flapped. At that scale also check the neighbour table: it is
shared by every network namespace, and past `gc_thresh3` the host loses
ARP for everything, its own management address included.

A released bfdd, through 10.7.1, registers every session in one burst when
it connects and loses whatever does not fit its 8 KB output buffer: about
58 sessions reach the engine and the rest stay down, on every reconnect.
[#22645](https://github.com/FRRouting/frr/pull/22645) fixes that on master.
With master, 1024 single-hop sessions at 300 ms came up in 2 s. On the
testbed VMs, with 60 sessions at 50 ms besides, the engine uses about 2% of
one core, the program about 1.3 µs per packet, and a cut session is
detected within its budget plus the 5 ms sweep.

## Two of these must not face each other

Transmission from the fast path is clocked by reception: the program
answers packets as they arrive. Two such engines pointed at each other
have no clock between them and will transmit as fast as they can process
frames.

Against bfdd this is bounded, because bfdd paces from its own timer, and
that is the deployment this is built for. Standalone mode with
`--kernel-tx` on both ends is a test configuration, not a supported one.
