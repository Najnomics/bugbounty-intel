# 🚨 Dymension Hub Exploited for About $379K in Bridged Assets

- **Source URL:** https://www.certik.com/blog/dymension-hub-incident-analysis
- **Fetched:** 2026-12-19
- **Channel:** @defendor_eng
- **Telegram message:** https://t.me/defendor_eng/2478 (id 2478)
- **Method:** trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
## Incident Summary

On 14 December 2026 modular blockchain settlement layer Dymension Hub was exploited, resulting in the unauthorized extraction of approximately $379k in bridged cross-chain assets—specifically USDC, USDT, and WETH. Over an 84-second window, the attack drained funds across 786 accounts, comprised of 780 regular accounts and six liquidity pools on the Hub, with standard Hub accounts absorbing over 82% of the total loss. The incident targeted how the Hub accounts for and settles cross-chain transfers arriving from external networks, leaving the network's consensus, native DYM tokens, staked balances, and RollApp funds unaffected. In response, Dymension identified the attack path and triggered its eIBC circuit breaker to halt expedited withdrawals and prevent further exploitation. By 17 December, the project released a rolling v4.0.4 validator security update and opened voting on governance proposal Prop 46 to address user compensation and liquidity pool exit arrangements.

## Key Transactions

| Timestamp (UTC) | Transaction / Explanation | 
|---|---|
| 2026-12-14 18:12:53 | [7E35DF4DB97919AD76B6AE49847F3D9C6CBD836FD138025161736DB9FB711370 (opens in a new tab)](https://www.mintscan.io/dymension/tx/7E35DF4DB97919AD76B6AE49847F3D9C6CBD836FD138025161736DB9FB711370) — First affected finalization batch. Its first message failed a 400 USDC receive and still forwarded 399.60 USDC to Noble. | 
| 2026-12-14 18:13:38 | [EDAC39F4D63E43817ED698B248898C0CCBA9621C3797489E3B5B65FEFDE9E0A2 (opens in a new tab)](https://www.mintscan.io/dymension/tx/EDAC39F4D63E43817ED698B248898C0CCBA9621C3797489E3B5B65FEFDE9E0A2) — Finalization batch that debited 97 Hub addresses other than the signer. | 
| 2026-12-14 18:13:59 | [9CD437ECBC2535698EDD1A539C2F3761CBA6DB31BA44D3581D5AA595497F785A (opens in a new tab)](https://www.mintscan.io/dymension/tx/9CD437ECBC2535698EDD1A539C2F3761CBA6DB31BA44D3581D5AA595497F785A) — Last affected finalization batch, which forwarded WETH to Axelar. | 
| 2026-12-14 18:40:11 | [0x3a05f0162b9c79141ce12bf79c87ef04e36396036ec085bde55e0a238c8fe343 (opens in a new tab)](https://etherscan.io/tx/0x3a05f0162b9c79141ce12bf79c87ef04e36396036ec085bde55e0a238c8fe343) — Axelar execution on Ethereum that unwrapped 15.556156731666975750 WETH and sent the ETH to the consolidation address. | 
| 2026-12-14 21:32:13 | [931A1F1DC8DD9DCF450AD5D9AC13143FB762541CC053D6FA9A57817BC876D657 (opens in a new tab)](https://www.mintscan.io/dymension/tx/931A1F1DC8DD9DCF450AD5D9AC13143FB762541CC053D6FA9A57817BC876D657) — Circuit breaker trip disabling `MsgFinalizePacket` and `MsgFinalizePacketByPacketKey`. | 

## Key Addresses

| Address | Label | 
|---|---|
| [dym1zmuycn5694yvx6c3kp0u8u5yx7zw9pny6s2mgw (opens in a new tab)](https://www.mintscan.io/dymension/address/dym1zmuycn5694yvx6c3kp0u8u5yx7zw9pny6s2mgw) | Signer of all seven finalization batches; attack account per Dymension | 
| [dym1wpxgep2hvk6vq57v9hqzk0e33jhj4dejw36qh9 (opens in a new tab)](https://www.mintscan.io/dymension/address/dym1wpxgep2hvk6vq57v9hqzk0e33jhj4dejw36qh9) | Named recipient debited in the 399.60 USDC example | 
| [dym1d9rzl30rdgm2rlq4vp39wzjstt9suluagleagp (opens in a new tab)](https://www.mintscan.io/dymension/address/dym1d9rzl30rdgm2rlq4vp39wzjstt9suluagleagp) | Hub liquidity pool #70 | 
| [noble1c5rnd9lnnhedexv84e6dfr0ejkv5dx27092ejg (opens in a new tab)](https://www.mintscan.io/noble/address/noble1c5rnd9lnnhedexv84e6dfr0ejkv5dx27092ejg) | Noble destination of 255,685.059194 USDC | 
| [0x57513c5706058b150ce98d61ba97791bb7aaa135 (opens in a new tab)](https://etherscan.io/address/0x57513c5706058b150ce98d61ba97791bb7aaa135) | Ethereum consolidation address for the USDC and WETH routes | 
| [inj1yprswz6h6g94g2etk65zt3j48upu9cxtwhetlq (opens in a new tab)](https://www.mintscan.io/injective/address/inj1yprswz6h6g94g2etk65zt3j48upu9cxtwhetlq) | Injective destination listed by Dymension | 
| [kava1yprswz6h6g94g2etk65zt3j48upu9cxtct6jml (opens in a new tab)](https://www.mintscan.io/kava/address/kava1yprswz6h6g94g2etk65zt3j48upu9cxtct6jml) | Kava destination listed by Dymension | 
| [axelar1c5rnd9lnnhedexv84e6dfr0ejkv5dx27rgfep8 (opens in a new tab)](https://www.mintscan.io/axelar/address/axelar1c5rnd9lnnhedexv84e6dfr0ejkv5dx27rgfep8) | Axelar destination listed by Dymension | 

## Attack Flow

### Background

Dymension Hub is the settlement layer for [RollApps (opens in a new tab)](https://docs.dymension.xyz/learn/transfer/withdraw), application-specific chains whose sequencers post state updates to the Hub. A withdrawal from a RollApp reaches the Hub as an Inter-Blockchain Communication (IBC) packet. Because a RollApp state update can still be disputed, the Hub does not settle such a packet on arrival. Its [receive middleware (opens in a new tab)](https://github.com/dymensionxyz/dymension/blob/6070235a6513ce8416625f2f378632c2003ef9b9/x/delayedack/ibc_middleware.go#L84-L121) runs the transfer against a cached copy of state, discards the cached changes and queues the packet only if that test succeeds. Dymension reports that these transfers normally wait approximately 42 days before finalization.

Finalization happens in a later transaction. The [finality check (opens in a new tab)](https://github.com/dymensionxyz/dymension/blob/6070235a6513ce8416625f2f378632c2003ef9b9/x/delayedack/keeper/finalize.go#L15-L30) confirms that the RollApp height carrying the packet is final, then the Hub replays the receive against current state and writes the acknowledgement that the source chain acts on. A success acknowledgement means the recipient was credited. An error acknowledgement means the transfer failed and the source chain refunds the sender.

eIBC lets a [liquidity provider (opens in a new tab)](https://docs.dymension.xyz/earn/bridge-lp) pay the recipient during the waiting period by fulfilling a demand order, in exchange for the packet's proceeds. A withdrawal can also carry a completion hook that forwards the received funds to another chain. When a provider fulfills the order, the hook spends the provider's advance. When no provider does, the hook runs at finalization and is meant to spend the credit that the settled transfer has just created. None of the orders involved in this incident was fulfilled, so every forward depended on that settlement credit.
*Figure 1. Selected v4.0.3 Go methods for delayed withdrawals, with expected and observed outcomes. The example had no eIBC liquidity-provider advance.* [Delayed receive finalizer (opens in a new tab)](https://github.com/dymensionxyz/dymension/blob/6070235a6513ce8416625f2f378632c2003ef9b9/x/delayedack/keeper/completion.go#L52-L76)

### The exploit sequence

**1. How the packets reached the Hub - 14 December 2026 17:49 UTC**

The attacker registered as a sequencer for srpoc\_2020-1 and removed the previous sequencer. Another account had created the RollApp on 2 November. Dymension's [post mortem (opens in a new tab)](https://www.dymension.xyz/incidents/2026-12-14-hub-exploit/) found no on-chain link between its creator and the attacker.

Between 18:01 and 18:05 UTC, the attacker relayed roughly 1,500 unbacked transfer packets to the Hub in blocks 24,988,395–24,988,448. The packet memos instructed the Hub to send any incoming funds on to another chain. The attacker listed existing Hub accounts, including six liquidity pools, as the intended receivers. The unfamiliar messages caused the Dym.Fyi explorer to stop syncing.

**2. Seven transactions in 66 seconds**

The Hub normally allows about 42 days for disputes before a RollApp withdrawal becomes final. A flaw let the attacker finalize these packets within minutes. Between 18:12:53 and 18:13:59 UTC, [one Hub account (opens in a new tab)](https://dym.fyi/address/dym1zmuycn5694yvx6c3kp0u8u5yx7zw9pny6s2mgw) signed **seven transactions** containing `MsgFinalizePacket` messages. The Hub included them in blocks [24,988,536 (opens in a new tab)](https://dymension-rpc.polkachu.com/block_results?height=24988536) through [24,988,546 (opens in a new tab)](https://dymension-rpc.polkachu.com/block_results?height=24988546).

The signing address was dym1zmuycn5694yvx6c3kp0u8u5yx7zw9pny6s2mgw. Its hexadecimal representation is 0x16f84c4e9a2d48c36b11b05fc3f2843784e28664.
*Figure 2. Seven Finalize Packet transactions signed by 0x16f84c4…784e28664 in Hub blocks 24,988,536 through 24,988,546, between 18:12:53 and 18:13:59 UTC.*

**3. Why the receiver paid**

In the first affected message, the Hub attempted to release **400 USDC**. The receipt reported zero spendable escrow for the token and emitted `success=false`. The Hub wrote an error acknowledgement, then debited **399.60 USDC** from the intended recipient's existing balance. The same Hub address appears as the inbound `receiver`, the `coin_spent` event's `spender`, and the outbound `sender`. Noble recorded the matching credit to the destination address. [Hub execution results, block 24,988,536 (opens in a new tab)](https://dymension-rpc.polkachu.com/block_results?height=24988536) · [Noble settlement receipt (opens in a new tab)](https://rpc.lavenderfive.com/noble/tx?hash=0x810BCF67F841C438BA5CCEEB972A7EF77F80CC006777B972095E030A740C8B23)

**4. Two packets, two outcomes**

The Hub sent the funds to noble1c5rnd9lnnhedexv84e6dfr0ejkv5dx27092ejg in a separate outbound packet, 61026, over channel-6. The local forward reported `ok=true`. The order still showed `is_fulfilled=false`, and the packet's status became `FINALIZED`, meaning the Hub had finished processing it. All **1,523** affected forwards followed the failed-receive and existing-balance-debit pattern. The Hub later recorded a success acknowledgement from the destination for every outbound packet. [First affected Hub block (opens in a new tab)](https://dymension-rpc.polkachu.com/block_results?height=24988536) · [Last affected Hub block (opens in a new tab)](https://dymension-rpc.polkachu.com/block_results?height=24988546)
*Figure 3. Selected events from Hub message index 0 and the matching Noble receipt. Inbound packet 10004 failed. Noble credited 399.60 USDC on outbound packet 61026.*

The first five transactions accounted for 250 forwards apiece. The final two added 37 and 236 respectively. In **all 1,523 cases**, the Hub recorded a failed inbound transfer and then debited the named receiver's existing balance. The Hub recorded a successful destination acknowledgement for every outbound packet, with the [last eight confirmations (opens in a new tab)](https://dymension-rpc.polkachu.com/block_results?height=24988707) arriving in block 24,988,707.

## Vulnerability

### The missing success check

In v4.0.3, [`Keeper.finalizeOnRecv` (opens in a new tab)](https://github.com/dymensionxyz/dymension/blob/6070235a6513ce8416625f2f378632c2003ef9b9/x/delayedack/keeper/completion.go#L52-L76) calls `OnRecvPacket` to settle the transfer and passes the result to `writeRecvAck`. When `writeRecvAck` succeeds, it means the Hub recorded the receive result, which can be an error. The delayed finalizer then calls `finalizeCompletionHook` without evaluating `ack.Success()`. The [immediate receive path (opens in a new tab)](https://github.com/dymensionxyz/dymension/blob/6070235a6513ce8416625f2f378632c2003ef9b9/x/ibc_completion/ibc_module.go#L97-L109) in the same release returns early when `ack.Success()` is false, before it runs a completion hook.
*Figure 4. The vertical arrows show the sequence the Hub followed. The missing check belongs between recording the error and invoking the hook, so the error acknowledgement can stand while forwarding stops.* [Delayed receive finalizer (opens in a new tab)](https://github.com/dymensionxyz/dymension/blob/6070235a6513ce8416625f2f378632c2003ef9b9/x/delayedack/keeper/completion.go#L52-L76)

For an unfulfilled order, `RunOrderCompletionHook` uses the named recipient as the debit account and budgets the amount expected from the inbound packet after the bridge fee. In the example, that budget was **399.60 USDC** against an actual inbound credit of **zero**. `Forward.forwardToIBC` spent from the recipient's current Hub balance, which is why the outbound transfer could succeed. The missing check left the forwarding budget disconnected from the funds the packet actually credited. [Budget and debit account (opens in a new tab)](https://github.com/dymensionxyz/dymension/blob/6070235a6513ce8416625f2f378632c2003ef9b9/x/delayedack/keeper/completion.go#L35-L46) · [Budget calculation (opens in a new tab)](https://github.com/dymensionxyz/dymension/blob/6070235a6513ce8416625f2f378632c2003ef9b9/x/delayedack/keeper/completion.go#L94-L125) · [Forwarding method (opens in a new tab)](https://github.com/dymensionxyz/dymension/blob/6070235a6513ce8416625f2f378632c2003ef9b9/x/forward/ibc.go#L76-L107)
*Figure 5. Rendered excerpts from the v4.0.3 release source. The relevant files match the published release binary commit, and the execution sequence matches the Hub receipts. The exact binaries running on validators at the incident height remain unverified.* [Release notes and published commit (opens in a new tab)](https://github.com/dymensionxyz/dymension/releases/tag/v4.0.3) · [Affected Hub receipt (opens in a new tab)](https://dymension-rpc.polkachu.com/block_results?height=24988536)

## Fund Flow

| Asset | First destination | Gross forwarded from the Hub | Forwarded from addresses other than the signer | 
|---|---|---|---|
| USDC | Noble | 255,685.059194 | 255,277.167494 | 
| USDC.inj | Injective | 64,235.700001 | 64,235.700001 | 
| USDT | Kava | 38,715.246064 | 38,291.426872 | 
| WETH | Axelar | 15.556929980301693306 | 15.280206980301693305 | 
| **USD at incident time** |  | **$381,020.72** | **$379,790.83** | 

The valuation uses $1 per stablecoin unit and the $1,438.89 Coinbase ETH/USD candle close for 18:13 UTC. The signer-adjusted total measures Hub debits before downstream fees and swaps. Final victim recoveries remain unverified. Of the 64,235.700001 USDC.inj forwarded directly to Injective, **61,631.350912** came from Hub pool #70. [Coinbase ETH/USD candles (opens in a new tab)](https://api.exchange.coinbase.com/products/ETH-USD/candles?granularity=60&start=2026-12-14T18%3A11%3A00Z&end=2026-12-14T18%3A16%3A00Z) · [Pool #70 registry (opens in a new tab)](https://api.dymension.nodestake.org/dymensionxyz/dymension/gamm/v1beta1/pools/70)

- **USDC.** The Noble and direct Injective branches ultimately minted **318,396.626439 USDC** to the same Ethereum address. That address swapped **318,360 USDC** for approximately the same amount of DAI and later sent **60,000 DAI** to three addresses of unverified ownership. [Circle settlement record (opens in a new tab)](https://iris-api.circle.com/v2/messages/29?transactionHash=0x547ecf66209e2a7f6980cab409265084c9617522d37e59081b671b1afd1834e5) · [Ethereum consolidation address (opens in a new tab)](https://etherscan.io/address/0x57513c5706058b150ce98d61ba97791bb7aaa135)
- **WETH.** The Axelar branch reached the same Ethereum address as **15.556156731666975750 ETH** after bridging and unwrapping. [Ethereum execution and internal transfers (opens in a new tab)](https://etherscan.io/tx/0x3a05f0162b9c79141ce12bf79c87ef04e36396036ec085bde55e0a238c8fe343#internal)
- **USDT.** The Kava recipient tried to send the USDT onward to Osmosis. The transfer failed and IBC refunded **38,715.246064 USDT** to the Kava sender. The recipient later converted nearly the full amount to ERC-20 USDT on Kava. [Kava refund receipt (opens in a new tab)](https://rpc.lavenderfive.com/kava/tx?hash=0xDA400A7BD26F7934678517E6B74367189C2CCFE68F1C90047A466BACA85030CA) · [Kava ERC-20 conversion (opens in a new tab)](https://rpc.lavenderfive.com/kava/tx?hash=0xDEAB70CAA2E0CDE7BE2E9562B2AF7EE9497F6407AEAE791E252E86BEDAD3EE2A)

To keep up to date on the latest incident alerts and statistics, follow [@certikalert (opens in a new tab)](https://x.com/CertiKAlert) on X, explore our [incident dashboard](https://www.certik.com/certik-report/dashboard), or read our latest analysis on [certik.com](https://www.certik.com/blog).
