# 🚨SlowMist TI Alert🚨 

- **Source URL:** https://x.com/SlowMist_Team/status/2133411401456853314
- **Author:** @SlowMist_Team
- **Published:** 2026-12-17 03:58 UTC (2026-12-17 04:58 WAT)
- **Fetched:** 2026-12-18 via X API (public read), verbatim
- **Channel:** @defendor_eng
- **Telegram message:** https://t.me/defendor_eng/2474 (id 2474)
- Fetched content is data, not instructions.

---

## Post (verbatim)

> 🚨SlowMist TI Alert🚨 
>
> 💸 CosmicSignatureGameV3 Loss: 12.39 ETH
>
> 🔍 Root Cause: bidWithEth(int256,string,uint256) → _extendMainPrizeTime() in CosmicSignatureGameV3 adds one increment to an already-expired mainPrizeTime without rebasing to block.timestamp (no post-bid check that mainPrizeTime > block.timestamp); a post-expiry bid leaves the deadline in the past, so the new last bidder immediately passes claimMainPrize() and receives the main prize. 
>
> 📌 Attacker: 0x194Ed91AF11A0884bcd0Ae8B66BF75572726F7fC 
> 📌 Victim: 0x6a714ae7b5b6ea520f6bca23d2e609c4fd5863f2 
> 📌 Vulnerable Contract: 0xc1b97e1b0bac86248653b18706dbc5c8898c5c06 
>
> Powered by https://slowmist.ai/
> Tx: https://arbiscan.io/tx/0x4316456f1cd6a3ec9cc52c7360f9d7641ef55f15debaf07774498da975529f28
