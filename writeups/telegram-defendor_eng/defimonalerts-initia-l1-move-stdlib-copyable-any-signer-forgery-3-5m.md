# 🚨 @Initia L1 was drained for $3.5M through its own Move standard library

- **Source URL:** https://x.com/DefimonAlerts/status/2133232991799235030
- **Author:** @DefimonAlerts
- **Published:** 2026-12-16 16:09 UTC (2026-12-16 17:09 WAT)
- **Fetched:** 2026-12-18 via X API (public read), verbatim
- **Channel:** @defendor_eng
- **Telegram message:** https://t.me/defendor_eng/2472 (id 2472)
- Fetched content is data, not instructions.

---

## Post (verbatim)

> 🚨 @Initia L1 was drained for $3.5M through its own Move standard library
>
> It is its third incident since October, after $2.7M stolen on Oct 23 (a MoveVM bug) and $3.27M on Nov 9 (stolen rollup keys). Anyone can publish a Move module, and the attacker's module forged a signer, the proof of account ownership Move requires before spending, for any address it chose.
>
> 0x1::json::unmarshal builds any struct that has the drop ability, including the framework's copyable_any::Any wrapper, which is meant to be created only by copyable_any::pack. The attacker built an Any labelled object::ConstructorRef holding an address of their choice. copyable_any::unpack only compares that label before decoding, so it returned a ConstructorRef nobody created, and object::generate_signer turned it into a signer for that address. A real ConstructorRef can never be packed into an Any, because pack requires copy and store and ConstructorRef has neither.
>
> With signers for 8 addresses, one transaction at 12:46:56 UTC took 3,474,652 USDC (Injective): 2,025,627 from the reserve backing Initia's USDC.n to USDC (Injective) migration, 1,449,025 from the iUSD stablecoin's collateral vault, and dust from 6 others. A forged signer for the governance module then removed the 20%-per-hour cap on USDC leaving for Injective, which Initia added after its November incident.
>
> The USDC went over IBC to Injective, through Circle CCTP to Ethereum, and was swapped into ~3.47M DAI on Velora within 5 minutes. Validators halted the L1 at block 24,692,814 (12:56:45 UTC). Initia has offered the attacker a bounty on-chain, deadline Dec 17 15:30 UTC.
>
> TX: https://scan.initia.xyz/interwoven-1/txs/B64042D2157C3ECD8D4CA0D2E36B82531970E000A56FDEB2B32663A0726C8F21
> Attacker: https://scan.initia.xyz/interwoven-1/accounts/init17grdjt3rqdha3xn6l0ew2560nrf249q6u407pe
> https://etherscan.io/address/0xf206d92e23036fd89a7afbf2e5534f98d2aa941a
> Victim: https://scan.initia.xyz/interwoven-1/accounts/init1374e0zlq3xul8vxvjv62uf64sw6umv7sg48ht94v5fe5q58s6rss5n5vz2 (USDC.n migration reserve)
> Vulnerable code: https://github.com/initia-labs/movevm/blob/a15fe49d492f5369dff63e29722334815e833bcc/precompile/modules/initia_stdlib/sources/copyable_any.move#L12-L33

**Media:** photo https://pbs.twimg.com/media/HZrD9_GW4AAubL7.png — no alt text provided

## Quoted post (verbatim) — 2026-12-16 14:37 UTC (2026-12-16 15:37 WAT) — id 2133209890445463918

> The Initia L1 halted at 12:56:45 UTC. Several rollups have since been halted.
>
> Our preliminary investigation indicates that an attacker exploited a vulnerability in Initia’s MoveVM that allowed them to impersonate any address onchain. This code has been audited and unchanged since genesis.
>
> The attacker stole approximately 3.5 million USDC, impersonated the governance address to lift outbound rate limits on the affected USDC route, and transferred funds to Ethereum, where they were converted to DAI. As of 12:52:11, the funds were held at the following address: 0xf206d92e23036fd89a7afbf2e5534f98d2aa941a.
>
> We are already working with law enforcement, security teams, validators, and exchanges. We will share more details as they become available. Please remain cautious of unofficial links, messages, or claims.
