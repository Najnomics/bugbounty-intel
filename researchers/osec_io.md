# @osec_io — OtterSec

| | |
|---|---|
| X | [@osec_io](https://x.com/osec_io) |
| Focus | Blockchain clients, L1/L2 consensus, Solana/Move/EVM audits |
| Blog | https://osec.io/blog |

Verbatim posts: [`posts/osec_io/`](../posts/osec_io/) · Writeups: [`writeups/osec_io/`](../writeups/osec_io/)

## 2026-12-12 run additions

### Erigon Caplin withdrawals never verified → mint up to ~295B ETH per block
- **Bug:** Caplin (Erigon built-in CL, v3.0.0–v3.7.1) compared *expected vs expected* withdrawals; payload withdrawals unchecked and credited by the EL. **Class:** consensus validation bypass / unlimited mint. **Root cause:** `ProcessBlock()` passed recomputed withdrawals into `ProcessWithdrawals()`; regression from merging blinded-block path (#10492 → #10923). Fixed v3.8.0 (PR #24803). EF bounty: out of scope; Erigon has no bounty.
- **How found:** OtterSec internal AI-assisted harness reviewing each CL/EL client; PoC on Kurtosis devnet (patched proposer + unmodified observer).
- **Takeaways:** taint the *argument* reaching recompute-and-compare checks; audit refactors that merge header-only/blinded paths; negative tests must fail **at the check under test**.
- Verbatim: [`posts/osec_io/2026-12-11-2131408835508351378.md`](../posts/osec_io/2026-12-11-2131408835508351378.md) · Writeup: [`writeups/osec_io/printing-eth-erigon-caplin.md`](../writeups/osec_io/printing-eth-erigon-caplin.md)

## 2026-12-22 run additions

### Zcash Zebra — 6 consensus bugs ($975,000 in bug bounties)
- **Bug/class:** Multi-client L1 consensus splits & signature/sigop accounting bugs in Zcash's Rust node implementation (Zebra, patched by June 2026).
- **Six vulnerabilities:** (1) lossy hash-type conversion in transparent signature verification, (2) stale signature digests across the FFI boundary, (3) missing `SIGHASH_SINGLE` output validation, (4) `SIGHASH_SINGLE` follow-up in Zebra 4.4.0, (5) coinbase and P2SH sigop undercounting, and (6) P2SH sigop overcounting.
- **Takeaways:** Prioritize differential consensus testing across multi-client L1/L2 stacks (Zcash Zebra/zcashd, Ethereum Geth/Reth/Nethermind, Solana Agave/Firedancer) on sighash casts, FFI digest reuse, boundary indices, and sigop/gas accounting parity.
- Verbatim: [`posts/osec_io/2026-12-21-2135065241658818802.md`](../posts/osec_io/2026-12-21-2135065241658818802.md), [`2135065255407759595`](../posts/osec_io/2026-12-21-2135065255407759595.md) · Writeup: [`writeups/osec_io/zcash-consensus-bugs.md`](../writeups/osec_io/zcash-consensus-bugs.md) · Harness: [`harness/2026-12-22-zcash-zebra-consensus-smart2pay-mac-concat-cross-model-gates-auth-bypass.md`](../harness/2026-12-22-zcash-zebra-consensus-smart2pay-mac-concat-cross-model-gates-auth-bypass.md).
