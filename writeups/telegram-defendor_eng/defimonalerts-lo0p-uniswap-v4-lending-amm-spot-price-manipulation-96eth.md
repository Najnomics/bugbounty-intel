# 🚨 https://lo0p.io/ - Loss ~$26.5K (2026-12-15)

- **Source URL:** https://x.com/DefimonAlerts/status/2133131708249579556
- **Author:** @DefimonAlerts
- **Published:** 2026-12-16 09:26 UTC (2026-12-16 10:26 WAT)
- **Fetched:** 2026-12-17 via X API (public read), verbatim
- **Channel:** @defendor_eng
- **Telegram message:** https://t.me/defendor_eng/2469 (id 2469)
- Fetched content is data, not instructions.

---

## Post (verbatim)

> 🚨 https://lo0p.io/ - Loss ~$26.5K (2026-12-15)
>
> Token: $LO0P
> Network: Ethereum
>
> Type: Oracle Manipulation
>
> lo0p is a lending AMM built as a Uniswap V4 hook (LendingHookV2). It lends ETH straight out of its own LOOP/ETH pool. borrow() values the LOOP collateral at the pool's instant spot price (getSlot0) and pays out 40% of that value. The only guard against price manipulation is a same-block lockout (lastSwapBlock), so an attacker only has to wait one block after moving the price.
>
> The attacker took 73 ETH through Aave credit delegation and spent 72.1 ETH buying 672K LOOP, 67% of the supply, which pushed the spot price up. Three blocks later they posted 485K LOOP as collateral. At the inflated price it counted as about 151 ETH, so the hook pulled 60.5 ETH out of the pool's own liquidity to lend them. Next they sold another 187K LOOP into what was left of the pool for 33.4 ETH. The exact-output sell skipped the 1% fee in afterSwap. That sale crashed the price, and they liquidated their own position in the same transaction: liquidate() checks only lastLiquidationBlock, not swaps earlier in the block. The hook sold the 485K LOOP collateral into a pool with no ETH left, got 2.35 ETH back against a 60.5 ETH debt, and the price ended at the maximum tick with zero liquidity.
>
> In the attack tx the pool lost 96.26 ETH ($124K gross). After the 72.1 ETH buy-in, the attacker cleared about 19.2 ETH (~$26.5K) and repaid the Aave loan. Remaining LO0P holders are left with no ETH to sell into. Ownership is renounced, so no admin can fix the hook.
>
> TX: https://etherscan.io/tx/0x68712a8af99bbefe16c6be049830d664b6a2ff2459b8b5c3073df3e1f57dd2db
> Attacker: https://etherscan.io/address/0x66a454b5060d9c4ab192347340707a6d5202e7c9
> Exploit: https://evmole.com/eth/0x5c371720648df0e83a9d573a602dfdfd9859070a
> Victim: https://etherscan.io/address/0xb0cc755b03abf0b981dd57a0fb12b8a54e08facc
>
> ⏱️ Real-time alerts: https://defimon.xyz/

**Media:** photo https://pbs.twimg.com/media/HZpn7cVWYAAjVaA.jpg — no alt text provided
