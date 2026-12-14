# GHSA-p4r9-732h-pw8w: Pre-frame EIP-2930 access-list processing builds attacker-influenced Java hash collections, enabling a canonical-block HashDoS

| Field | Value |
| --- | --- |
| Repo | hyperledger/besu |
| GHSA | GHSA-p4r9-732h-pw8w |
| CVE | none assigned |
| Severity | medium |
| CWE | n/a |
| Published | 2026-12-14T00:04:15Z |
| Updated | 2026-12-14T00:04:15Z |
| Affected | org.hyperledger.besu:besu <= 26.11.1 (patched: 26.11.2) |
| Advisory URL | https://github.com/besu-eth/besu/security/advisories/GHSA-p4r9-732h-pw8w |

## Description (verbatim)

Before constructing a `MessageFrame`, `MainnetTransactionProcessor.processTransaction`
inserts every EIP-2930 access-list address into a `HashSet<Address>` and every
(address, storage key) pair into a `HashMultimap<Address, Bytes32>`. Tuweni's `Address`
and `Bytes32` hash via a grindable base-31 byte polynomial, so an attacker can choose
access-list entries that all collide to the same 32-bit hash. Because these key types are
not self-comparable in the form Java's hash-bin tree-ing recognizes, every insertion
degrades to a linear scan of the colliding bucket, making total insertion cost quadratic
in the number of chosen-collision entries.

A small number of ordinary, fee-paying type-3 transactions with large colliding access
lists — acceptable to an honest proposer's public blob pool and includable in one valid,
gas-capped block — measurably increased Besu's block-validation time (single-digit
seconds versus low hundreds of milliseconds for a matched control in the reporter's
environment), risking a missed timely-head deadline and, in one run, exceeding a
consensus client's Engine API timeout.

This is a sibling of the per-transaction warm-access/transient-storage HashDoS fixed
under GHSA-m2pj-j62h-7jwm: that fix addressed collections built during EVM execution
(`MessageFrame`/`TxValues`). This report concerns two additional collections built
earlier, before frame construction, from the same access-list decoding path, and is not
covered by that fix.

## Patches and references

Fixed in Besu 26.11.2.

- Patch commit on `main`: https://github.com/besu-eth/besu/commit/d89bec82ce09eacffb8acb163d8a34777cd056dc
- Release: https://github.com/besu-eth/besu/releases/tag/26.11.2
