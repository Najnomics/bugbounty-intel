# @0xriptide

Compiled 11 Nov 2026 (WAT). Full verbatim post text lives under [`posts/0xriptide/`](../posts/0xriptide/); full writeups under [`writeups/0xriptide/`](../writeups/0xriptide/).

| Field | Value |
| --- | --- |
| X | [@0xriptide](https://x.com/0xriptide) (user id 368910082, joined 2011-09-06) |
| Name (profile) | riptide |
| Followers (11 Nov 2026) | 9967 |
| Bio (verbatim) | CEO & co-founder @therealgregoai / host of @bountyhunt3rz podcast / top ranked whitehat on @immunefi https://t.co/vWgt74l17W |
| Specialty | Web3 (also web via AI tooling) |
| Platforms | Immunefi (bio: top-ranked whitehat); host of Bountyhunt3rz podcast |
| Evidence of valid finds | Writeups saved: "Hackers in Arbitrum's Inbox" and Balancer Merkle Orchard (Immunefi-paid). |

## Key findings and analysis

### First non-Web3 disclosure found with Grego AI

- Post: https://x.com/0xriptide/status/2112664130129650011 — verbatim: [`posts/0xriptide/2026-10-20-2112664130129650011.md`](../posts/0xriptide/2026-10-20-2112664130129650011.md)
- **Bug class:** AI-assisted hunting
- **Root cause:** See linked disclosure in post.
- **How it was found:** Custom AI hunting platform.
- **Takeaways:** —

## All captured posts (verbatim files)

- 2026-10-08 — A note to those building on chain in 2026: — [`posts/0xriptide/2026-10-08-2107985669410947229.md`](../posts/0xriptide/2026-10-08-2107985669410947229.md) · https://x.com/0xriptide/status/2107985669410947229
- 2026-10-20 — We recently started hunting bugs outside of Web3 using @therealgregoAI with impressive results — [`posts/0xriptide/2026-10-20-2112664130129650011.md`](../posts/0xriptide/2026-10-20-2112664130129650011.md) · https://x.com/0xriptide/status/2112664130129650011
- 2026-09-07 — Shocked seeing incentives misaligned yet again — [`posts/0xriptide/2026-09-07-2096856632156196995.md`](../posts/0xriptide/2026-09-07-2096856632156196995.md) · https://x.com/0xriptide/status/2096856632156196995
- 2026-11-10 — We are not here to waste your time or give your team additional work — [`posts/0xriptide/2026-11-10-2120079518723371488.md`](../posts/0xriptide/2026-11-10-2120079518723371488.md) · https://x.com/0xriptide/status/2120079518723371488
- 2026-09-07 — The illusion of invulnerability in crypto: — [`posts/0xriptide/2026-09-07-2096928504168263902.md`](../posts/0xriptide/2026-09-07-2096928504168263902.md) · https://x.com/0xriptide/status/2096928504168263902

## Writeups saved (full text)

- [`writeups/0xriptide/balancers-bountiful-merkle-orchard-mirror.md`](../writeups/0xriptide/balancers-bountiful-merkle-orchard-mirror.md)
- [`writeups/0xriptide/hackers-in-arbitrums-inbox.md`](../writeups/0xriptide/hackers-in-arbitrums-inbox.md)

## Key findings (mined into harness)

_Auto-maintained from `harness/findings.jsonl`. 5 finding(s). Full verbatim posts under `posts/0xriptide/`._

- **First non-Web3 disclosure found with Grego AI** (`AI-assisted hunting`)
  - post: https://x.com/0xriptide/status/2112664130129650011
  - local: `posts/0xriptide/2026-10-20-2112664130129650011.md`, `writeups/0xriptide/balancers-bountiful-merkle-orchard-mirror.md`, `writeups/0xriptide/hackers-in-arbitrums-inbox.md`
- **Deri Protocol: force-liquidate healthy position and steal trader PnL (Critical)** (`smart-contract`)
  - post: https://x.com/0xriptide/status/1768977570203136280
  - local: `posts/0xriptide/ARCHIVE.md`, `data/x_posts.jsonl`
- **Arbitrum Nitro — steal all incoming ETH deposits on L1→L2 bridge (Critical)** (`cross-chain-bridge`)
  - post: https://x.com/0xriptide/status/1572051111246467074
  - local: `posts/0xriptide/ARCHIVE.md`, `data/x_posts.jsonl`
- **balancers-bountiful-merkle-orchard-mirror** (`web`)
  - post: https://mirror.xyz/0x2719F6Dfb85086F87319079cC2f7EeFD0e40994D/NWDf5uW1Ve7-TrcPKwmM86xp8ploMSCRGC58A-NSoFY
  - local: `writeups/0xriptide/balancers-bountiful-merkle-orchard-mirror.md`
- **Hackers in Arbitrum’s Inbox** (`cross-chain-bridge`)
  - post: https://medium.com/@0xriptide/hackers-in-arbitrums-inbox-ca23272641a2
  - local: `writeups/0xriptide/hackers-in-arbitrums-inbox.md`

## Daily update 2026-11-17

### Safe wallet drained $6.4M via Zodiac Roles module permissions (quoted, 2026-11-16) (2026-11-16)

- Post: https://x.com/0xriptide/status/2122371409594749120 — verbatim: [`posts/0xriptide/2026-11-16-2122371409594749120.md`](../posts/0xriptide/2026-11-16-2122371409594749120.md)
- **Bug class:** Smart-account permission misconfiguration (Safe module / Zodiac Roles — unconstrained recipient)
- **Root cause:** Delegated trading role did not restrict who receives tokens, so a role holder could route swap output to an attacker; "not a contract bug" per the analyst quoted by The Defiant.
- **How it was found:** Incident analysis by disco_trooper (reported by The Defiant; article body blocked — partial save at [writeups/0xriptide/thedefiant-safe-wallet-drained-6-4m-roles-module.md](../writeups/0xriptide/thedefiant-safe-wallet-drained-6-4m-roles-module.md)).
- **Takeaways / harness:** Enumerate Safe modules and Roles scopes; every value-moving allowed function must pin recipient = avatar; fork-simulate as role member.



## 2026-12-19 run additions

- Replies only (AI-hunting commentary; "based" on banteg Curve twocrypto withdrawal bug).
