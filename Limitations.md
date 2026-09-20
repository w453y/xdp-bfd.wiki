# Limitations

- **Authentication is unavailable through stock FRR.** `bfddp_session_msg`
  has no field to carry the key, and bfdd offloads an authenticated
  session anyway, then sends it unauthenticated while `show bfd peer`
  reports otherwise. This engine fails closed against that, so such a
  session never comes up. Keep authenticated sessions off the data plane
  until the bfddp key extension lands.
- **Keyed SHA1 follows bfdd, not RFC 5880 s6.7.4.** The RFC computes a
  plain SHA1 with the key in the Auth Key/Hash field; bfdd zeroes that
  field and computes an HMAC. They do not interoperate, and bfdd is the
  control plane on one side of every session here.
- **Keyed MD5 (types 2 and 3) is not implemented,** because no bfdd
  keychain algorithm maps onto those types.
- **Demand mode verifies the path on a timer, where stock bfdd does
  not.** A demanding system holds its detection timer, so without this
  nothing could ever take such a session down. `--demand-poll-us` sets
  how long it may go unverified (default 1s, never faster than the
  session's own detect budget); 0 restores bfdd's behaviour.
- **Two of these engines must not face each other.** RX-clocked TX has no
  clock of its own, so two `--kernel-tx` sides transmit as fast as they
  can process frames. Against bfdd this is bounded, because bfdd paces
  from its own timer.
