# pandasecurity-initia-movevm-address-impersonation-usdc-drain-2026-12-16

- **Source URL:** https://www.panda-security.xyz/blog/initia-movevm-address-impersonation-usdc-drain/
- **Fetched:** 2026-12-17
- **Researcher:** ma1fan
- **Method:** curl + trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---

Web3 Security  # Initia Exploit: MoveVM Impersonation Drains 3.47M USDC

PandaSecurity Team  •    #Web3 Security#Move#Bridge Security#Access Control#Smart Contract Audit

On **16 December 2026**, Initia halted its layer 1 at **12:56:45 UTC** after an attacker took about **3.5 million USDC** from the chain. Initia’s preliminary finding is that the attacker exploited “a vulnerability in Initia’s MoveVM that allowed them to impersonate any address onchain.” Acting as the governance address, the attacker lifted the outbound rate limits on the affected USDC route. The USDC then reached Ethereum, where it was swapped into DAI.

This is Initia’s third security incident since 23 October. The first, a MoveVM script-cache bug, was covered in our [analysis of the October Initia exploit](/blog/initia-movevm-script-cache-bridge-exploit/). The December bug is different: instead of creating balances that did not exist, it let a caller act as an address it did not control.

This defensive analysis uses Initia’s statement, public reporting and Ethereum data we checked ourselves. Initia has not published a technical post-mortem, so we separate confirmed facts from reported ones.

- **Date:** 16 December 2026. The Initia L1 halted at **12:56:45 UTC** at block **24,692,814**.
- **Victim:** Initia, a Cosmos SDK layer 1 that runs MoveVM and coordinates a network of rollups.
- **Loss:** about **3.5M USDC**. On Ethereum, **3,474,652.61 USDC** was minted to the attacker’s address at 12:48:35 UTC and swapped into **3,474,627.27 DAI**.
- **Root cause (Initia, preliminary):** a MoveVM vulnerability that let the attacker impersonate any on-chain address, including the governance address.
- **Reported mechanism (not yet confirmed by Initia):** a forged `ConstructorRef` built through the standard library’s JSON and `copyable_any` helpers, turned into a `signer` by `object::generate_signer`.
- **Status:** Initia said the affected code “has been audited and unchanged since genesis.” No restart time or compensation plan had been announced.

In Move, authority over an address is represented by a `signer`. Functions that act on behalf of an account normally take `&signer`, and the runtime creates one for the transaction sender. Code cannot simply make one for an arbitrary address.

Move’s object model adds one legitimate exception. When a module creates an object, it receives a `ConstructorRef`, and `object::generate_signer` turns that reference into a `signer` for the object’s address. That is safe only if a `ConstructorRef` can be obtained in one way: by actually creating the object.

On a chain, many privileged roles are just addresses: governance, module accounts, reserve vaults, bridge escrows. If code can produce a `signer` for any address, every “is the caller allowed?” check can be answered yes.

Initia’s statement says the vulnerability allowed the attacker to “impersonate any address onchain,” and that the attacker “impersonated the governance address to lift outbound rate limits on the affected USDC route.” The team has not named the vulnerable function, published a patch, or said which auditor reviewed the code.

Telem, an incident news site, published a more detailed account on 16 December. According to that report:

1. The attacker published a module, which Initia allows users to do.
2. The module used `0x1::json::unmarshal`, which builds a Move value of a requested type from JSON.
3. Through that path it produced a `copyable_any::Any` value whose stored type name pointed to `object::ConstructorRef` and whose data named an address of the attacker’s choice.
4. `copyable_any::unpack` checked only that type name, not how the `Any` had been created, and returned a `ConstructorRef` that no object creation had issued.
5. `object::generate_signer` turned that forged reference into a working `signer` for the chosen address.

We could not find a second independent source that describes this mechanism, and Initia has not confirmed it. Treat it as a reported explanation, not an established one.

Several properties of the public Initia Move standard library line up with that report, though they do not prove it:

- `object::ConstructorRef` is declared `has drop` only. It has neither `store` nor `copy`.
- `copyable_any::pack<T>` requires `T: drop + store + copy`. A genuine `ConstructorRef` therefore cannot be packed into a `copyable_any::Any` through the normal route.
- `copyable_any::unpack<T>` compares `T`’s type name with the name stored in the `Any`, then rebuilds `T` from the stored bytes with `from_bytes`. It does not check where the `Any` came from.
- The `from_bcs` module carries a warning that a generic conversion from bytes “is not safe” because it “can violate implicit struct invariants.”
- `object::generate_signer` takes any `&ConstructorRef` and calls `account::create_signer` on the address inside it, with no further validation.
- `json::unmarshal<T>` requires only `T: drop`. A comment notes that “Enum unmarshaling is intentionally unsupported for security reasons,” and a test, `test_json_module_permission`, expects unmarshalling a `ConstructorRef` directly to fail.

The sketch below is a **simplified illustration** of the reported pattern, not the attacker’s code:

