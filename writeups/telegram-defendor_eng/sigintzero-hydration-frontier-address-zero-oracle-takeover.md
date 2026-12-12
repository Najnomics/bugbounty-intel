# sigintzero-hydration-frontier-address-zero-oracle-takeover

- **Source URL:** https://sigintzero.com/blog/hydration-2-23m-frontier-address-zero-oracle-takeover
- **Fetched:** 2026-12-12
- **Researcher:** telegram-defendor_eng
- **Method:** curl + trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---

## TL;DR

On December 3, 2026, about [1,421 ETH, roughly $2.23 million, left Hydration](https://www.cryptotimes.io/2026/12/03/hydration-exploit-fake-wormhole-price-feed-lets-hacker-drain-2-23m-in-eth/), the Polkadot DEX and lending protocol. [CertiK's thread](https://x.com/CertiKAlert/status/2128431111533645961) tied it to a Wormhole price message, sent from the attacker's own address on Base, that set the listed asset SPY to $2 billion. Wormhole was never broken. The receiver that accepts those messages is owned by `address(0)`, its ownership renounced, and a bug in Frontier, the Substrate EVM layer, let a keyless ed25519 account call contracts as `address(0)`. [Frontier's advisory GHSA-2w4h-mjq7-6gw7](https://github.com/polkadot-evm/frontier/security/advisories/GHSA-2w4h-mjq7-6gw7) rates it critical. We found the takeover on chain: at 03:08 UTC an extrinsic signed by the keyless account `0x00…0080`, with a signature whose scalar is zero, added the attacker's Base address as a trusted price emitter, nine minutes before the fake price landed. The fix had been [merged publicly in Frontier](https://github.com/polkadot-evm/frontier/pull/1931) eleven hours earlier, and the advisory went out twelve hours after the theft. Hydration has [upgraded its runtime](https://x.com/hydration_net/status/2128623752640352500) and repaid the malicious borrows from funds its withdrawal limiter held back. The ETH that got out went through Tornado Cash. Renouncing ownership only works if nobody can sign as `address(0)`.

## What Happened at Hydration?

Hydration runs a lending market that prices some assets through cross-chain feeds. One of them is SPY. A price for it arrives as a Wormhole message, gets verified, and is written into an on-chain oracle that the lending market reads.

At 08:01 UTC on December 3, Hydration [said it was responding to an active exploit](https://x.com/hydration_net/status/2128399160571306162): around 1,421 ETH (\~$2.23M) had left, the affected path was shut, the rest of the affected funds were frozen on-chain, and an on-chain bounty offer had gone to the attacker. Two hours later CertiK published the mechanics. The attacker [published the message from their own address on Base](https://x.com/CertiKAlert/status/2128431114427457858), and the receiver accepted it although it did not come from the usual emitter. With 0.01 SPY as collateral, the attacker ran 19 borrows across 17 assets in about 90 seconds.

At $2 billion a token, 0.01 SPY is $20 million of collateral. The last genuine SPY update the receiver logged before the attack carried a price of $738.96, so the forged one was about 2.7 million times higher (our division of the two values in the receiver's `PriceReceived` events).

That evening Hydration [named the root cause](https://x.com/hydration_net/status/2128623752640352500): "Frontier, the Substrate EVM compatibility layer." On December 4 it said it was [fully operational](https://x.com/hydration_net/status/2128924773296287792), with the apyUSD market paused pending bad-debt settlement and a whitehat having returned part of the funds. Hydration has not published a post-mortem.

## How Did a Fake Price Get Past Wormhole?

It didn't have to. Wormhole signs messages, and the receiving application decides which senders to trust. Each Hydration receiver keeps a table, `authorizedEmitters`, with one trusted address per source chain. [Hydration's `MessageReceiver` contract](https://raw.githubusercontent.com/galacticcouncil/whm/30aff11da3178874e443f13f23b4fe1efa85d4fd/contracts/src/MessageReceiver.sol) checks the guardian signatures, then rejects anything whose emitter is not in the table. Only `owner` can write to the table, through `setAuthorizedEmitter`.

We decoded the forged message from the receiver call that delivered it, [transaction `0xdd6a23b9…b777d` on Hydration's EVM](https://explorer.evm.hydration.cloud/tx/0xdd6a23b92939b64695a9f56f1d2a1f854cc853410bf94695278b95ba046b777d). It carries 13 guardian signatures from guardian set 7. Its source is Wormhole chain 30, which is Base [in Wormhole's chain registry](https://raw.githubusercontent.com/wormhole-foundation/wormhole/3b1f0d711e1eba260d36686f45bf005fc0673113/sdk/vaa/structs.go), and its emitter is `0x0da7a527940cddfd8c4e6abfe671f07d41769f21`, the same address CertiK named as the attacker. Its sequence number is 0, so it was the first Wormhole message that address ever sent. A genuine SPY update from the night before comes from chain 72, Robinhood Chain, at sequence 322.

So the guardians signed a real message from a real Base account, and the receiver accepted it because the attacker's address was already in the table.

Reading the receiver's `authorizedEmitters(30)` slot at historical blocks over Hydration's public EVM RPC, we found it empty through December 2. It became the attacker's address at block 17,710,854, timestamped 03:08:36 UTC on December 3. The forged price landed at block 17,711,061, at 03:17. The genuine Robinhood Chain emitter was never touched, so the real feed kept running beside the attacker's.

## Who Could Write to the Emitter Table?

Nobody, in theory. The receiver's `owner()` returns `address(0)`, and our read at a block from November 30 returns the same value, so the renounced state predates the attack. [Panda Security's write-up](https://dev.to/pandasecurity/a-forged-wormhole-message-priced-spy-at-2-billion-the-hydration-oracle-drain-nj5) quotes a Hydration team member saying the oracle path's ownership keys had been renounced to `0x0…000` as best practice, "but hacker found the way."

Renounced ownership assumes no transaction can ever have `msg.sender == address(0)`, because no one holds that key. On Ethereum that holds. On a Frontier chain, a native Substrate account can call the EVM through the `EVM.call` extrinsic and name an EVM `source` address, and the runtime decides whether that account may speak for that address.

Hydration made that decision with an adapter called `EnsureAddressTruncated`, wired in as both `CallOrigin` and `WithdrawOrigin` in [its runtime's EVM config](https://raw.githubusercontent.com/galacticcouncil/hydration-node/46c725663c93bb829bcc641a3a1e564880c0feb5/runtime/hydradx/src/evm/mod.rs). Before the fix, it accepted a signed account if the account equaled the EVM-derived account for the address, or if the account's first 20 bytes equaled the address. There was no exception for the zero address.

Hydration's own [probe script for the takeover](https://raw.githubusercontent.com/galacticcouncil/whm/5291d842130545a8a2a6728ff06240ab483d5803/chopsticks/probes/_probeOracle0xOriginFix.ts), committed on December 4, spells out the call: `EVM.call` with `source: 0x0`, target the SPY oracle, input `setAuthorizedEmitter(30, <emitter>)`, signed by the account `0x00…0080`. On the unpatched runtime, its comments say, the emitter changes.

The real call is on chain. Block 17,710,854 holds three extrinsics, and we pulled them from Hydration's public RPC. The third, [extrinsic 17710854-2](https://hydration.subscan.io/extrinsic/17710854-2) (hash `0x254c2617…5bf29e42`), is signed by the account `0x0000…0080`. It dispatches the EVM pallet's `call` with a source of 20 zero bytes, the SPY receiver as target, and input `setAuthorizedEmitter(30, 0x0da7a527…41769f21)`. Its ed25519 signature is `0x01` followed by 63 zero bytes. It has the probe's shape, with the same signer, source, target and function, and Hydration's EVM shows no Ethereum-format transaction from `address(0)` in that block.

## How Do You Sign Without a Private Key?

You pick a public key that cannot say no. An ed25519 public key is a point on a curve, and a few points have small order: multiply one by 8, the curve's cofactor, and you get the identity. [ZIP-215](https://zips.z.cash/zip-0215), the validation rule set that the `ed25519-zebra` library implements, accepts such keys.

The Frontier advisory lays out the consequence. `sp-core` verifies ed25519 through `ed25519-zebra`, which checks the cofactored equation `[8][s]B = [8]R + [8][k]A` and does not reject a small-order public key `A`. When `A` has small order, `[8][k]A` is the identity whatever the message. By our reading of that equation, a scalar `s` of zero and an `R` equal to the identity point satisfy it, and the identity point encodes as `0x01` followed by 31 zero bytes. The signature on the takeover extrinsic is exactly that, `R` = identity and `s` = 0. The advisory states the result plainly: "An ed25519 public key of small order can produce valid signatures without a private key."

On Substrate an ed25519 account ID is the public key itself. The reporter named `0x00…0080`, a 32-byte key that is zero except for its last byte. Its first 20 bytes are zero, which is `address(0)`. The advisory lists what that buys: `onlyOwner` on renounced contracts, `Ownable2Step.acceptOwnership()` with no transfer pending, UUPS upgrades, and the native balance of `address(0)`. Hydration's receiver is a UUPS proxy whose `_authorizeUpgrade` is also gated on `owner`, so the same caller could have replaced its code outright.

Two bugs had to line up: a signature check that accepts a keyless public key, and an origin check that lets 20 zero bytes speak for the zero address. [Hydration's fix commit](https://github.com/galacticcouncil/hydration-node/commit/6614452b1543d91851112f7aadb922be27c98eac) closes both: the adapter now rejects the zero address, and a new transaction check refuses senders whose key is one of the small-order encodings.

## The Attack, Step by Step

Times are UTC. Steps 5 and 6 are CertiK's; the rest are our reads of public chain data and repositories.

| # | When | What happened | Source | 
|---|---|---|---|
| 1 | Dec 2, 16:00 | Frontier merges PR #1931, "Tighten EVM address origin validation", adding a zero-address rejection and a test named `address_origin_checks_reject_zero_address` | Frontier PR #1931 | 
| 2 | Dec 3, 01:52 to 02:20 | The attacker's Ethereum address sends 0.002 and 0.02 ETH to Base over Across, and 0.03 WETH to Wormhole chain 73, Hydration, over Wormhole NTT | Etherscan, Wormhole registry | 
| 3 | 03:08:36 | Extrinsic 17710854-2, signed by `0x00…0080` with an all-zero-scalar signature, calls the SPY receiver as `address(0)`: `authorizedEmitters(30)` becomes the attacker's Base address | Hydration extrinsic and EVM state | 
| 4 | 03:17 | The attacker's address relays its own Base message, sequence 0, into the receiver: SPY = $2,000,000,000 | Hydration EVM tx `0xdd6a…777d` | 
| 5 | Next \~90 s | 0.01 SPY posted as collateral; 19 borrows across 17 assets | CertiK | 
| 6 | Following hours | 361 ETH and 1.35M apyUSD leave over Snowbridge; apyUSD swapped for \~1,085 ETH; 60 similar attempts fail | CertiK | 
| 7 | 04:14:00 | The genuine Robinhood Chain feed posts its routine update and SPY reads $738.96 again | Hydration EVM tx `0x9b73…b1e0` | 
| 8 | 04:45 to 12:59 | 1,421 ETH moves to a second wallet in six transfers, then 1,455.1 ETH goes into Tornado Cash in 25 deposits | Etherscan | 

Step 2's purpose is our inference: gas money for the chain that would publish the fake message, and WETH for Hydration, where the probe script pays EVM gas in WETH, about 70 minutes before the takeover.

The forged price stood for 56 minutes. Nothing in the receiver removed it; the real feed's next scheduled update did, on the same six-hour cadence as the 16:13 and 22:13 updates before it.

## Where Did the Money Go?

Hydration's own number is the one to quote: about 1,421 ETH, roughly $2.23 million. The other figures do not line up exactly, and nobody has published a full ledger. CertiK's components, 361 ETH plus about 1,085 ETH from the swapped apyUSD, come to about 1,446 ETH.

CertiK's thread, posted at 10:08 UTC, said 1,421 ETH "now sits unmoved in a second wallet." That was true when written and is no longer true. On Etherscan, the attacker's address, labelled [Hydration Exploiter 1](https://etherscan.io/address/0x0da7a527940cddfd8c4e6abfe671f07d41769f21), sent the second wallet 1, 100, 200, 500, 200 and 420 ETH between 04:45 and 04:48 UTC. Those six transfers sum to exactly 1,421 ETH, Hydration's figure. Another 34.4 ETH followed at 12:27, after a ParaSwap swap at 12:21 that came two hours after CertiK's thread, so its \~1,446 ETH could not include it. Then, from 12:36 to 12:59 UTC, [Hydration Exploiter 2](https://etherscan.io/address/0xde7DE3D4DF5537054a81A4933d7f6B4624A8Fb99) made 25 deposits to the Tornado Cash Router in 100, 10, 1 and 0.1 ETH lots, 1,455.1 ETH in total by our sum. The wallet now holds about 0.05 ETH.

CertiK reported a 160 ETH bounty offer; the attacker was in Tornado Cash within five hours of Hydration's announcement. Hydration has not published how much its Withdrawal Limiter held back, the size of the apyUSD bad debt, or how much the whitehat returned, so the net loss is unpublished.

## Why Was the Fix Public First?

Frontier fixed this in the open first. [The cybersixt timeline](https://cybersixt.com/originals/hydration-exploit-frontier-evm-flaw) puts the merge at 16:00 UTC on December 2 and the advisory at 15:03 UTC on December 3. The advisory credits Creditcoin with the report and has no CVE.

| Time (UTC) | Event | 
|---|---|
| Dec 2, 16:00 | Frontier PR #1931 merged | 
| Dec 3, 03:08 | Attacker's emitter written into the SPY receiver | 
| Dec 3, 11:12 | Hydration commits "reject zero EVM origins and small-order senders" | 
| Dec 3, 15:03 | Frontier advisory GHSA-2w4h-mjq7-6gw7 published | 
| Dec 3, 22:29 | Attacker's emitter removed from the receiver (our state read) | 
| Dec 3, 22:53 | Hydration announces the runtime upgrade | 

The PR title is bland, but the diff adds `!address.is_zero()` to three origin adapters and a test called `address_origin_checks_reject_zero_address`. Anyone who knows Solidity knows what `address(0)` owns.

We cannot prove the attacker read PR #1931. The order of events fits it: an unannounced fix, a takeover eleven hours later, the advisory twelve hours after that. Merging a security fix in public discloses it, whatever the PR title says.

Hydration's runtime also carried its own copy of `EnsureAddressTruncated` with the same 20-byte prefix comparison, so pulling the Frontier fix alone would not have patched the chain; its fix had to edit the local copy (forked infrastructure keeps the bug and misses the patch).

## Why This Matters Beyond Hydration

Our [Limit Break write-up](https://sigintzero.com/blog/limit-break-2-8m-forged-erc2771-sender) covered a contract that trusted a forged "original sender". Hydration asks the same question one layer down: who is `msg.sender`, and who decided? In Limit Break the contract's own parsing produced the forged sender. Here the receiver's check would hold on Ethereum, and the chain underneath produced the forged sender instead.

The audit habit this breaks is reading `address(0)` as a constant. A Solidity review of `MessageReceiver` would mark `owner = address(0)` as safe, and on Ethereum it is. On a chain where native accounts reach the EVM through a mapping, whether `address(0)` can act is a property of the runtime's origin rules, which the contract review never sees.

The receiver had nothing behind that one check. [`OracleReceiver`](https://raw.githubusercontent.com/galacticcouncil/whm/30aff11da3178874e443f13f23b4fe1efa85d4fd/contracts/src/oracles/OracleReceiver.sol) rejects stale messages and messages older than its `maxPriceAge` of 300 seconds. By our reading it has no bound on the price itself, so a jump of 2.7 million times passed the same checks as a normal update.

## What Could Monitoring Have Changed?

One signal came before any money moved, and it had nine minutes of runway.

1. **An owner-only setter executing on a contract whose owner is `address(0)`.** It fires at 03:08:36 UTC, block 17,710,854, nine minutes before the forged price. For a renounced contract it cannot be a false positive, because by design no such call can succeed. It could have reached the whole loss only if someone could act inside those nine minutes. The receiver has no pause function in its source. Hydration's lever was its own pause of "the relevant operations", which its 08:01 post says was in place by then; how fast that pause can be triggered is not public.
2. **An oracle update about 2.7 million times the previous value.** It fires at 03:17 with the price itself, and the 19 borrows followed within about 90 seconds. It arrives too late for the 19 borrows. The forged price stood for 56 minutes, and CertiK counts 60 further attempts that failed, so this rule could only have backed up controls that were already holding.
3. **One account opening 19 borrows across 17 assets in about 90 seconds.** It fires during the drain. Hydration's Withdrawal Limiter was already doing this job: Panda Security attributes the 60 failed attempts to it, and Hydration says the funds it held back repaid the borrows.

Rule 1 is the one worth building, as a page to a person who can pause: the emitter table of a renounced receiver should never change. It is a plain read of contract state on every block, and here it would have fired nine minutes before the price moved. What a responder could have done with those nine minutes depends on Hydration's pause path, which is not public.

## Would an Audit Have Caught It?

Yes, if the review covered the runtime's EVM origin rules and asked about the zero address. The advisory credits Creditcoin with reporting the bug. A contract audit of the oracle receiver would not have, because the receiver behaves correctly on Ethereum. The bug sat in Hydration's copy of a Frontier adapter and in how `sp-core` checks ed25519 keys. Our [L1 chain audits](https://sigintzero.com/services/l1-chain-audits) cover the execution environment of Substrate-based chains, the VM or runtime, alongside consensus and networking. It takes a reviewer who thinks to combine the zero address with small-order keys. Once someone asks "which signed accounts may speak for `address(0)`?", the answer is one test case away, and that is the question a runtime review exists to ask.

## Operator Takeaways

1. **Find every contract you consider ownerless.** On a Frontier chain, list contracts whose owner or pending owner is `address(0)` and that still expose owner-gated functions. Treat each as live until your runtime has the PR #1931 fix and rejects small-order keys.
2. **Prefer no setter over a renounced setter.** An emitter table written only at initialization, behind an implementation that cannot be upgraded, has no owner path for a forged `address(0)` to use. If the contract is a UUPS proxy gated on the same owner, removing the setter is not enough: the upgrade path is the setter.
3. **Bound what an oracle receiver will accept.** The receiver's freshness checks passed the forged update, because it was fresh. Add a deviation limit against the last good price, or a circuit breaker that holds an update for review above a set multiple.
4. **Read upstream security diffs the day they merge.** Check whether each fix reaches your own copies of the code before the advisory arrives.

## Frequently Asked Questions

### Was Wormhole hacked in the Hydration exploit?

No. The message carried 13 valid guardian signatures for a real message from the attacker's own Base address. Hydration's receiver accepted it because the attacker had first added that address as a trusted emitter, acting as `address(0)`, the receiver's owner.

### Are other Frontier chains at risk?

Not publicly known. The advisory recommends an emergency upgrade and names renounced-ownership contracts as the exposed design, but neither Frontier nor Hydration has said which other chains run the vulnerable adapter or whether any were attacked.

### Has the stolen ETH been recovered?

No, not the ETH that left. From 12:36 to 12:59 UTC on December 3, 1,455.1 ETH went into Tornado Cash. Hydration says its Withdrawal Limiter funds repaid the malicious borrows, a whitehat returned part of the funds, and the protocol can cover the shortfall if governance approves.
