# Lybra Finance x Immunefi Bug Bounty Program earn up to $100,000

- **Source URL:** https://medium.com/@nyamcat61/lybra-finance-x-immunefi-bug-bounty-program-d251f1bc1cf2?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20231012103543/https://medium.com/@nyamcat61/lybra-finance-x-immunefi-bug-bounty-program-d251f1bc1cf2
- **Fetched:** 2026-12-18
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/4109 (id 4109)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Lybra Finance x Immunefi Bug Bounty Program earn **up to $100,000**

## Lybra Finance’s Bug Bounty Policy

--

**zLybra Finance aligns with category 2 for their bug bounty policy. This category dictates what information can be publicly disclosed by whitehat hackers from their submitted bug reports. For a more detailed understanding of the chosen category, reference the Responsible Publication page.**

## Primacy of Impact vs Primacy of Rules

**Lybra Finance prioritizes the Primacy of Impact approach for the following impact categories:**


- **Smart Contract, Critical**
- **Smart Contract, High**
- **Smart Contract, Medium**

This signifies that if a severity level within these categories affects an asset owned by the project, it is considered in-scope, even if the impacted asset is not officially designated as in-scope. In such cases, bug reports should select the Primacy of Impact asset placeholder. It’s essential to note that other projects by the same team are not included under this Primacy of Impact; users should check if these projects have their own bug bounty programs on Immunefi.

**It’s important to highlight that testnet and mock files are not covered by the Primacy of Impact.**


All other severity levels, not specified above, fall under the Primacy of Rules. This means that they are subject to the terms outlined in the bug bounty program.

## Known Issue Assurance

Lybra Finance commits to providing Known Issue Assurance for bug submissions through their program. This assurance entails disclosing known issues either publicly or, at the very least, privately through a self-reported bug submission. This facilitates an objective and streamlined mediation process to confirm the issue’s known status. In the absence of this disclosure, valid bug reports are considered in-scope and eligible for **100%** of the reward, in accordance with the bug bounty program terms.

## Immunefi Standard Badge

Lybra Finance has met the criteria for the Immunefi Standard Badge, which is awarded to projects that adhere to best practices recommended by Immunefi.

## Rewards Based on Threat Level

Reward distribution is contingent on the impact a vulnerability could have, in alignment with the Impacts in Scope table outlined below.

## Reward Calculation for Critical Level Reports

For critical Smart Contract vulnerabilities, the reward amount equates to 10% of the directly affected funds, up to a maximum of USD 100,000. The calculation considers the funds at risk based on the time and date of bug report submission. However, a minimum reward of USD 50,000 is guaranteed to incentivize security researchers against withholding a bug report.

## Public Disclosure of Known Issues

Bug reports covering previously acknowledged, known bugs are ineligible for any rewards via the bug bounty program. For example, the depositEtherToMint() function increases deposited ETH values by msg.value, while the depositStETHToMint() function does so by the stETHamount parameter.

## Proof of Concept (PoC) Requirements

A Proof of Concept (PoC) is obligatory for severity levels including Smart Contract Critical, High, Medium, Low, and Informational impacts. All PoCs submitted must adhere to Immunefi’s PoC Guidelines and Rules. Bug report submissions without a required PoC will not qualify for rewards.

## Reward Payment Terms

Lybra Finance’s team manages payouts, which are denominated in USD but disbursed in LBR. For Smart Contract Critical and High severity impacts, rewards in LBR tokens are subject to a vesting schedule spanning three (3) months. This schedule commences from the first day the Smart Contract Critical or High severity impact is identified and reported.

The reward’s net amount is determined based on the average price between CoinMarketCap.com and CoinGecko.com at the time of bug report submission. Liquidity availability does not affect adjustments. As an example, if the reward amount is USD 5,000 and the average price is USD 1.75 per token, the reward would be 2857.142857 units of that token.
