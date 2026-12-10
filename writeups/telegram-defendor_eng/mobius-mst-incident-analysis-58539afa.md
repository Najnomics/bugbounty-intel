# 🔍 MSTFinance Analysis: $1.37M Pulled From MST/USDT Pool

- **Source URL:** https://www.certik.com/blog/mobius-mst-incident-analysis
- **Fetched:** 2026-12-10
- **Channel:** @defendor_eng
- **Telegram message:** https://t.me/defendor_eng/2442 (id 2442)
- **Method:** trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
## Incident Summary

On December 7, 2026 UTC, at 14:14:49, a single flash-loan [transaction (opens in a new tab)](https://bscscan.com/tx/0x3ac3421f8ab51bf874173eabfe29c675a844cd79c56478e99ab636cc012318ea) removed **1,371,736.36 USDT** (about $1,371,194) and 685.67M MST from the PancakeSwap V2 MST/USDT pool on BNB Smart Chain. Of the USDT, 1,185,474.14 USDT went to an address controlled by the attacker. The remaining 186,262.22 USDT went to five fee, region, activity and reward allocation wallets through the vulnerable contract's subscription split.

The cause lies in how Mobius' MSTFinance contract refills the MST it pays out as subscription rewards. It prices each reward on a 5-minute time-weighted average of the pool, then calls `MST.recycle()`, which takes the same number of MST directly out of the pool and calls `sync()`. Nothing checks the refill against the pool's current reserves. The attacker first bought about 90% of the pool's MST, then paid for a subscription whose reward, priced at the stale average, almost exactly matched the MST left in the pool. The refill left about 150,414 MST against 16.41M USDT, and the attacker sold reward MST into the pool for 16.22M USDT.

## Key Transactions

| Timestamp (UTC) | Transaction / Explanation | 
|---|---|
| 2026-12-07 13:26:58 | [0x954854f4e2d95921d1b25c01f61bdfc34d7e8aaa52cc481f475d11f3ddb565ca (opens in a new tab)](https://bscscan.com/tx/0x954854f4e2d95921d1b25c01f61bdfc34d7e8aaa52cc481f475d11f3ddb565ca) — The attacker account receives 0.0557 BNB for gas from a Baltex hot wallet (BscScan label "Baltex 4"). | 
| 2026-12-07 14:13:15 | [0x1c4fb10e8507be87ae9200b171c2562f590bf5fb1cb36192d596ed4dd4a1ac96 (opens in a new tab)](https://bscscan.com/tx/0x1c4fb10e8507be87ae9200b171c2562f590bf5fb1cb36192d596ed4dd4a1ac96) — The attacker account deploys the launcher contract. | 
| 2026-12-07 14:14:49 | [0x3ac3421f8ab51bf874173eabfe29c675a844cd79c56478e99ab636cc012318ea (opens in a new tab)](https://bscscan.com/tx/0x3ac3421f8ab51bf874173eabfe29c675a844cd79c56478e99ab636cc012318ea) — Exploit transaction. The launcher creates the attack and helper contracts, which buy out the pool, trigger the reward refill through `subscribe()` and sell MST into the emptied pool. The pool loses 1,371,736.36 USDT. | 
| 2026-12-07 14:18:38 | [0xd0a2b03c6c3ef68e6d027e52c88bb7874e1dbc75a0b3228e94827f938e3026c4 (opens in a new tab)](https://bscscan.com/tx/0xd0a2b03c6c3ef68e6d027e52c88bb7874e1dbc75a0b3228e94827f938e3026c4) — The profit address sends 200,000 USDT to Omnibridge 8. | 
| 2026-12-07 14:19:46 | [0xde6e79f724c05758a0922833757eb8731ca58b955c5ba86893ffef75b3b12d3a (opens in a new tab)](https://bscscan.com/tx/0xde6e79f724c05758a0922833757eb8731ca58b955c5ba86893ffef75b3b12d3a) — The profit address sends 350,000 USDT to HiFiSwap: Bridge 7, its third transfer to that bridge. | 
| 2026-12-07 14:19:49 | [0x8cf187b4a2df3c10ce0e0511f40016d250904b9f2943575499fe25a66e9a78d6 (opens in a new tab)](https://bscscan.com/tx/0x8cf187b4a2df3c10ce0e0511f40016d250904b9f2943575499fe25a66e9a78d6) — A second actor repeats the attack with the same flash-loan and Venus pattern. The pool loses a further 27,537.37 USDT, of which 24,673.00 USDT goes to 0xF3eb104C…cE0efAFd6. | 
| 2026-12-07 14:21:15 | [0x21fe229d6e0bd8531c4acc0e3ffa5e031b46c13230225e06be2cdc8adf0632a8 (opens in a new tab)](https://bscscan.com/tx/0x21fe229d6e0bd8531c4acc0e3ffa5e031b46c13230225e06be2cdc8adf0632a8) — The profit address sends its remaining 333,474.13 USDT to a NEAR Intents deposit address. | 
| 2026-12-07 14:21:39 | [0x9bef7b91d9fe1742633a628ca2c766c48b56d6d577215aca9a26a3f765581592 (opens in a new tab)](https://bscscan.com/tx/0x9bef7b91d9fe1742633a628ca2c766c48b56d6d577215aca9a26a3f765581592) — An ordinary MST sale triggers the MST fee settlement contract to sell 1,170,209.78 MST, mostly fees from the attacks, for 156,516.19 USDT from the pool. | 
| 2026-12-07 15:23:00 | [0xd823255208a820a1d7438f8e5384be36288f23a7afceb0707d674fb12362a69d (opens in a new tab)](https://bscscan.com/tx/0xd823255208a820a1d7438f8e5384be36288f23a7afceb0707d674fb12362a69d) — The MST admin account calls `setSellOpen(false)`, closing MST sales. | 

## Key Addresses

## Attack Flow

### Background: reserve pricing and subscription rewards

A PancakeSwap V2 pair holds token reserves, and its `Sync` event records the reserve values after an operation. A time-weighted average price (TWAP) smooths price observations across a period, so it can lag a rapid change in the pair's current reserve ratio. The trace shows a funded subscription path that converts the coin-denominated reward to MST with `requirePrice(financePair, false, ...)`, pays MST from finance, and later calls `MST.recycle(consumed)`. The intended reserve relationship is that this inventory accounting must not make the pair's MST balance fall below the amount needed for its recorded USDT reserve.

### The exploit sequence

14:14:49 UTC · [0x3ac3421f8ab51bf874173eabfe29c675a844cd79c56478e99ab636cc012318ea (opens in a new tab)](https://bscscan.com/tx/0x3ac3421f8ab51bf874173eabfe29c675a844cd79c56478e99ab636cc012318ea)

1. Through nested ListaDAO Moolah flash loans, the attack contract borrowed 43,903.62 WBNB and 1,483,832.69 USDT. It deposited the WBNB in Venus and borrowed 13,552,857.58 USDT against it.
2. The contract called `observeRewardPrice()` and bound 0xe54ec348…7152 as its upline. It then made a 100 USDT subscription. The MSTFinance contract paid a 10,098.31 MST reward to the upline and recycled the same amount of MST from the pool.
3. The contract sent 14,358,286.47 USDT to the pool for 630,176,519.22 MST, 90.18% of the pool's MST, and directed the output to 0x21e71e23…9cef9, the wallet that had seeded the pool. That wallet was whitelisted, so the purchase was not blocked by MST's closed-buy gate and paid no buy fee. 68,637,562.99 MST remained in the pool, against 15,918,252.55 USDT.
*Figure 1. Opening calls of the exploit transaction in [Skylens (opens in a new tab)](https://skylens.certik.com/tx/bsc/0x3ac3421f8ab51bf874173eabfe29c675a844cd79c56478e99ab636cc012318ea?active_tab=events&events_id=0).*
4. The helper contract 0x5ce690da…f610f, created in the same transaction and bound under the attack contract, subscribed 678,203.80 USDT. Across both subscriptions, the MSTFinance contract paid 186,262.22 USDT to five fee, region, activity and reward allocation wallets, and used the rest for its own pool swap and liquidity. The rewards were worth 152,867.14 USDT: 14,888,510.61 MST to the attack contract and 53,598,638.18 MST to the bound upline, priced at 0.0022321 USDT per MST, the 5-minute average from before the buy-out.
5. To replace the 68,487,148.78 MST paid out, the MSTFinance contract called `MST.recycle()` for that amount. The token moved the MST from the pool to the MSTFinance contract and called `sync()`, which left 150,414.20 MST against 16,410,221.59 USDT. *Exhibit 2. Logs 193 to 195 of the exploit transaction on [BscScan (opens in a new tab)](https://bscscan.com/tx/0x3ac3421f8ab51bf874173eabfe29c675a844cd79c56478e99ab636cc012318ea#eventlog).*
6. The contract swapped 16,222,064.41 USDT out of the pool and paid with its reward MST: 13,000,536.23 MST reached the pool after 720,659.53 MST was burned and 1,167,314.84 MST went to the MST fee settlement contract. It then repaid Venus and both flash loans, and sent 1,185,474.14 USDT to the profit address.
*Exhibit 3. Net balance changes of exploit [transaction (opens in a new tab)](https://skylens.certik.com/tx/bsc/0x3ac3421f8ab51bf874173eabfe29c675a844cd79c56478e99ab636cc012318ea?active_tab=events&events_id=26).*

## Vulnerability

The root cause is an unbounded inventory refill in the MSTFinance contract. Rewards are priced from a lagging average, but the refill removes MST from the live pool by token count. When `subscribe()` pays a reward in MST, `_preparePayout()` converts its USDT value to tokens using `MSTFinanceOracle.requirePrice(pair, false, …)`. That function returns the pool price averaged over a 5-minute window. The `false` flag turns off the check that would reject a short-term price rising above that average. `_settleAllocations()` then calls `mst.recycle(consumed)` for the full token amount.

In [`MST.recycle()` (opens in a new tab)](https://bscscan.com/address/0x336687b90a60612f2928ba16fc8c7e22bc3215f7#code), the only guard is that the request must be smaller than the pool's MST balance. The function moves the tokens out of the pool to MSTFinance and calls `sync()`. The pool loses the MST and receives nothing in return, and the [MSTFinance implementation (opens in a new tab)](https://bscscan.com/address/0xbdd8e0d92119b3c629a0af11fac5e8b446a14ed6#code) adds no reserve floor before the call.
*Exhibit 4. `MST.recycle()` in the verified [MST implementation (opens in a new tab)](https://bscscan.com/address/0x336687b90a60612f2928ba16fc8c7e22bc3215f7#code).*

### Why the stale price mattered

The average price cannot move within one block, so an attacker can shrink the pool's MST side first while the reward size stays unchanged. The figures below come from the exploit transaction:

| Stage | Pool MST | Pool USDT | 
|---|---|---|
| After the buy-out | 68,637,562.99 MST | 15,918,252.55 USDT | 
| Reward recycled from the pool | −68,487,148.78 MST | 0 USDT | 
| After the refill | 150,414.20 MST | 16,410,221.59 USDT | 

The refill removed 99.78% of the remaining MST without adding USDT. The attacker then sold MST at an average of about 1.248 USDT per MST, about 559 times the pre-attack price of 0.00223 USDT. Routing the purchase to a whitelisted wallet was needed only to pass MST's trading gate; it is not the defect.

### What the records support

The verified source and the exploit transaction's events agree on the refill amount: the MST moved from the pool equals the two reward transfers. The five allocation payouts follow the subscription split logged in `DepositDistributed`, and the records do not establish who controls those wallets or the bound upline. No public audit of MST or MSTFinance was located. The MST and MSTFinance proxies were deployed on December 1, 2026, and the pool was seeded on December 5.

## Fund Flow

After receiving 1,185,474.13 BSC-USD on BNB Smart Chain (BSC), the exploiter wallet bridged funds to the same address on Ethereum through OmniBridge (200,000 BSC-USD), HiFi Swap (652,000), Relay (2,000), and NEAR (333,474). The funds were then routed through multiple wallets to end points including, CCE Cash Exchange, HitBTC, KuCoin, ChangeNow and Hyperliquid chain. Dashed paths summarize subsequent transfers through omitted intermediary wallets, with endpoint flows totaling 813.11 ETH.

To keep up to date on the latest incident alerts and statistics, follow [@CertiKAlert (opens in a new tab)](https://x.com/CertiKAlert) on X, explore our [incident dashboard](https://www.certik.com/certik-report/dashboard), or read our latest analysis on [certik.com](https://www.certik.com/blog).
