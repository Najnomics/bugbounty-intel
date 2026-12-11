# GHSA-65jc-h9m4-f844: A node syncing below a network upgrade bans its honest peers and stalls

| Field | Value |
| --- | --- |
| Repo | ZcashFoundation/zebra |
| GHSA | GHSA-65jc-h9m4-f844 |
| CVE | none assigned |
| Severity | medium (CVSS 5.9) |
| CWE | n/a |
| Published | 2026-12-10T16:32:03Z |
| Updated | 2026-12-10T16:32:03Z |
| Affected | zebrad <= 7.1.0 (patched: 7.2.0) |
| Advisory URL | https://github.com/ZcashFoundation/zebra/security/advisories/GHSA-65jc-h9m4-f844 |

## Description (verbatim)

## Summary

A `zebrad` node that is still syncing, and whose chain tip is below a network upgrade the rest of the network has already activated, can ban every honest peer that relays a transaction to it and then stop syncing. The node stays stalled until an operator restarts it.

This needs two things to happen together. The mempool starts while the node is still far behind, and the node then treats current-network transactions as peer misbehavior because their consensus branch ID does not match the node's own, older tip. The first step can happen without any attacker when a node has few useful peers. A remote party who controls the node's block-discovery replies during sync can also cause it deliberately.

The same node can also be cut off from the other side. A peer can give it one transaction built for the older upgrade, which the node accepts and relays; its up-to-date `zebrad` peers then ban it for 24 hours, and restarting the node does not undo those bans.

Nodes that are synced to the network tip are not affected.

The main defect is fixed in `zebrad` 7.2.0. One part, described under Patches, is not.

## Details

### Am I affected

You are affected if all of the following hold:

- You run `zebrad` 2.3.0 through 7.1.0, or a build from the tags 7.2.0-beta.0 to 7.2.0-beta.3, with the default configuration.
- The node's tip is below a network upgrade the network has already activated. That happens during a first sync, after a restart from a state copy taken before the upgrade, or when a running node stalls or loses its network connection across an activation.
- On Mainnet, the node's tip is between NU5 (height 1,687,104) and 41 blocks below NU7 (height 3,543,405).

The symptom is a syncing node that logs `activating mempool: Zebra is close to the tip` while far behind, then bans peers with `invalid mempool transaction ...: transaction uses an incorrect consensus branch id`, then repeats `sync failed without advancing the state tip`.

### Root cause

All references are to v7.1.0.

1. **The mempool can start during sync, and never stops.** The mempool starts when `SyncStatus::is_close_to_tip()` is true (`zebrad/src/components/mempool.rs:421-424`, `:634-642`). That predicate is true when the average of the most recent sync batch sizes, at most three of them, is below 20 (`zebrad/src/components/sync/status.rs:29`, `:90-114`; `zebrad/src/components/sync/recent_sync_lengths.rs:34`). A batch size is the number of new block hashes that peers returned in one block-discovery round (`zebrad/src/components/sync.rs:1099-1105`, `:1240-1246`). It measures what the peers answered, not how far the node is from the network tip. Right after startup the average covers a single batch. Once the mempool is active, a later "far from tip" status does not turn it off (`mempool.rs:482-492`), so a node that was at the tip and then falls behind while running also keeps its mempool.

2. **Relayed transactions are verified against the node's own tip.** For a version 5 or later transaction at an NU5 or later height, the verifier requires the transaction's branch ID to match the upgrade current at the node's next height, and returns `WrongConsensusBranchId` otherwise (`zebra-consensus/src/transaction.rs:849`; `zebra-consensus/src/transaction/check.rs:895-915`). A node below an activation therefore rejects every transaction the up-to-date network is relaying.

3. **That rejection carries the maximum peer score.** `WrongConsensusBranchId` scores 100 (`zebra-consensus/src/error.rs:420-465`). The mempool forgives it only inside a 50-minute window around an activation, 40 blocks at 75-second spacing (`mempool.rs:91-93`, `:96-125`, `:130-153`), then reports the score against the advertising peer (`mempool.rs:767-791`). A score of 100 bans the peer's address group for 24 hours (`zebra-network/src/constants.rs:450`, `:483`).

Each relaying honest peer is banned on its first transaction. Peers that never relay transactions are kept. The node also asks for these transactions itself: while the sync status reads "close to tip", the mempool crawler requests transaction IDs from three peers every 73 seconds (`zebrad/src/components/mempool/crawler.rs:75`, `:85`, `:171-184`), and a transaction fetched by ID is scored against the peer that served it (`zebrad/src/components/mempool/downloads.rs:462-488`). With enough peers banned, block downloads time out and the syncer makes no progress.

A ban drops the peer's connections and refuses its inbound ones (`zebra-network/src/peer_set/set.rs:785-790`, `peer_set/initialize.rs:878-883`), removes every address in its group from the address book, and refuses to re-add them while it lasts (`zebra-network/src/address_book.rs:441-445`, `:487-528`). Bans are held in memory (`address_book.rs:85`, `:169`), and the mempool starts disabled on each launch, so a restart clears the node's own bans and its mempool.

### Reverse direction: the behind node is banned by its peers

A behind node with an active mempool accepts a transaction that is valid at its own tip, including one that carries the branch ID of the older upgrade it is still in, and advertises it to all its peers (`mempool.rs:744-746`). An up-to-date `zebrad` peer fetches the transaction from the behind node, rejects it for its branch ID, and outside the activation window scores the behind node at 100 (`mempool.rs:96-153`). Anyone who controlled an unspent output at the behind node's height can build such a transaction; it never needs to be mined. Transactions that were already mined are not a route, because up-to-date peers skip a transaction that is in their best chain before fetching it (`downloads.rs:445`).

