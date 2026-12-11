# GHSA-65g4-c4v4-9rfq: Two peers can stop a syncing node at a block they advertise by refusing it with an oversized `notfound`

| Field | Value |
| --- | --- |
| Repo | ZcashFoundation/zebra |
| GHSA | GHSA-65g4-c4v4-9rfq |
| CVE | none assigned |
| Severity | high (CVSS 7.5) |
| CWE | CWE-222 |
| Published | 2026-12-10T16:27:48Z |
| Updated | 2026-12-10T16:27:48Z |
| Affected | zebrad <=7.1.0 (patched: 7.2.0) |
| Advisory URL | https://github.com/ZcashFoundation/zebra/security/advisories/GHSA-65g4-c4v4-9rfq |

## Description (verbatim)

## Summary

Two connected peers can stop a syncing Zebra node just below a block of their choosing, for as long as they stay connected, even when honest peers that have the block are also connected. Each peer advertises the block with a one-hash `inv`, then refuses it with a `notfound` message that lists more than 1,000 entries and puts the requested block after the first 1,000. Zebra ends the request, but records the refusal from only the first 1,000 entries, so it never learns that the peer refused this block. The peer stays the preferred source, and every retry goes back to it. The peers do not need the block, proof of work, or the `NODE_NETWORK` service bit, and they are never scored or disconnected.

Fixed in `zebrad` 7.2.0.

## Details

### Am I affected

You are affected if all of the following hold:

- You run `zebrad` 7.1.0, or a build from the tags 7.2.0-beta.0 to 7.2.0-beta.3.
- Your node is doing initial sync, or is catching up after being offline.
- Your node connects to untrusted peers (the default on Mainnet and Testnet).

Default configurations are affected. A node that is already at the chain tip has not been shown to be affected. `zebrad` 7.0.0 and earlier, and 7.1.0-alpha.0, do not contain the change that introduced this.

### Root cause

Line references are pinned to v7.1.0.

