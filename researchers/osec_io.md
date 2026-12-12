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
