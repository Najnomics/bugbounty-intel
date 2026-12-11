# GHSA-64rh-c68m-hq57: Many transactions with invalid Orchard or Ironwood proofs can overflow a verifier thread's stack and crash zebrad

| Field | Value |
| --- | --- |
| Repo | ZcashFoundation/zebra |
| GHSA | GHSA-64rh-c68m-hq57 |
| CVE | none assigned |
| Severity | high (CVSS 7.5) |
| CWE | CWE-674 |
| Published | 2026-12-10T16:26:54Z |
| Updated | 2026-12-10T16:26:54Z |
| Affected | zebrad < 7.2.0 (patched: 7.2.0) |
| Advisory URL | https://github.com/ZcashFoundation/zebra/security/advisories/GHSA-64rh-c68m-hq57 |

## Description (verbatim)

## Summary

A group of peers can crash a Zebra node by sending it many transactions whose Orchard or Ironwood proofs are invalid. Zebra verifies these proofs in batches. When a batch fails, Zebra verifies each proof in it again on its own, and it queued all of those single verifications on its shared thread pool at once, with no limit. A thread that is waiting inside one verification can start another queued verification on top of its own stack. With enough of them queued, they nest until the thread's stack overflows and the `zebrad` process aborts.

The transactions do not need valid proofs, and no proof of work is needed. The node restarts cleanly, and the peers can repeat the attack from new addresses.

Fixed in `zebrad` 7.2.0.

## Details

### Am I affected

You are affected if all of the following hold:

- You run `zebrad` 4.5.0 through 7.1.0, or a build from the tags 7.2.0-beta.0 to 7.2.0-beta.3.
- Your node's mempool is active, which is the normal state for a node near the chain tip.
- Your node accepts connections from untrusted peers (the default on Mainnet and Testnet).

Default configurations are affected. Whether a given node crashes also depends on its number of verification threads and on timing: see Proof of concept.

### Root cause

Line references are pinned to v7.1.0.

1. **The mempool verifies up to 500 transactions at once.** The mempool downloader runs up to 500 downloads and verifications at a time, and up to 5 for one peer address ([`zebrad/src/components/mempool/downloads.rs:111`](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebrad/src/components/mempool/downloads.rs#L111), [`:121`](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebrad/src/components/mempool/downloads.rs#L121)). So about 100 peer addresses can fill it.

2. **Each Orchard or Ironwood bundle becomes one item for the Halo2 verifier.** The transaction verifier sends the bundle to a verifier that batches items and has a single-item fallback ([`zebra-consensus/src/transaction.rs:1490-1505`](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebra-consensus/src/transaction.rs#L1490-L1505), [`zebra-consensus/src/primitives/halo2.rs:291-300`](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebra-consensus/src/primitives/halo2.rs#L291-L300)).

3. **A failed batch sends every item to the fallback.** A batch with one invalid proof fails as a whole. Each request in it then goes to the fallback service ([`tower-fallback/src/future.rs:97-117`](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/tower-fallback/src/future.rs#L97-L117)).

4. **The fallback had no limit.** The fallback service is always ready, and each call puts its own job on the Rayon thread pool straight away ([`halo2.rs:268-279`](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebra-consensus/src/primitives/halo2.rs#L268-L279), [`:538-548`](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebra-consensus/src/primitives/halo2.rs#L538-L548), [`zebra-consensus/src/primitives.rs:38-48`](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebra-consensus/src/primitives.rs#L38-L48)). With the mempool full of such transactions, hundreds of single verifications are queued together.

5. **Queued verifications nest on one stack.** Halo2 proof verification splits its work with Rayon joins (`halo2_proofs` 0.4.0). A Rayon thread that is waiting on a join runs other queued jobs on top of its current stack (`rayon-core` 1.13.0). Each queued single verification that it picks up this way adds a full verification's stack frames, and can itself wait and pick up another.

6. **The thread pool uses the default stack size.** Zebra builds the pool with a thread count and thread names only ([`zebrad/src/application.rs:450-452`](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebrad/src/application.rs#L450-L452)). The thread count defaults to the number of logical cores ([`zebrad/src/components/sync.rs:326-330`](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebrad/src/components/sync.rs#L326-L330)). When the nesting exceeds the stack, the thread overflows it and the process aborts. A stack overflow cannot be caught or recovered from.

A peer whose transaction fails proof verification gets the maximum misbehavior score and is banned ([`zebra-consensus/src/error.rs:420-465`](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebra-consensus/src/error.rs#L420-L465)). The ban comes after the verification has been queued, so it does not prevent the crash; it means each attempt needs a new set of addresses.

### Patches

Fixed in `zebrad` 7.2.0 (`zebra-consensus` 20.0.0). Upgrade to 7.2.0 or later.

Single-item fallback verifications are now limited to one per Rayon thread, with one shared limit for Orchard, Ironwood and Sapling proofs ([`zebra-consensus/src/primitives.rs:29-40` at v7.2.0](https://github.com/ZcashFoundation/zebra/blob/v7.2.0/zebra-consensus/src/primitives.rs#L29-L40)). A verification waits for a permit before its job is queued, and the job holds the permit until it finishes ([`halo2.rs:541-555` at v7.2.0](https://github.com/ZcashFoundation/zebra/blob/v7.2.0/zebra-consensus/src/primitives/halo2.rs#L541-L555), [`sapling.rs:248-249` at v7.2.0](https://github.com/ZcashFoundation/zebra/blob/v7.2.0/zebra-consensus/src/primitives/sapling.rs#L248-L249)). The pool can no longer hold enough of these jobs to nest deeply.

### Workarounds

None confirmed. Upgrade to 7.2.0 or later.

### Credit

Reported by the OSS scanner (@oss-scanner), finding ANT-2026-3ONHQZSA, with a reproducer.

### References

- [CWE-674: Uncontrolled Recursion](https://cwe.mitre.org/data/definitions/674.html)
- Fix commit: [`05dc38a9`](https://github.com/ZcashFoundation/zebra/commit/05dc38a9938f1911a2624420c001a9cc8a48362b)
- [Zebra 7.2.0 release](https://github.com/ZcashFoundation/zebra/releases/tag/v7.2.0)
- [`zebra-consensus/src/primitives/halo2.rs` at v7.1.0](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebra-consensus/src/primitives/halo2.rs)
- [`tower-fallback/src/future.rs` at v7.1.0](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/tower-fallback/src/future.rs)

## Proof of concept

The reporter supplied a reproducer that connects many peers to a Regtest node and sends transactions with invalid proofs. The node was built from `main` at commit `02c09bdc`, after 7.1.0 and before the fix, and ran on a host with 2 CPUs:

- A development build overflowed its stack in every run with 4 Rayon threads.
- A release build overflowed in 8 of 13 runs with 120 or more peers and 4 Rayon threads.
- A release build did not overflow in any run with 2 or with 8 Rayon threads.

Zebra triage confirmed the code path in source at v7.1.0 and has not run the reproducer.

## Impact

The `zebrad` process aborts. Until it is restarted, the node does not sync, relay, or answer RPC requests. Nothing is written to disk by the attack, and the node starts normally afterwards. The peers that sent the transactions are banned, so repeating the attack needs new addresses: about 100 or more for each attempt.

The crash is not certain on every node. In the reporter's runs it depended on the number of verification threads and on timing, and a release build with 2 or with 8 threads did not crash. Which thread counts are exposed on real hardware has not been established.

There is no consensus divergence, no state corruption, and no effect on funds. A node whose mempool is not active, for example during initial sync, does not verify relayed transactions and is not exposed through this path.
