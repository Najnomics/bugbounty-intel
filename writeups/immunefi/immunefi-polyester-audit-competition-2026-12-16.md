# immunefi-polyester-audit-competition-2026-12-16

- **Source URL:** https://immunefi.com/audit-competition/audit-comp-polyester/information/
- **Fetched:** 2026-12-16
- **Researcher:** immunefi
- **Method:** curl + trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---

Polyester is a spot exchange on its own EVM chain. This competition covers the Zipper bridge and FundingAccount contracts behind its deposits and withdrawals.

### Live

- Triaged by Immunefi
- Runnable PoC Required
- Vault program

### This Audit Competition Is Live!

$25,000 USD is available in rewards for finding eligible bugs in the Polyester codebase of about 2,236 nSLOC.

KYC is not required.

The Polyester team will respond within 48 hours on weekdays to all bug reports. Any technical questions and support requests can be asked directly to Polyester or Immunefi in the Polyester audit competition channel on [Immunefi’s Discord](https://discord.com/invite/immunefi?utm_source=immunefi).

When the Audit Competition has ended, Immunefi will publish an event-specific leaderboard and bug reports from the event.

| Milestone | Date | 
|---|---|
| Launch (competition goes live) | Dec 8, 2026 | 
| Competition ends | Dec 20, 2026 | 
| Project deadline to resolve all reports | Dec 30, 2026 | 
| Results frozen and calculated | Dec 31, 2026 | 
| Final 48-hour dispute deadline | Jan 4, 2027 | 
| Results published | Jan 13, 2027 | 
| Payment complete | Jan 14, 2027 | 

*The dates in this calendar may be adjusted by Immunefi as needed for the execution of the competition.*

### Immunefi vault program

### Rewards

**USDC**on

**Ethereum**, denominated in USD.

### Rewards by Threat Level

Rewards are distributed among SRs according to Immunefi’s Standardized Competition Reward Terms and include the All Star Pool and Podium Pool reserved for All Star Program participants.

Rewards are denominated in USD and distributed in USDC on Ethereum.

The total reward pool is USD 25,000. It unlocks in full if at least one valid bug is found. If no valid bug is found, 15% of the pool (USD 3,750) unlocks and is distributed under the Insight Rewards Formula.

Private known issues, meaning known issues that were not publicly disclosed, are valid and unlock the reward pool.

A private known issue that Polyester publishes during the competition in the Known Issues section of this page becomes a public known issue for reports submitted after the publication, as set out in the Private Known Issues Reward Policy on this page. Reports submitted before the disclosure keep their validity.

Immunefi will administer researcher payouts from the prepaid reward pool. After the competition has concluded and the final bug reports have been resolved, rewards are distributed all at once based on Immunefi’s distribution formula.

### Program Overview

Polyester is a spot exchange with on-chain order books, built on Polychain (Polyester Chain), an EVM-compatible layer 1 built with Cosmos EVM and CometBFT. Every account is a Safe smart account with sponsored gas.

Zipper is its bridge. A user sends an asset to their deposit address on one of more than 16 external chains. After source-chain confirmations, compliance screening and a two-thirds validator quorum, Zipper mints a zToken for that chain and token on Polychain. The real assets stay on the external chains, in vaults and in deposit addresses not yet swept to a vault, and no contract in this competition controls them.

Minted zTokens are credited to the user's FundingAccount, an on-chain ledger that maps the zTokens of several chains to one unified asset (uAsset). From there users transfer to other accounts, set delegates, keep allowlists protected by a guard signer, or withdraw to an external chain. A withdrawal locks the zTokens, waits for the validator quorum, is paid on the destination chain by the executor, and burns the zTokens once the payout is final. The relayer, the validators and the executor are trusted operators: the contracts accept what they approve.

This competition covers the contracts listed under Assets in scope: the Zipper contracts behind deposits and withdrawals, including the ValidationBatchRouter that relays validator votes, FundingAccount and its GuardRegistry approvals. Other Polychain contracts, such as DepositRequestAgent and the vault factories, are out of scope.

**Competition calendar**

| Milestone | Date | 
|---|---|
| Launch (competition goes live) | Dec 8, 2026 | 
| Competition ends | Dec 20, 2026 | 
| Project deadline to resolve all reports | Dec 30, 2026 | 
| Results frozen and calculated | Dec 31, 2026 | 
| Final 48-hour dispute deadline | Jan 4, 2027 | 
| Results published | Jan 13, 2027 | 
| Payment complete | Jan 14, 2027 | 

*The dates in this calendar may be adjusted by Immunefi as needed for the execution of the competition.*

For more information about Polyester, please visit [polyester.com](https://polyester.com/?utm_source=immunefi).

### KYC not required

No KYC information is required for payout processing.

### Proof of Concept

Proof of concept is always required for all severities.

### Prohibited Activities

- Testing on the Polychain testnet deployment, the testnet app or any other public testnet or mainnet is prohibited. Run PoCs on a local Hardhat network, starting from the repository's deployLocal() script.

- Any testing on mainnet or public testnet deployed code; all testing should be done on local-forks of either public testnet or mainnet
- Any testing with pricing oracles or third-party smart contracts
- Attempting phishing or other social engineering attacks against our employees and/or customers
- Any testing with third-party systems and applications (e.g. browser extensions) as well as websites (e.g. SSO providers, advertising networks)
- Any denial of service attacks that are executed against project assets
- Automated testing of services that generates significant amounts of traffic
- Public disclosure of an unpatched vulnerability in an embargoed bounty
- [Any other actions prohibited by the Immunefi Rules](https://immunefi.com/rules/)

### Feasibility Limitations

The project may be receiving reports that are valid (the bug and attack vector are real) and cite assets and impacts that are in scope, but there may be obstacles or barriers to executing the attack in the real world. In other words, there is a question about how feasible the attack really is. Conversely, there may also be mitigation measures that projects can take to prevent the impact of the bug, which are not feasible or would require unconventional action and hence, should not be used as reasons for downgrading a bug's severity.

Therefore, Immunefi has developed a set of feasibility limitation standards which by default states what security researchers, as well as projects, can or cannot cite when reviewing a bug report.

[Total Assets in Scope6](/audit-competition/audit-comp-polyester/scope/#assets)