```
// Simplified illustration of the reported pattern (not exploit code)
// object.move
struct ConstructorRef has drop { self: address, can_delete: bool, ... }
public fun generate_signer(ref: &ConstructorRef): signer {
    account::create_signer(ref.self) // trusts that ref came from object creation
}
// copyable_any.move
struct Any has drop, store, copy { type_name: String, data: vector<u8> }
public fun pack<T: drop + store + copy>(x: T): Any { ... } // ConstructorRef lacks store + copy
public fun unpack<T>(x: Any): T {
    assert!(type_info::type_name<T>() == x.type_name, ETYPE_MISMATCH); // checks the label only
    from_bytes<T>(x.data)
}
// Reported path: build an Any whose label says ConstructorRef and whose
// bytes name the target address, unpack it, then ask for a signer.
```
The general lesson does not depend on the exact path: if a type is meant to be unforgeable, every way of producing it, including deserialization and generic wrappers, has to respect that.

The Ethereum-side times come from Blockscout and our own reads of the chain. Other times come from the reports cited.

- **11:52–12:45** — Several small CCTP transfers, mostly around 13–14 USDC, reach the same address, apparently tests of the route.
- **12:46:56** — According to Telem, a single transaction on Initia extracted the USDC.
- **12:48:35** — **3,474,652.61 USDC** is minted to `0xf206…941a` on Ethereum through Circle’s CCTP `MessageTransmitterV2`. We decoded the CCTP message: its source domain is **29**, which Circle assigns to **Injective**, and its destination domain is 0 (Ethereum).
- **12:50:35–12:52:11** — Four swaps (1,000,000; 1,000,000; 1,000,000; and 474,666.33 USDC) convert the USDC into **3,474,627.27 DAI** in total.
- **12:56:45** — Initia L1 halts at block 24,692,814, after the funds had already arrived and been swapped.
- **14:37** — Initia publishes its statement on X.
- **15:36:11** — An on-chain message reaches the attacker’s address asking to discuss returning funds, with a reply deadline of 15:30 UTC on 17 December.

When we checked on 16 December at about 23:10 UTC, the address still held **3,474,627.27 DAI** and no USDC.

Telem reports that the USDC came from eight addresses on Initia: about **2,025,627 USDC** from a reserve tied to a USDC migration, about **1,449,025 USDC** from the collateral vault backing iUSD, and smaller amounts from six others. It also says the forged governance signer raised a **20%-per-hour** cap on USDC outflows to Injective. These details come from one source, and Initia has not published a breakdown.

The route is better supported: Telem and Coindaro describe USDC moving over IBC to Injective and then through CCTP to Ethereum, and the CCTP message we decoded confirms the Injective source domain.

Rate limits assume that whoever can change them is trusted. When the attacker can act as governance, the limit stops being a limit.

USDC is issued by Circle, which can freeze balances at an address. DAI has no issuer with that power. The swaps finished by 12:52:11 UTC, before Initia halted, so by the time the public statement appeared the stolen value was in a form that cannot be frozen at the token level.

- **23 October:** a MoveVM script-cache bug let the attacker create unbacked token balances. About **$2.7M** was bridged out, according to Initia’s post-mortem.
- **9–10 November:** compromised infrastructure led to stolen rollup signing keys and forged transfers from escrow accounts, worth about **$3.27M**, according to Initia’s infrastructure post-mortem.
- **16 December:** a MoveVM flaw that allowed impersonating any address, about **3.5M USDC**.

Initia published post-mortems for the first two incidents on 15 December, less than a day before the third attack. Other failures of privileged identity on this blog, such as the [Ankr bridge forged receipts exploit](/blog/ankr-bridge-forged-receipts-signer-exploit/), share the same thread: authority is only as trustworthy as the mechanism that proves who is calling.

1. **Treat deserialization as a capability boundary.** Any function that rebuilds a struct from bytes or JSON can bypass the constructors that enforce invariants. Restrict which types it may produce, especially types that represent authority.
2. **Make capability types impossible to construct outside their module.** Check every generic helper, wrapper such as `Any`, and reflection feature that could return a value of that type.
3. **Review privileged addresses as a group.** List governance, module accounts, vaults and escrow addresses, and ask what happens if code can obtain a `signer` for each.
4. **Do not rely on rate limits alone.** Limits that governance can lift do not stop an attacker who can act as governance.

- **Audit the standard library and native functions, not just application modules.** Bugs in deserialization or object helpers affect every contract on the chain.
- **Test for forged capabilities** by trying to build `signer` or reference types through serialization, JSON and generic containers.
- **Re-scope after an incident** and review neighbouring features for the same class of mistake.

Our [smart contract security checklist](/blog/smart-contract-security-checklist/) covers access control checks that apply to privileged roles on any chain.

