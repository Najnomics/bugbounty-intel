# GHSA-g9wm-xjq3-x3c2: Peers that advertise a block and withhold it can take every download of that block and stop a node's sync

| Field | Value |
| --- | --- |
| Repo | ZcashFoundation/zebra |
| GHSA | GHSA-g9wm-xjq3-x3c2 |
| CVE | none assigned |
| Severity | high (CVSS 7.5) |
| CWE | CWE-345 |
| Published | 2026-12-10T16:14:51Z |
| Updated | 2026-12-10T16:14:51Z |
| Affected | zebrad <= 7.1.0 (patched: 7.2.0) |
| Advisory URL | https://github.com/ZcashFoundation/zebra/security/advisories/GHSA-g9wm-xjq3-x3c2 |

## Description (verbatim)

## Summary

A group of peers can stop a Zebra node from downloading a block it needs, for as long as they stay connected. Each peer sends a one-hash `inv` for the block, which costs nothing, and then does not answer when Zebra asks for it. Zebra prefers peers that advertised a block over every other peer that could serve it, so while the group always has one member that has not recently timed out, the request never reaches an honest peer. A node that is catching up stops at that block. A node at the chain tip stops at a new block if the same peers also keep its copy from arriving through block gossip. The peers need no proof of work, are not disconnected for withholding, and can connect from separate IPv4 addresses or separate IPv6 /64 prefixes.

Fixed in `zebrad` 7.2.0.

## Details

**Affected versions.** `zebrad` 7.1.0 and earlier, and the pre-release tags 7.2.0-beta.0 to 7.2.0-beta.3, in the default configuration. Line references below are pinned to v7.1.0.

