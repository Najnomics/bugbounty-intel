# GHSA-fg6x-vrrf-7qff: Peers can crash Besu with OutOfMemoryError by sending EIP-7702 transactions with oversized authorization lists, decoded before any size or gas check

| Field | Value |
| --- | --- |
| Repo | hyperledger/besu |
| GHSA | GHSA-fg6x-vrrf-7qff |
| CVE | none assigned |
| Severity | medium |
| CWE | CWE-770 |
| Published | 2026-12-14T02:19:14Z |
| Updated | 2026-12-14T02:19:14Z |
| Affected | org.hyperledger.besu:besu <= 26.11.1 (patched: 26.11.2) |
| Advisory URL | https://github.com/besu-eth/besu/security/advisories/GHSA-fg6x-vrrf-7qff |

## Description (verbatim)

### Impact

Besu decodes the whole authorization list of an EIP-7702 (type 4) transaction received from a peer, with no bound on the number of entries, before any size or validity check runs. The 128 KiB per-transaction limit (`--tx-pool-max-tx-bytes`) and the gas checks that make such a transaction invalid are applied only afterwards, at transaction pool admission. Each authorization costs at least 25,000 gas, so a valid transaction can carry at most 671 of them under the EIP-7825 transaction gas cap. A single transaction in a message under the 10 MiB RLPx limit can carry about 360,000.

A remote, unauthenticated peer can put such a transaction in a `PooledTransactions` reply or a `Transactions` message. Besu then builds a `CodeDelegation` object for every entry, roughly 120 MB of heap for one 9.7 MB message. No RPC or Engine API access is needed, only peer connections.

In the reporter's test on a private devnet, 15 peers each sent seven such `PooledTransactions` replies, 105 in all. Besu 26.11.0 with default JVM settings (about 8 GiB of heap) stalled its event loop and then exited with `java.lang.OutOfMemoryError: Java heap space` about 85 seconds after the first replies. A control run of 105 replies with one authorization each stayed healthy. With a 16 GiB heap, up to 135 replies did not crash Besu.

### Patches

Fixed in Besu 26.11.2. Besu now bounds the authorization list of every transaction received from a peer, before decoding any entry, by the number of authorizations the fork's gas rules allow (671 under Osaka, for example). A peer that sends a longer list is disconnected for breach of protocol.

### Workarounds

Upgrade to 26.11.2. No configuration option avoids the decoding. A larger heap raises the number of messages needed to exhaust it, but does not remove the issue.

### References

- Patch commit on `main`: https://github.com/besu-eth/besu/commit/a154a53ceeaca01aaada3c977e44cfae83e3c91f
- Release: https://github.com/besu-eth/besu/releases/tag/26.11.2
- Related: GHSA-rw6m-h55m-hggm (per-transaction encoded-size limit at pool admission) and GHSA-pmrq-5v5f-x6mf (authorization `chainId` width in the same decoder)

