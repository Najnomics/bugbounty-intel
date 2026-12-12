# @ipwning

Gunhee (handle ipwning) — Zellic security researcher; Immunefi / Zcash Foundation bounty hunter; CTF player (0x4b52, formerly SuperDiceCode / Starbugs / CyKor). Added **2026-12-11** (promoted from watch-only) on evidence of multiple valid paid finds:
- Immunefi: **$150k first paid report** (Immunefi shoutout, recorded earlier in this repo) and a further "huge finding" that topped his Zcash payout (Immunefi, Oct 2026, details undisclosed).
- Zcash Foundation (Zebra): two confirmed advisories **GHSA-4m69-67m6-prqp** and **GHSA-gvjc-3w7c-92jx** (several others duplicates); $93,750 in bounties per Zellic.
- HackenProof recognition (Apr 2026 post).

Timeline backfilled 2026-12-11: 105 posts (2023-06 → 2026-11) in [`posts/ipwning/`](../posts/ipwning/).

## Findings

### Zebra sync-state poisoning (GHSA-4m69-67m6-prqp) — chain-halt class
- **Bug:** `non_finalized_block_write_sent_hashes` records a block hash before contextual validation and never removes it on failure. Same-header / different-body block (ZIP-244: mutate coinbase authorizing data → changes `auth_digest`, not `txid_v5`, so the header hash is unchanged) is rejected, but the canonical block is later dropped as a duplicate → node stalls at that height.
- **How found:** manual review of caching and error-path glue code around consensus; AI "played no role" (his note).
- **Takeaways:** for every cache/set keyed by hash, ask (a) is it written before validation, (b) is it rolled back on every failure path, (c) can two different byte strings share the key.
- **Files:** [post](../posts/ipwning/2026-05-29-2060298323337326667.md), [payout post](../posts/ipwning/2026-05-29-2060303009322836413.md), [Zellic blog](../writeups/ipwning/zellic-poisoned-sync-zcash-zebra-part1.md), [GHSA-4m69](../writeups/ipwning/zebra-ghsa-4m69-67m6-prqp.md), [GHSA-gvjc](../writeups/ipwning/zebra-ghsa-gvjc-3w7c-92jx.md), [ZCG disclosure initiative](../writeups/ipwning/zcg-security-vulnerability-disclosure-initiative.md), project copies in `projects/zcash/advisories/`.

### Zellic blog announcement / second finding
- [post](../posts/ipwning/2026-09-24-2103177927307534583.md), [post](../posts/ipwning/2026-10-05-2107124694050857216.md).


## 2026-12-12 run additions

- Backfill (timeline) 2026-12-12: +47 posts; timeline end reached (oldest 2019-04-04). DONE.