These bans are held by the peers, so restarting the behind node does not clear them. They expire after 24 hours.

One variant does not depend on the branch ID score. From NU6.3, a transaction with a negative Orchard value balance is rejected before its branch ID is checked (`zebra-consensus/src/transaction.rs:845`, `:849`), with a score of 100. A node behind NU6.3 that relays an Orchard-shielding transaction valid at its own tip is therefore banned by up-to-date peers for that error.

### Deliberate trigger

Sync batch sizes come from peers' replies to block-discovery requests, which the syncer sends to three peers per round (`sync.rs:91`). A party that answers all the requests in the rounds that matter, with replies that add fewer than 20 new hashes, makes `is_close_to_tip()` true on a node that is still syncing. The node then bans its honest peers itself, as above, and the peers that remain are the ones that do not relay transactions.

### Patches

Fixed in `zebrad` 7.2.0, except for the part listed below. Upgrade to 7.2.0 or later.

- A branch ID mismatch for an upgrade that activates above the node's tip no longer carries a peer score (#12487; [`zebrad/src/components/mempool.rs:136-141` at v7.2.0](https://github.com/ZcashFoundation/zebra/blob/v7.2.0/zebrad/src/components/mempool.rs#L136-L141)). Validation is unchanged: the transaction is still rejected. This closes the main defect on every network. A node that is below an activation no longer bans the peers that relay current transactions to it, whether it started behind or fell behind while running.
- On Mainnet, the mempool starts only when the best tip is at most 125 minutes old, as well as the sync batches being short (#12488; [`mempool.rs:97-117` at v7.2.0](https://github.com/ZcashFoundation/zebra/blob/v7.2.0/zebrad/src/components/mempool.rs#L97-L117)). A Mainnet node that starts far behind no longer runs its mempool, so it does not relay transactions built for an older upgrade. Test networks are unchanged.

Not fixed in 7.2.0:

- An up-to-date node still gives the maximum score to a transaction that carries the branch ID of an earlier upgrade, outside the 50-minute window. #12489, which removed that score, was closed without merging. The reverse direction therefore remains for a node whose mempool is already running when it falls behind an activation, and for nodes on test networks.
- The branch ID is still checked after the NU6.3 Orchard value balance rule, so the variant described under "Reverse direction" is unchanged for those same nodes.

### Workarounds

Upgrade to 7.2.0 or later. On an affected version, restart `zebrad`. This clears the node's own bans and its mempool, and the node resumes syncing. Repeat if the symptom returns before the node passes the most recent network upgrade height. Bans that other nodes hold against this node expire on their own after 24 hours.

### Credit

Found by the Zcash Foundation while diagnosing a stalled Mainnet node.

### References

- ZcashFoundation/zebra#12486, #12487, #12488, #12489
- Fix commits: [`99f60492`](https://github.com/ZcashFoundation/zebra/commit/99f6049274c6d242256f63bb5fd4863f8657e9f1) (#12487), [`d7ce3e37`](https://github.com/ZcashFoundation/zebra/commit/d7ce3e37e200d6695cd0b529c56b9825b8069fa6) (#12488)
- [Zebra 7.2.0 release](https://github.com/ZcashFoundation/zebra/releases/tag/v7.2.0)
- ZcashFoundation/zebra#11100, #11113, #4649
- CWE-754: https://cwe.mitre.org/data/definitions/754.html
- https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebrad/src/components/mempool.rs#L96-L125
- https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebrad/src/components/sync/status.rs#L90-L114
- https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebra-consensus/src/transaction/check.rs#L895-L915

## Proof of concept

No exploit was built.

Observed behavior, as recorded in #12486 (not reproduced during triage): on 2026-11-17 a `zebrad` 7.1.0 Mainnet node restored from an older state copy synced to height 3,543,291, 114 blocks below NU7, and stalled. In three hours it banned 391 peers, each for a transaction with an incorrect consensus branch ID, including up-to-date `zebrad` and Zakura nodes. A restart cleared the bans and the node crossed NU7 within a minute.

Regression tests in the merged pull requests cover each half: #12487 checks the score of an NU7 transaction verified at Mainnet height 3,543,292, and #12488 checks that short sync batches with an old tip leave the mempool disabled.

## Impact

Availability only. An affected node stops syncing and drops its honest peers until it is restarted, and can be banned by its up-to-date `zebrad` peers for 24 hours. On 7.2.0 and later, only the second effect remains, and only for the nodes listed under Patches.

Limits:

- Only nodes that are catching up below an already-activated network upgrade are exposed. A node at the network tip is not: the transactions its honest peers relay carry the branch ID it expects.
- Starting the mempool early on purpose requires control of the node's block-discovery replies over consecutive sync rounds. Once a node is behind with its mempool on, for whatever reason, the reverse direction needs only one peer and one transaction.
- No consensus rule is affected. The node rejects the transactions correctly; the defect is in attributing misbehavior to the peer.
- Nothing is written to disk. The node's own bans and its mempool clear on restart; bans held by other nodes do not.
- On 7.1.0 the whole exposed Mainnet band is below the final checkpoint (height 3,569,551), so the peers that remain cannot feed the node a different chain there.