- Attacker address on Ethereum: [`0xf206d92e23036fd89a7afbf2e5534f98d2aa941a`](https://etherscan.io/address/0xf206d92e23036fd89a7afbf2e5534f98d2aa941a)
- CCTP mint of 3,474,652.61 USDC: [`0x17b31d96eb362de0db0c39adc5ee1bd549ffe014a1789f89888ca2a55c915cb6`](https://etherscan.io/tx/0x17b31d96eb362de0db0c39adc5ee1bd549ffe014a1789f89888ca2a55c915cb6)
- First swap to DAI: [`0x3c7563ec5662bf99bcf8feb5cea855dd393cc04f6fd8e72d8d9e4edd6ce6dd36`](https://etherscan.io/tx/0x3c7563ec5662bf99bcf8feb5cea855dd393cc04f6fd8e72d8d9e4edd6ce6dd36)
- Last swap to DAI: [`0x6d704239a35997b78782ecc382e4407e9451f50c8e307d32b8a8d6b43f58f77b`](https://etherscan.io/tx/0x6d704239a35997b78782ecc382e4407e9451f50c8e307d32b8a8d6b43f58f77b)
- CCTP MessageTransmitterV2 on Ethereum: `0x81D40F21F12A8F0E3252Bccb954D722d4c464B64`

Initia has not published the exploit transactions on its own chain.

- [Initia’s statement on X, 16 December 2026](https://x.com/initia), as quoted by The Block: halt time, preliminary root cause, amount and attacker address
- [The Block: Initia hit with $3.5 million exploit](https://www.theblock.co/news/ecosystems/2026-12-16-initia-hit-with-3-5-million-exploit-third-attack-in-less-two-months-455821): statement, earlier incidents
- [CoinLab: Initia third hack explained](https://coinlab.info/en/articles/initia-third-exploit-explained/): timeline and DAI balance
- [MaxBit: Initia halts layer-1 after $3.5 million USDC exploit](https://maxbit.cc/news/initia-halts-layer1-usdc-movevm-exploit): Ethereum arrival and swap times, exchange pauses
- [Coindaro: Initia halts its chain after a third exploit](https://www.coindaro.com/initia-exploit-third-attack-movevm-usdc/): address history, swaps through Velora, route
- [Telem: Initia L1 drained of $3.5M in third exploit since October](https://telem.news/security/initia-l1-drained-3-5m-forged-signer-exploit-move-c75b62cf): reported mechanism and breakdown of drained addresses
- [Initia Move standard library source](https://github.com/initia-labs/movevm/tree/main/precompile/modules/initia_stdlib/sources): `object.move`, `copyable_any.move`, `json.move`, `from_bcs.move`
- [Initia post-mortems for the October and November incidents](https://github.com/initia-labs/audits): earlier losses and causes
- [Circle: supported chains and domains](https://developers.circle.com/cctp/concepts/supported-chains-and-domains): CCTP domain 29 is Injective
- On-chain data from Ethereum Blockscout and a public Ethereum RPC, checked 16 December 2026

If the reported mechanism is right, the December attack needed no stolen key, only a way to manufacture the proof of identity that Move code relies on. When that proof can be forged, every permission check built on it fails at once, including the governance controls meant to slow an attacker down.

If you build on Move or maintain chain-level libraries, [contact Panda Security](/contact/) for a review of how your code creates and trusts signers and capabilities, or see our [audit pricing](/pricing/).

-   [Web3 Security](/blog/pooltogether-pod-eip-7702-stale-approval-drain/)  ### PoolTogether Pod Exploit: EIP-7702 Delegation Drains $165K How an EIP-7702 delegation of PoolTogether's old deployer let attackers upgrade its 2020 Pods and drain about $165K through stale USDC and DAI approvals.
-   [Web3 Security](/blog/ledger-nonce-bias-lattice-private-key-recovery/)  ### Six Bits Was Enough: How a Nonce Bias Turned Public Signatures Into Ledger Private Keys On 15 December 2026, SlowMist disclosed that older Ledger Bitcoin apps (\<2.6.0) and the Ledger Secure SDK generated Schnorr nonces with a 6-bit deterministic bias. Combined with BIP-340's even-Y normalization, \~52-60 signatures from one address let an attacker recover the private key via a lattice attack — using only public on-chain data. Cobo/Unlost white-hats rescued \~$40M before scavengers could.
-   [Web3 Security](/blog/hylo-dual-rate-stale-price-flash-loan-drain/)  ### The Audit Said 'Low Risk': How a 13% Rate Gap Cost Hylo $5.19M in 12 Seconds On 12 December 2026, an attacker exploited a structural gap between Hylo's live hyloSOL exchange rate and its epoch-refreshed stored rate on Solana — inflating the live rate \~13% with a 25,000 SOL 'gift', then running 11 flash-loan transactions in 12 seconds to burn 9.86M hyUSD and net $5.19M. A July audit had flagged the exact flaw; Hylo acknowledged it and did not fix it, citing 'low intra-epoch value differentials'.
-   [Web3 Security](/blog/primal-web-dom-xss-nostr-wallet-drain/)  ### A Zero-Sat Note Emptied Wallets: The Primal Web DOM XSS That Turned Nostr Into a Worm On 10 December 2026, a community GitHub issue (PrimalHQ/primal-web-app #253) documented a DOM-based XSS in the Primal Web client for Nostr: a 0-sat Lightning zap whose description carried JavaScript, fetched and eval'd a remote payload, read the primalSec localStorage session key, and exfiltrated it to a webhook.site endpoint — enabling wallet drains, payment redirection, and posting as the victim.
