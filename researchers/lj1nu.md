# @lj1nu

Immunefi whitehat. Added 10 December 2026 after a public $69k Immunefi payout and 5th place on the 90-day leaderboard.

## Findings / public research

### Immunefi $69k (details undisclosed)
- **Class:** smart-contract / DeFi (undisclosed)
- **Evidence:** Immunefi / X payout posts Dec 2026; 5th on 90-day leaderboard
- **Local files:** bounty-evidence posts under `posts/` for related Immunefi announcements; details remain undisclosed pending full public writeup


### Evidence posts
- Immunefi announcement: [`posts/immunefi/2026-12-09-2130615459070595116.md`](../posts/immunefi/2026-12-09-2130615459070595116.md) — $69k critical; 5th on 90-day leaderboard; 3 paid criticals / 6 paid reports.

## 2026-12-11 backfill (timeline, 130 posts back to 2023-10)

### AvalancheGo `eth_call` RPC DoS (Immunefi, out-of-scope, disclosure approved)
- **Bug:** heavy `eth_call` with 50M gas limit, repeated 1 req/s, killed a c5.2xlarge node in <2 min (excessive gas limit, inefficient logging, no rate limit). Avalanche ruled HTTP-API DoS out of scope.
- **Files:** [`posts/lj1nu/2024-06-18-1802931036999065902.md`](../posts/lj1nu/2024-06-18-1802931036999065902.md), [`writeups/lj1nu/avalanchego-rpc-dos-immunefi-report.md`](../writeups/lj1nu/avalanchego-rpc-dos-immunefi-report.md).
- **Takeaway:** check program OOS for "node HTTP API" before investing in RPC DoS.

### Virtuals Protocol AgentToken pair pre-creation DoS (paid after public disclosure)
- **Bug:** pre-create the AgentToken<>VIRTUAL pair in Uniswap V2 factory → Virtuals `_createPair` reverts, blocking launch. **Fix:** skip creation if pair exists. PoC on Tenderly.
- **Files:** [`posts/lj1nu/2025-01-03-1875021257210736870.md`](../posts/lj1nu/2025-01-03-1875021257210736870.md), [`posts/lj1nu/2025-01-06-1876267241001689432.md`](../posts/lj1nu/2025-01-06-1876267241001689432.md).
- **Harness:** any factory `createPair` without existence check = front-run DoS.

### CTF A&D: hide exploit from Tulip by padding >16MB (maxFlowItemSize) — [`posts/lj1nu/2025-11-17-1990405550257889342.md`](../posts/lj1nu/2025-11-17-1990405550257889342.md)


## 2026-12-12 run additions

- Backfill (timeline) 2026-12-12: +39 posts; timeline end reached (oldest 2022-10-17). DONE. Opera XSS→RCE writeup (Renwa) saved: `writeups/lj1nu/opera-8000-bug-bounty-xss-to-rce-opera-browser.md`.
