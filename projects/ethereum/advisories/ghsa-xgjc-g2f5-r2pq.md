# GHSA-xgjc-g2f5-r2pq: Offline-computable hash collisions in EIP-1153 transient storage keys allow CPU-amplification denial of service

| Field | Value |
| --- | --- |
| Repo | hyperledger/besu |
| GHSA | GHSA-xgjc-g2f5-r2pq |
| CVE | none assigned |
| Severity | medium |
| CWE | CWE-328, CWE-407 |
| Published | 2026-12-14T00:00:11Z |
| Updated | 2026-12-14T00:00:11Z |
| Affected | org.hyperledger.besu:evm <= 26.11.1 (patched: 26.11.2) |
| Advisory URL | https://github.com/besu-eth/besu/security/advisories/GHSA-xgjc-g2f5-r2pq |

## Description (verbatim)

### Summary

The key used for EIP-1153 transient storage, `AddressStorageSlotKey`, has a `hashCode()`
that an attacker can collide **offline, deterministically, without knowing the
per-process random seeds**. A single transaction can fill transient storage with
such slots, after which every `TLOAD`/`TSTORE` searches a treeified HashMap bucket
instead of reaching a single entry, routed through `MessageFrame.getTransientStorageValue` /
`setTransientStorageValue`.

### Details

The current hash for `AddressStorageSlotKey` is:

```
h        = s0*A0 + s1*A1 + s2*A2 + s3*A3 + a0*A4 + a1*A5 + a2*A6   (mod 2^64)
hashCode = (int)(h >>> 32)
```

`s0..s3` are the slot's four little-endian 64-bit words, `a0..a2` the address's, and
`A0..A6` are seeds drawn from `SecureRandom` at class initialisation and forced odd
with `| 1L`.

Multiplication modulo `2^64` only carries upwards, so a change confined to the top
`k` bits of an input word can only reach the top `k` bits of `h`. Two consequences:

1. **Exact, seed-independent collisions.** Because every seed is odd,
   `2^63 * odd == 2^63 (mod 2^64)` — the seed is annihilated. Flipping the top bit
   of an *even* number of words therefore changes `h` by `2^63 + 2^63 == 0`, giving a
   bit-identical hash for every possible seed.

2. **Bulk confinement.** Slots that differ only in the top `k` bits of each of their
   four words freeze the low `64-k` bits of `h`, so `2^(4k)` distinct slots produce at
   most `2^k` distinct hash codes. Measured against the shipped class with unknown
   seeds: `k=5` gives **1,048,576 distinct slots collapsing onto 32 hash codes**.

HashMap derives its bucket from these, so the keys also occupy ~`2^k` buckets.

# CVSS scoring rationale
Remotely reachable by any transaction (AV:N, PR:N), deterministic with no special conditions (AC:L), no confidentiality or integrity impact and no consensus divergence — purely degraded availability (A:L), bounded by treeification.

### Proof of concept

No seed knowledge required. Build a slot, then flip the top bit of an even number of
its 64-bit words — i.e. XOR the 32-byte slot with any even-weight subset of:

```
0x0000000000000080000000000000008000000000000000800000000000000080
      ^byte 7         ^byte 15        ^byte 23        ^byte 31
```

Both slots hash identically. Verified against the shipped class across fresh JVMs:
**7/7 even-parity flips collide, 0/8 odd-parity flips collide**, every run.

For bulk collisions, enumerate slots whose four 64-bit words vary only in their top
5 bits (bytes 7, 15, 23 and 31 of the big-endian slot). The seeds are never consulted.

### Impact

Denial of service through CPU amplification. There is **no consensus impact** — no
state divergence, no incorrect results.

Measured with 200,000 entries against the shipped class:

| | fill | lookup | buckets | largest bin |
|---|---|---|---|---|
| benign slots | 53 ns | 18 ns | 166,342 | 6 |
| crafted slots | 481 ns | **254 ns** | **32** (all treeified) | **6,250** |

That is ~14x on `TLOAD` and ~9x on `TSTORE`. At a 45M gas limit (~166k entries at
~140 gas each) this is roughly **122 ms of map work against ~12 ms for the same gas
spent on ordinary slots — about +110 ms per block**. Transient storage is cleared per
transaction, so the effect does not accumulate across blocks.

### Patches and references

Fixed in Besu 26.11.2.

- Patch commit on `main`: https://github.com/besu-eth/besu/commit/80b3c274778ea0f2ae8c9f66d62c6b125b116478
- Release: https://github.com/besu-eth/besu/releases/tag/26.11.2
