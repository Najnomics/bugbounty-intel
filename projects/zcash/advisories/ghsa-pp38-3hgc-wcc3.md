# GHSA-pp38-3hgc-wcc3: A peer that floods messages needing no reply can delay a node's other work

| Field | Value |
| --- | --- |
| Repo | ZcashFoundation/zebra |
| GHSA | GHSA-pp38-3hgc-wcc3 |
| CVE | none assigned |
| Severity | medium (CVSS 5.3) |
| CWE | CWE-834 |
| Published | 2026-12-10T16:41:22Z |
| Updated | 2026-12-10T16:41:22Z |
| Affected | zebrad <=7.1.0 (patched: 7.2.0) |
| Advisory URL | https://github.com/ZcashFoundation/zebra/security/advisories/GHSA-pp38-3hgc-wcc3 |

## Description (verbatim)

## Summary

A connected peer can slow a Zebra node by sending it a continuous stream of messages that need no reply, such as unsolicited `addr` messages. The task that handles the connection processed every message already in its read buffer without pausing, so it held one of the node's runtime threads for as long as the buffer had messages in it. Several such connections at once delay the node's other work, including RPC responses and messages from other peers. The peer needs no proof of work and no credentials.

The effect is a delay, not a halt, and it ends when the flood stops. Fixed in `zebrad` 7.2.0.

## Details

### Am I affected

You are affected if both of the following hold:

- You run `zebrad` 7.1.0 or earlier, or a build from the tags 7.2.0-beta.0 to 7.2.0-beta.3.
- Your node connects to untrusted peers (the default on Mainnet and Testnet).

Default configurations are affected. Nodes with fewer CPU cores are affected more.

### Root cause

Line references are pinned to v7.1.0.

1. **One task handles each peer connection in a loop.** `Connection::run` waits for the next peer message or the next request from Zebra, and checks peer messages first ([`zebra-network/src/peer/connection.rs:719`](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebra-network/src/peer/connection.rs#L719), [`:764-773`](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebra-network/src/peer/connection.rs#L764-L773)).

2. **Buffered messages are returned without waiting.** The framed reader decodes messages from an in-memory buffer. When that buffer already holds complete messages, the next one is returned at once, without polling the socket. Nothing in that step hands control back to the scheduler.

3. **Messages that need no reply are handled inline.** An unsolicited `addr` message updates the connection's address cache and is done ([`connection.rs:1354-1374`](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebra-network/src/peer/connection.rs#L1354-L1374)); each one also copies that cache, which holds up to 1,000 addresses ([`:425-463`](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebra-network/src/peer/connection.rs#L425-L463)). Unsolicited `reject`, `notfound` and `pong` messages are logged and dropped ([`:1314-1325`](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebra-network/src/peer/connection.rs#L1314-L1325)). None of these paths waits on anything.

4. **So the loop ran until the buffer was empty.** With steps 2 and 3 together, the task went round the loop once per buffered message and never yielded. The runtime thread it ran on could not run any other task in that time. The comment in the loop assumed that messages to other peers would continue to be processed concurrently ([`connection.rs:750-763`](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebra-network/src/peer/connection.rs#L750-L763)); that holds only while other runtime threads are free.

A peer keeps the buffer full by sending faster than the node processes. With as many flooding connections as the node has runtime threads, the node's other asynchronous work can wait behind them.

### Patches

Fixed in `zebrad` 7.2.0 (`zebra-network` 17.0.0). Upgrade to 7.2.0 or later.

Every pass through the connection loop now counts against the task's cooperative budget, so the task yields to the scheduler once the budget runs out, whatever the peer sends ([`connection.rs:774-784` at v7.2.0](https://github.com/ZcashFoundation/zebra/blob/v7.2.0/zebra-network/src/peer/connection.rs#L774-L784)).

### Workarounds

None at the configuration level. Upgrade to 7.2.0 or later.

### Credit

Reported by the OSS scanner (@oss-scanner), finding ANT-2026-474VNJX6, with measurements and a proposed fix.

### References

- [CWE-834: Excessive Iteration](https://cwe.mitre.org/data/definitions/834.html)
- Fix commit: [`f6569f87`](https://github.com/ZcashFoundation/zebra/commit/f6569f870624fc6a89c3a253eb9e7f5e7346d3b3)
- [Zebra 7.2.0 release](https://github.com/ZcashFoundation/zebra/releases/tag/v7.2.0)
- [`zebra-network/src/peer/connection.rs` at v7.1.0](https://github.com/ZcashFoundation/zebra/blob/v7.1.0/zebra-network/src/peer/connection.rs)

## Proof of concept

The reporter flooded a node with messages that need no reply and timed its RPC responses. On a release build of the released code, on a host with 2 CPUs over loopback, the longest RPC waits were about 0.4 to 1.5 seconds.

Zebra triage confirmed the code path in source at v7.1.0 and has not run the reproducer.

## Impact

While the flood lasts, the node answers RPC requests late and handles other peers' messages late. The measured delays on released code were under two seconds on a 2-CPU host. More cores reduce the effect, because each flooding connection holds one runtime thread at a time.

The node keeps running and keeps making progress. Nothing is written to disk, and the delays end when the flood stops or the peers disconnect. There is no crash, no consensus divergence, no state corruption, and no effect on funds.