**Advertising a block is free and unauthenticated.** Any `inv` message that holds exactly one block hash registers its sender as having that block ([`zebra-network/src/peer/handshake.rs:1313-1326`](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebra-network/src/peer/handshake.rs#L1313-L1326)). The hash can be any hash, including a block far behind the tip that honest peers no longer advertise.

**Sync downloads go to advertisers first.** The syncer asks for every block without naming a source ([`zebrad/src/components/sync/downloads.rs:424-427`](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebrad/src/components/sync/downloads.rs#L424-L427)). `select_inv_route` sends that request to a ready peer that advertised the block and has not recently failed to return it, before it considers any other serving peer ([`zebra-network/src/peer_set/set.rs:1631-1637`](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebra-network/src/peer_set/set.rs#L1631-L1637)).

**Withholding costs one short-lived mark.** When the peer does not answer within 20 seconds ([`zebra-network/src/constants.rs:106`](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebra-network/src/constants.rs#L106)), the request fails and the connection stays open ([`zebra-network/src/peer/connection.rs:889-908`](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebra-network/src/peer/connection.rs#L889-L908)). The peer set records the peer as having failed to return that block ([`set.rs:1137-1146`](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebra-network/src/peer_set/set.rs#L1137-L1146)), and skips it for that block. The record expires after two registry rotations of 53 seconds each ([`constants.rs:154`](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebra-network/src/constants.rs#L154)). A peer cannot clear its own record by advertising again, but another address that has not failed yet is preferred at once.

**The 7.1.0 fix for GHSA-g9rc-89v4-hhvf does not cover this.** That fix makes advertisers take turns with other peers only after some peer has returned the block and the caller asked for it again ([`set.rs:1530-1535`](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebra-network/src/peer_set/set.rs#L1530-L1535)). A block that was only withheld is never recorded as returned, so the turn-taking does not start, and advertisers keep their preference.

**Enough addresses keep one advertiser eligible at all times.** The syncer retries a download three times and restarts its round after 67 seconds ([`zebrad/src/components/sync.rs:104`](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebrad/src/components/sync.rs#L104), [`:263`](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebrad/src/components/sync.rs#L263)), so it uses up a few advertisers per round while their records last up to 106 seconds. The reporters measured that 16 to 24 advertising addresses, depending on how many requests run at once, take every request for the block. Zebra allows one connection per IPv4 address or per IPv6 /64 prefix ([`zebra-network/src/protocol/external/addr/canonical.rs:80-98`](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebra-network/src/protocol/external/addr/canonical.rs#L80-L98)), and 125 inbound connections by default ([`constants.rs:64`](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebra-network/src/constants.rs#L64), [`:86`](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebra-network/src/constants.rs#L86)). One host with a routed IPv6 prefix wider than a /64 can supply that many addresses.

**At the chain tip, honest advertisers can be pushed out.** Honest peers advertise a new block once. The registry keeps at most 70 advertisers per block and drops the oldest first ([`zebra-network/src/peer_set/inventory_registry.rs:68`](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebra-network/src/peer_set/inventory_registry.rs#L68), [`:604-607`](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebra-network/src/peer_set/inventory_registry.rs#L604-L607)), so more than 70 later advertisements remove the honest entries. The block must also fail to arrive through gossip. The gossip downloader ignores later advertisements of a block that is already being downloaded ([`zebrad/src/components/inbound/downloads.rs:337-349`](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebrad/src/components/inbound/downloads.rs#L337-L349)), and it runs at most 20 downloads at once by default ([`:351-362`](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebrad/src/components/inbound/downloads.rs#L351-L362)). A peer that advertises the block first and withholds it, or 20 addresses that keep the queue full, leave the syncer as the only way to get the block.

**Patches.** Fixed in `zebrad` 7.2.0 (`zebra-network` 17.0.0). Upgrade to 7.2.0 or later.

Once any peer fails to return a block, or answers `notfound` for it, Zebra treats later requests for that block as repeats ([`inventory_registry.rs:399-403` at v7.2.0](https://github.com/ZcashFoundation/zebra/blob/v7.2.0/zebra-network/src/peer_set/inventory_registry.rs#L399-L403)). In a repeat request, the peers that did not advertise the block take turns with the peers that did, and the peers that did not advertise it go first ([`set.rs:1557-1580` at v7.2.0](https://github.com/ZcashFoundation/zebra/blob/v7.2.0/zebra-network/src/peer_set/set.rs#L1557-L1580)). The record is kept for the block, not the connection, so a peer that disconnects when it is asked does not clear it ([`set.rs:1147-1154` at v7.2.0](https://github.com/ZcashFoundation/zebra/blob/v7.2.0/zebra-network/src/peer_set/set.rs#L1147-L1154)).

The first request for a block can still go to a peer that advertised it. What changed is that the retries no longer all go to advertisers.

**Workarounds.** None at the configuration level. Upgrade to 7.2.0 or later. On an affected version, restarting `zebrad` clears the registry, but the peers can advertise again.

**Timeline.**

- 2026-11-17: GHSA-g9rc-89v4-hhvf published with Zebra 7.1.0. Its fix covers blocks that a peer returned with a forged body.
- 2026-11-25: Partner report received (ZRT-01, ZRT-02), with component reproductions and proposed fixes.
- 2026-11-25: Zebra triage verifies the code path on v7.1.0.
- 2026-11-30: Fix committed.
- 2026-12-01: Zebra 7.2.0 released with the fix.

**References.**

- GHSA-g9rc-89v4-hhvf: the routing capture by a peer that returns a forged body, fixed in 7.1.0.
- GHSA-65g4-c4v4-9rfq: the routing capture by peers that refuse a block with an oversized `notfound`, fixed in 7.2.0.
- GHSA-h9hm-m2xj-4rq9: the earlier gossip queue saturation and syncer halt, fixed in 4.4.0.
- Fix commits: [`32b23b2a`](https://github.com/ZcashFoundation/zebra/commit/32b23b2a4595b8b50238ab0f676f484010ecb79f), [`8bea9b51`](https://github.com/ZcashFoundation/zebra/commit/8bea9b5191cb41f9a4f3d46a5aeef94f7cf47ddc)
- [Zebra 7.2.0 release](https://github.com/ZcashFoundation/zebra/releases/tag/v7.2.0)
- [CWE-345: Insufficient Verification of Data Authenticity](https://cwe.mitre.org/data/definitions/345.html)
- [`zebra-network/src/peer_set/set.rs` at v7.1.0](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebra-network/src/peer_set/set.rs)
- [`zebra-network/src/peer_set/inventory_registry.rs` at v7.1.0](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebra-network/src/peer_set/inventory_registry.rs)

## Proof of concept

The reporters supplied in-tree tests against v7.1.0 that drive the peer set with mock peer connections:

- A syncing node asks for a block that 16 or more peers advertise and withhold, and one honest peer holds without advertising. Over about an hour of simulated time, every request goes to an advertising peer and none reaches the honest peer. With no advertisers, every request reaches the honest peer.
- At the tip, with 80 withholding advertisers and up to four honest advertisers, no request reaches an honest peer in any trial. With four withholding advertisers, the block is always delivered.
- The gossip downloader drops every honest advertisement of a block whose first advertiser withholds it, and 20 withholding addresses keep the gossip queue full.

These are component tests. The reporters also ran an end-to-end test against a whole node on real connections and confirmed the halt: the node stays stopped while the peers remain connected, and recovers about 80 to 110 seconds after they disconnect, when their inventory registry entries expire. Zebra triage confirmed each step in source at v7.1.0 and has not run the tests.

## Impact

A node that is syncing or catching up makes no progress past the withheld block while the peers stay connected and keep advertising it. A node at the tip stops following the chain at a new block if the peers also keep that block out of gossip, which takes more of them: the reporters estimate 81 to 100 inbound connections for the tip case, against 16 to 24 for a syncing node. In both cases the block is available from honest peers that the node is connected to, and the node does not ask them.

The effect lasts while the peers stay connected, and for about 80 to 110 seconds after they leave, until their inventory registry entries expire. Nothing is written to disk, and a restart clears the routing records. There is no crash, no consensus divergence, no state corruption, and no effect on funds.

**Credit.** Reported by Shielded Labs engineers Mark Henderson (@aphelionz) and Shoaib Ahmed (@hu55a1n1), with component reproductions and proposed fixes.
