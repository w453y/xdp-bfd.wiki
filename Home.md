# xdp-bfd

BFD with the fast path in XDP, for use standalone or as a data plane for
FRR's bfdd. The [README](https://github.com/w453y/xdp-bfd) covers what it
is and how to start it; everything that takes longer than a paragraph is
here.

- **[Deployment](Deployment)** - what to set before running it in anger,
  and the FRR versions it needs.
- **[Limitations](Limitations)** - where this deviates from stock bfdd or
  from the RFC, and why.
- **[RFC conformance](RFC-conformance)** - what is implemented per RFC,
  with the two deviations named.
- **[Supported kernels](Supported-kernels)** - which distributions and
  kernels the object loads on, measured rather than assumed.
- **[Security model](Security-model)** - the threat model, what the fast
  path does with a hostile packet, and what a flood costs.
- **[Testing](Testing)** - the suites, what each needs, and what only the
  testbed can reach.

Measurements, the benchmark captures and the instruments that produced
them live on the
[docs branch](https://github.com/w453y/xdp-bfd/tree/docs).
