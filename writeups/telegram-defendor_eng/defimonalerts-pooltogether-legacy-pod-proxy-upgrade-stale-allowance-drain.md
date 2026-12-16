# 🚨 @PoolTogether_ - Loss ~$142.18K (2026-12-15)

- **Source URL:** https://x.com/DefimonAlerts/status/2132868677800231117
- **Author:** @DefimonAlerts
- **Published:** 2026-12-15 16:01 UTC (2026-12-15 17:01 WAT)
- **Fetched:** 2026-12-16 via X API (public read), verbatim
- **Channel:** @defendor_eng
- **Telegram message:** https://t.me/defendor_eng/2467 (id 2467)
- Fetched content is data, not instructions.

---

## Post (verbatim)

> 🚨 @PoolTogether_ - Loss ~$142.18K (2026-12-15)
>
> Token: $USDC
> Network: Ethereum
>
> Type: Private Key Compromise (malicious proxy upgrade → stale allowance drain)
>
> The admin key of PoolTogether's legacy "Pod" AdminUpgradeabilityProxy (deployed 2020) was used minutes before the attack to upgrade its implementation slot to the canonical Multicall3 contract (0xca11bd...76ca11). Because the call runs via delegatecall, Multicall3's aggregate() executes arbitrary batched calls from the proxy's own address/context — weaponizing years-old USDC allowances that dozens of users had left outstanding on this proxy from legitimate deposits. The attacker batched ~60 ERC20.transferFrom(victim, attacker_contract, allowance) calls pulling USDC from every address with a stale approval, then swapped the proceeds through Uniswap V3 pools into ~102.3 WETH, unwrapped it, and withdrew ~$142K ETH to their EOA.
>
> TX: https://etherscan.io/tx/0x93373cfa8ae9908176cb2509ccd481abd9601a6eb50a478ef332c3eda5778688
> Attacker: https://etherscan.io/address/0x1e7bd709fb53ef70f6b6f9c04b1bd2e77d0de29a
> Victim: https://etherscan.io/address/0x6f5587e191c8b222f634c78111f97c4851663ba4 (verified proxy; legacy PoolTogether Pod)
>
> ⏱️ Real-time alerts: https://defimon.xyz/
