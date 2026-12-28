---
collection: publications
ID: 'LeeLi:26:Quorums'
author: 'Edward A. Lee and Shulu Li'
title: "Replacing Quorums with Time for Fault-Tolerant Distributed Systems"
journal: 'IEEE Embedd. Syst. Letters'
month: 'August'
paperurl: 'https://doi.org/10.1109/LES.2026.3726683'
abstract: "Distributed systems often achieve fault tolerance by waiting for a quorum of replicas to agree before committing a non-commutative operation. This paper argues for a timing-based approach, where a fault is defined as a timing violation rather than a node failure. We use the resettable counter of Zhao and Haller as a running example: a system in which a shared vector counter forms a CRDT, but an occasional reset is not commutative and requires consensus. We present two implementations in the Lingua Franca coordination language. The first reaches consensus by counting acknowledgments. Requiring unanimity results in deadlock when a node fails; a majority quorum restores progress but admits inconsistencies that a node cannot detect on its own and that may persist. The second schedules a reset at a fixed logical time in the future using the maxwait mechanism, processing events in timestamp order around that point. This second approach is more deterministic, bounds the time to respond to a reset, defines failure precisely as a timing violation, and excludes slow or failed nodes from the consensus while allowing them to detect their own failure and recover."
doi: '10.1109/LES.2026.3726683'
year: '2026'
ENTRYTYPE: 'article'
---