1. **Advertising a block is free.** Any `inv` that holds exactly one block hash registers its sender as having that block ([`zebra-network/src/peer/handshake.rs:1313-1326`](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebra-network/src/peer/handshake.rs#L1313-L1326)).

2. **Sync downloads go to advertisers first.** The syncer asks for each block without naming a source ([`zebrad/src/components/sync/downloads.rs:424-427`](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebrad/src/components/sync/downloads.rs#L424-L427)). The peer set sends that request to a ready peer that advertised the block before it considers any other peer ([`zebra-network/src/peer_set/set.rs:1570-1580`](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebra-network/src/peer_set/set.rs#L1570-L1580), [`:1631-1637`](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebra-network/src/peer_set/set.rs#L1631-L1637)).

3. **A refusal is meant to move the retry elsewhere.** When a peer answers `notfound`, the inventory registry replaces the peer's "available" status for that block with "missing", and a later `inv` from the same peer cannot reset it ([`zebra-network/src/peer_set/inventory_registry.rs:569-577`](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebra-network/src/peer_set/inventory_registry.rs#L569-L577)). The retry policy yields so that this update reaches the peer set before the retry is routed ([`zebra-network/src/policies.rs:35-43`](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebra-network/src/policies.rs#L35-L43)).

4. **The registry keeps only the first 1,000 entries of a `notfound`.** The "missing" status is built from the wire message ([`handshake.rs:1347-1359`](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebra-network/src/peer/handshake.rs#L1347-L1359)), and `new_missing_multi()` truncates it to `MAX_INV_PER_MAP` entries ([`inventory_registry.rs:208-223`](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebra-network/src/peer_set/inventory_registry.rs#L208-L223), [`:53`](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebra-network/src/peer_set/inventory_registry.rs#L53)). A `notfound` can carry up to 50,000 entries on the wire ([`zebra-network/src/protocol/external/inv.rs:190`](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebra-network/src/protocol/external/inv.rs#L190)).

5. **The connection looks at every entry.** If the requested block is anywhere in the `notfound`, the request ends with `NotFoundResponse` ([`zebra-network/src/peer/connection.rs:334-364`](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebra-network/src/peer/connection.rs#L334-L364)).

6. **The peer set records nothing for that error.** It deliberately does not count `NotFoundResponse` as a failure, because the registry is expected to hold the refusal ([`set.rs:1749-1757`](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebra-network/src/peer_set/set.rs#L1749-L1757)). With the block listed after entry 1,000, the registry holds only the padding. The peer is neither "missing" nor "failed", and it never returned a block, so the turn-taking added for GHSA-g9rc-89v4-hhvf does not start ([`set.rs:1530-1553`](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebra-network/src/peer_set/set.rs#L1530-L1553)).

7. **Every retry takes the same route.** The syncer retries a download three times, hedges it, and restarts its round after 67 seconds ([`zebrad/src/components/sync.rs:104`](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebrad/src/components/sync.rs#L104), [`:589-594`](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebrad/src/components/sync.rs#L589-L594), [`:263`](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebrad/src/components/sync.rs#L263)). The refusal is immediate, so no timeout records a failure either. A second advertising peer covers the moments when the first is busy.

The padding can be one hash repeated 1,000 times, so the refusal is a 36 kB message. A one-hash `inv` every 30 seconds keeps the advertisement alive; registry entries last 53 to 106 seconds ([`zebra-network/src/constants.rs:154`](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebra-network/src/constants.rs#L154)).

**This is a regression in 7.1.0.** The truncation dates from 2023 and was harmless: in 7.0.0, a request that ended with `NotFoundResponse` also marked the requested block as missing for that peer directly, whatever the `notfound` listed ([`zebra-network/src/peer/client.rs:398-415` at v7.0.0](https://github.com/ZcashFoundation/zebra/blob/v7.0.0/zebra-network/src/peer/client.rs#L398-L415)). Commit [`c9a0ce2bb`](https://github.com/ZcashFoundation/zebra/commit/c9a0ce2bbb5175e211f686eeb92acc92d6b441cb) removed that path. It first shipped in 7.1.0 and is in the 7.2.0 pre-release tags.

### Patches

Fixed in `zebrad` 7.2.0 (`zebra-network` 17.0.0). Upgrade to 7.2.0 or later.

The peer set now records a refusal from the outcome of the request, for the block that was requested, instead of from the truncated wire message ([`set.rs:1808-1825` at v7.2.0](https://github.com/ZcashFoundation/zebra/blob/v7.2.0/zebra-network/src/peer_set/set.rs#L1808-L1825), [`:1159-1164`](https://github.com/ZcashFoundation/zebra/blob/v7.2.0/zebra-network/src/peer_set/set.rs#L1159-L1164)). Refusals are kept in their own map, which only the peer set writes, so a peer cannot overwrite or evict its own record with later `inv` or `notfound` messages ([`inventory_registry.rs:130-144` at v7.2.0](https://github.com/ZcashFoundation/zebra/blob/v7.2.0/zebra-network/src/peer_set/inventory_registry.rs#L130-L144)). A peer that refused a block is no longer counted among its advertisers ([`inventory_registry.rs:311-318` at v7.2.0](https://github.com/ZcashFoundation/zebra/blob/v7.2.0/zebra-network/src/peer_set/inventory_registry.rs#L311-L318)), and a refusal also starts the turn-taking between advertisers and other peers that GHSA-g9wm-xjq3-x3c2 added.

A `notfound` stays a normal answer. It is not scored, and the peer is not disconnected.

### Workarounds

None at the configuration level. Upgrade to 7.2.0 or later. On 7.1.0, the stall ends when the refusing peers disconnect, so an operator who identifies them can block their addresses at the firewall. Restarting `zebrad` clears the routing records, but the peers can connect and advertise again.

### Credit

Reported by the OSS scanner (@oss-scanner), finding ANT-2026-EUJTND64, with a reproducer against an unmodified `zebrad` and a proposed fix.

### References

- [CWE-222: Truncation of Security-relevant Information](https://cwe.mitre.org/data/definitions/222.html)
- GHSA-g9rc-89v4-hhvf: routing capture by a peer that returns a forged body, fixed in 7.1.0.
- GHSA-g9wm-xjq3-x3c2: routing capture by peers that advertise a block and do not answer, fixed in 7.2.0.
- Fix commit: [`8cca2f72`](https://github.com/ZcashFoundation/zebra/commit/8cca2f72e22e686b736327f458f6c1728eb7472f)
- [Zebra 7.2.0 release](https://github.com/ZcashFoundation/zebra/releases/tag/v7.2.0)
- [`zebra-network/src/peer_set/inventory_registry.rs` at v7.1.0](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebra-network/src/peer_set/inventory_registry.rs)
- [`zebra-network/src/peer_set/set.rs` at v7.1.0](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebra-network/src/peer_set/set.rs)
- [`zebra-network/src/peer/connection.rs` at v7.1.0](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebra-network/src/peer/connection.rs)

## Proof of concept

The reporter supplied a reproducer that drives an unmodified `zebrad` on the stock Regtest configuration over loopback, with two refusing peers and five honest peers that serve the whole chain:

- With the requested block listed first of 1,001 entries, the node syncs all 30 blocks in about 4 seconds.
- With the same 1,001 entries and the requested block listed last, the node stays at height 9 of 30 for the whole 180 second window. The refusing peers are asked for block 10 several hundred times, and no honest peer is asked once. Every peer keeps a misbehavior score of 0.

The reporter also measured a 900 second hold, and a 700 second hold on a build with the Mainnet 67 second restart delay. Zebra triage confirmed each step in source at v7.1.0 and has not run the reproducer.

## Impact

A node in initial sync or catching up makes no progress past the refused block while the peers stay connected and keep advertising it. The block is available from honest peers the node is connected to, and the node does not ask them. Nothing ends the stall from the node's side: the peers are not scored, banned, or disconnected.

The attacker needs two connections from two IP addresses, the hash of a block ahead of the node's downloads, and the advertisement in place before the node asks an honest peer for that block. A block that is already being fetched cannot be held.

The effect lasts while the peers stay connected. Nothing is written to disk, and sync resumes when the peers disconnect or stop advertising. There is no crash, no consensus divergence, no state corruption, and no effect on funds. A node already at the chain tip was not tested: there, honest peers also advertise each new block, so the refusing peers are not its only advertisers.

