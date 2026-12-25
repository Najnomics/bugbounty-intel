# Paxos Labs Bug Bounty Program (Immunefi)

- **Source URL:** https://immunefi.com/bug-bounty/paxos-labs
- **Referenced by:** [@immunefi](https://x.com/immunefi/status/2136083740631957589)
- **Date:** 2026-12-24 (fetched 2026-12-25)

---

Page image: https://immunefi.com/api/programs/paxos-labs/og-image/

Paxos Labs Bug Bounty | Immunefi

# Paxos Labs

This bug bounty program covers two protocols built by Paxos Labs.

Transit, a stablecoin conversion protocol that settles swaps between pegged tokens on the same chain or across chains.

PAXGy, tokenized gold that grows in gold terms. PAXGy brings institutional gold lending economics onchain to holders.

Maximum Bounty

$500,000

Live Since

20 October 2026

Last Updated

17 December 2026

- PoC Required
- KYC required
- Arbitration enabled

### Rewards

Paxos Labs provides rewards in USDG on Ethereum, denominated in USD.

### Rewards by Threat Level

Smart Contract

Critical

Max: $500,000 Min: $10,000

Primacy of Rules

High

Max: $10,000 Min: $5,000

Primacy of Rules

Medium

Flat: $1,000 Primacy of Rules

Critical Reward Calculation

### Mainnet assets:

Reward amount is 10% of the funds directly affected up to a maximum of:

$500,000

Minimum reward to discourage security researchers from withholding a bug report: 

$10,000

### Primacy of Impact vs Primacy of Rules

Paxos Labs adheres to the Primacy of Rules, which means that the whole bug bounty program is run strictly under the terms and conditions stated within this page.

### Reward Calculation for Critical Level Reports

For critical smart contract bugs, the reward amount is 10% of the funds directly affected up to a maximum of $500,000. The calculation of the amount of funds at risk is based on the time and date the bug report is submitted. However, a minimum reward of $10,000 is to be rewarded in order to incentivize security researchers against withholding a critical bug report.

### Repeatable Attack Limitations

If the smart contract where the vulnerability exists can be upgraded or paused, only the initial attack will be considered for a reward.

The amount of funds at risk will be calculated with the impact of the first attack being at 100% and then a reduction of 50% from the amount of the first attack for every 1 hours the attack needs for subsequent attacks from the first attack, rounded down.

### Reward Calculation for High Level Reports

High impacts concerning theft/permanent freezing of unclaimed yield/royalties are rewarded within a range of $5,000 to $10,000 with the reward calculated based on 100% of the funds at risk, though capped at the maximum high reward.

In the event of temporary freezing, the reward doubles from the full frozen value for every additional 1 hours that the funds are temporarily frozen, up until a max cap of the high reward.

Rewards Body

Rewards are processed via USDG on the Ethereum network.

### Program Overview

This bug bounty program covers two protocols built by Paxos Labs.

Transit, a stablecoin conversion protocol that settles swaps between pegged tokens on the same chain or across chains.

PAXGy, tokenized gold that grows in gold terms. PAXGy brings institutional gold lending economics onchain to holders.

Transit Transit lets users create single-chain and crosschain orders to swap between two pegged tokens. It is an RFQ system: a protocol signer sets the swap price, inclusive of the user’s fee, when the order is submitted. Transit then fills the order by netting it against other pending orders or routing it to venues such as AMMs or primary stablecoin issuers. Routing logic is offchain, but the onchain contract can only fill the user at the price recorded onchain at submission.

PAXGy PAXGy is a tokenized claim on an offchain gold lending strategy. PAXGy takes in PAXG from users and lends the underlying gold to vetted institutional borrowers. Borrowers pay interest in gold, which accrues to holders through periodic NAV updates to the PAXGy exchange rate. Withdrawals are processed asynchronously.

### Audits

Completed audit reports for this project can be found at the links below.

Any unpatched or unresolved vulnerabilities disclosed in these reports are not eligible for rewards.

| Auditor | Link | Completed at |
| --- | --- | --- |
| 0xMacro | https://github.com/paxoslabs/pxl-boring-vault/blob/master/audit/0xmacro-boring-vault-arctic-0.pdf | 20 March 2024 |
| Spearbit | https://github.com/paxoslabs/pxl-boring-vault/blob/master/audit/spearbit-boring-vault-arctic-0.pdf | 19 April 2024 |
| 0xMacro | https://github.com/paxoslabs/pxl-boring-vault/blob/master/audit/0xmacro-boring-vault-arctic-1.pdf | 22 April 2024 |
| Pashov | https://github.com/paxoslabs/pxl-boring-vault/blob/master/audit/pashov-boring-vault.pdf | 13 July 2024 |
| Pashov | https://github.com/paxoslabs/pxl-boring-vault/blob/master/audit/pashov-hyperlane.pdf | 16 December 2024 |
| Pashov | https://github.com/paxoslabs/pxl-boring-vault/blob/master/audit/pashov-hlp-controller%3Aaccount.pdf | 30 July 2025 |
| Zellic | https://github.com/paxoslabs/pxl-boring-vault/blob/master/audit/zenith-one-to-one-queue.pdf | 18 November 2025 |
| Pashov | https://github.com/paxoslabs/pxl-boring-vault/blob/master/audit/pashov-one-to-one-queue.pdf | 26 November 2025 |
| Zellic | https://github.com/paxoslabs/pxl-boring-vault/blob/master/audit/zenith-withdraw-queue.pdf | 27 January 2026 |
| Pashov | https://github.com/paxoslabs/pxl-boring-vault/blob/master/audit/pashov-withdraw-queue.pdf | 5 February 2026 |
| Pashov | https://github.com/paxoslabs/pxl-boring-vault/blob/master/audit/pashov-predicate-freeze-supply-cap.pdf | 5 March 2026 |
| yAudit | https://github.com/paxoslabs/pxl-boring-vault/blob/master/audit/yaudit-transit-station.pdf | 18 June 2026 |
| Guardian | https://github.com/paxoslabs/pxl-boring-vault/blob/master/audit/guardian-transit-station.pdf | 24 June 2026 |
| Zellic | https://github.com/paxoslabs/pxl-boring-vault/blob/master/audit/zellic-transit-station.pdf | 26 June 2026 |
| Pashov | https://github.com/paxoslabs/pxl-boring-vault/blob/master/audit/pashov-transit-station.pdf | 27 June 2026 |
| Pashov | https://github.com/paxoslabs/pxl-boring-vault/blob/master/audit/pashov-ee-paxgy-fee-modules.pdf | 6 August 2026 |
| yAudit | https://github.com/paxoslabs/pxl-boring-vault/blob/master/audit/yaudit-ee-paxgy-fee-modules.pdf | 15 August 2026 |
| Pashov | https://github.com/paxoslabs/pxl-boring-vault/blob/master/audit/pashov-ccip-teller.pdf | 28 August 2026 |

Auditor 0xMacro

Link

https://github.com/paxoslabs/pxl-boring-vault/blob/master/audit/0xmacro-boring-vault-arctic-0.pdf

Completed at 20 March 2024

Auditor Spearbit

Link

https://github.com/paxoslabs/pxl-boring-vault/blob/master/audit/spearbit-boring-vault-arctic-0.pdf

Completed at 19 April 2024

Auditor 0xMacro

Link

https://github.com/paxoslabs/pxl-boring-vault/blob/master/audit/0xmacro-boring-vault-arctic-1.pdf

Completed at 22 April 2024

Auditor Pashov

Link

https://github.com/paxoslabs/pxl-boring-vault/blob/master/audit/pashov-boring-vault.pdf

Completed at 13 July 2024

Auditor Pashov

Link

https://github.com/paxoslabs/pxl-boring-vault/blob/master/audit/pashov-hyperlane.pdf

Completed at 16 December 2024

Auditor Pashov

Link

https://github.com/paxoslabs/pxl-boring-vault/blob/master/audit/pashov-hlp-controller%3Aaccount.pdf

Completed at 30 July 2025

Auditor Zellic

Link

https://github.com/paxoslabs/pxl-boring-vault/blob/master/audit/zenith-one-to-one-queue.pdf

Completed at 18 November 2025

Auditor Pashov

Link

https://github.com/paxoslabs/pxl-boring-vault/blob/master/audit/pashov-one-to-one-queue.pdf

Completed at 26 November 2025

Auditor Zellic

Link

https://github.com/paxoslabs/pxl-boring-vault/blob/master/audit/zenith-withdraw-queue.pdf

Completed at 27 January 2026

Auditor Pashov

Link

https://github.com/paxoslabs/pxl-boring-vault/blob/master/audit/pashov-withdraw-queue.pdf

Completed at 5 February 2026

Auditor Pashov

Link

https://github.com/paxoslabs/pxl-boring-vault/blob/master/audit/pashov-predicate-freeze-supply-cap.pdf

Completed at 5 March 2026

Auditor yAudit

Link

https://github.com/paxoslabs/pxl-boring-vault/blob/master/audit/yaudit-transit-station.pdf

Completed at 18 June 2026

Auditor Guardian

Link

https://github.com/paxoslabs/pxl-boring-vault/blob/master/audit/guardian-transit-station.pdf

Completed at 24 June 2026

Auditor Zellic

Link

https://github.com/paxoslabs/pxl-boring-vault/blob/master/audit/zellic-transit-station.pdf

Completed at 26 June 2026

Auditor Pashov

Link

https://github.com/paxoslabs/pxl-boring-vault/blob/master/audit/pashov-transit-station.pdf

Completed at 27 June 2026

Auditor Pashov

Link

https://github.com/paxoslabs/pxl-boring-vault/blob/master/audit/pashov-ee-paxgy-fee-modules.pdf

Completed at 6 August 2026

Auditor yAudit

Link

https://github.com/paxoslabs/pxl-boring-vault/blob/master/audit/yaudit-ee-paxgy-fee-modules.pdf

Completed at 15 August 2026

Auditor Pashov

Link

https://github.com/paxoslabs/pxl-boring-vault/blob/master/audit/pashov-ccip-teller.pdf

Completed at 28 August 2026

### Known Issues

Reports covering previously identified bugs listed below are not eligible for rewards under this program.

This includes:

- Known issues that the project is aware of, even if no fix or code changes have been implemented.
- Issues the project has consciously decided not to remediate.
- Cases where operational mitigations or procedures have been implemented to reduce potential risk.

| Category | Description / Link | Last Updated At |
| --- | --- | --- |
| Smart Contract | Transit/PAXGy Known Issues | 4 October 2026 |

Description / Link

Transit/PAXGy Known Issues

Last Updated At 4 October 2026

### KYC required

The submission of KYC information is a requirement for payout processing.

Participants must adhere to the Eligibility Criteria.

### Proof of Concept

Proof of concept is always required for all severities.

### Responsible Publication

Category 3: Approval Required

### Prohibited Activities

Default prohibited activities

- Any testing on mainnet or public testnet deployed code; all testing should be done on local-forks of either public testnet or mainnet
- Any testing with pricing oracles or third-party smart contracts
- Attempting phishing or other social engineering attacks against our employees and/or customers
- Any testing with third-party systems and applications (e.g. browser extensions) as well as websites (e.g. SSO providers, advertising networks)
- Any denial of service attacks that are executed against project assets
- Automated testing of services that generates significant amounts of traffic
- Public disclosure of an unpatched vulnerability in an embargoed bounty
- Any other actions prohibited by the Immunefi Rules

### Feasibility Limitations

The project may be receiving reports that are valid (the bug and attack vector are real) and cite assets and impacts that are in scope, but there may be obstacles or barriers to executing the attack in the real world. In other words, there is a question about how feasible the attack really is. Conversely, there may also be mitigation measures that projects can take to prevent the impact of the bug, which are not feasible or would require unconventional action and hence, should not be used as reasons for downgrading a bug's severity.

Therefore, Immunefi has developed a set of feasibility limitation standards which by default states what security researchers, as well as projects, can or cannot cite when reviewing a bug report.

- Chain Rollbacks
- Pre-Impact Bug Monitoring
- Attack Investment Amount
- Attacks With A Financial Risk To The Attacker
- When Is An Impactful Attack Downgraded To Griefing?

Copyright © Immunefi– Unified Web3 Security Platform
