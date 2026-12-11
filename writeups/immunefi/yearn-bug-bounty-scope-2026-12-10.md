# yearn-bug-bounty-scope-2026-12-10

- **Source URL:** https://immunefi.com/bug-bounty/yearnfinance/scope/
- **Fetched:** 2026-12-11
- **Researcher:** immunefi
- **Method:** curl + trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---

Yearn Finance is a suite of products in Decentralized Finance (DeFi) that provides lending aggregation and yield generation on the Ethereum blockchain. The protocol is maintained by various independent developers and is governed by YFI holders. Their products include:

- PoC Required

Select the category you'd like to explore

### Assets in Scope

### Impacts in Scope

## Websites and Applications

**Proof.** For a High or Critical report, identify the affected page and provide evidence you personally verified. For Critical, show the listed impact. For High, show a credible path to a listed Critical impact. A scanner alert or an unverified AI finding alone is insufficient.

Use accounts and test data you control. Do not access other users’ data, move real funds, phish, disrupt services or test third-party infrastructure. If validation would cross a boundary, send the evidence already available through Immunefi.

Any governance voting result manipulation

Miner-extractable value (MEV)

Indefinite losses due to Miner-extractable value (MEV) on user actions without any external factors.

A defect on the Yearn homepage or Vaults page puts user funds at risk of theft or changes the transaction shown to the user, even when the contract works correctly.

Direct theft of any user funds, whether at-rest or in-motion, other than unclaimed yield

Permanent freezing of funds

Protocol insolvency

Direct theft of user funds

Temporary freezing of funds for at least 7 days

Definite losses due to Miner-extractable value (MEV) on user actions without any external factors

A defect on the Yearn homepage or Vaults page has a credible path to a listed Critical impact, including stored cross-site scripting on a wallet-connected page.

Theft of unclaimed yield

### Out of scope

### Smart Contract

- Best practice critiques
- Any report on contracts not actively/directly supported by Yearn Finance. E.g.: Ironbank.
- Any report for the following helper contracts are not valid for bounties or in scope:

## Website

- Vaults flagged "not endorsed by Yearn", with one exception: a report that a non-endorsed vault shows up without the warning or the acknowledgement is in scope.
- Third-party services and their compromise: Enso, Relay, WalletConnect, Safe, RPC providers, jsDelivr, and the Kong/Envio hosting.
- Rate limiting, volumetric DoS, and CDN or firewall bypass, unless it leads to a Critical or High impact.
- Missing security headers without a working exploit.

Smart Contract specific

- Incorrect data supplied by third party oracles
  - Not to exclude oracle manipulation/flash loan attacks
- Impacts requiring basic economic and governance attacks (e.g. 51% attack)
- Lack of liquidity impacts
- Impacts from Sybil attacks
- Impacts involving centralization risks

All categories

- Impacts requiring attacks that the reporter has already exploited themselves, leading to damage
- Impacts caused by attacks requiring access to leaked keys/credentials
- Impacts caused by attacks requiring access to privileged addresses (including, but not limited to: governance and strategist contracts) without additional modifications to the privileges attributed
- Impacts relying on attacks involving the depegging of an external stablecoin where the attacker does not directly cause the depegging due to a bug in code
- Mentions of secrets, access tokens, API keys, private keys, etc. in Github will be considered out of scope without proof that they are in-use in production
- Best practice recommendations
- Feature requests
- Impacts on test files and configuration files unless stated otherwise in the bug bounty program
- Impacts requiring phishing or other social engineering attacks against project's employees and/or customers
