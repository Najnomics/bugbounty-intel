# intmax-v3-audit-competition-information

- **Source URL:** https://immunefi.com/audit-competition/audit-comp-intmax-v3/information/
- **Fetched:** 2026-12-10
- **Researcher:** immunefi
- **Method:** curl + trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---

INTMAX3 is a payment rollup on Ethereum whose accounts are payment channels, with Regev-encrypted balances, Plonky2 and Plonky3 proofs, and an on-chain MLE/WHIR verifier.

### Live

- Triaged by Immunefi
- Runnable PoC Required
- Vault program

### This Audit Competition Is Live!

$21,000 USD is available in rewards for finding eligible bugs in the INTMAX V3 codebase of about 29,900 nSLOC.

KYC is not required.

The INTMAX team will respond within 48 hours on weekdays to all bug reports. Any technical questions and support requests can be asked directly to INTMAX or Immunefi in the INTMAX V3 audit competition channel on [Immunefi’s Discord](https://discord.com/invite/immunefi?utm_source=immunefi).

When the Audit Competition has ended, Immunefi will publish an event-specific leaderboard and bug reports from the event.

| Milestone | Date | 
|---|---|
| Announcement | Dec 1, 2026 | 
| Launch (competition goes live) | Dec 7, 2026 | 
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

The total reward pool is USD 21,000. It unlocks in full if at least one valid bug is found. If no valid bug is found, 15% of the pool (USD 3,150) unlocks and is distributed under the Insight Rewards Formula.

Private known issues, meaning known issues that were not publicly disclosed, are valid and unlock the reward pool.

A private known issue that is publicly disclosed during the competition becomes a public known issue, as set out in the Private Known Issues Reward Policy.

Immunefi will administer researcher payouts from the prepaid reward pool. After the competition has concluded and the final bug reports have been resolved, rewards are distributed all at once based on Immunefi’s distribution formula.

### Program Overview

INTMAX3 is a payment rollup on Ethereum whose accounts are payment channels. Each channel has 2 to 8 co-signers and up to 2^20 (1,048,576) balance holders in total. Ethereum escrows all funds; the rollup only records who is owed what, and users keep their own recursive balance proofs, so almost no per-user state lives on L1.

Balances inside a channel are Regev (lattice) ciphertexts. In-channel transfers are proved with Plonky3 STARKs and become final for the channel once every co-signer signs the new state with Falcon-512; the block that carries the state is posted to Ethereum afterwards. Payments between channels go through the rollup: a bonded, allow-listed block producer posts blocks with the proof data in EIP-4844 blobs, and anyone can finalize them with a Plonky2 validity proof, wrapped as an MLE/WHIR proof and verified on chain.

To exit, anyone holding a channel's latest signed state and its exit kit can close the channel on L1 through a challenge game. The channel's funds then move from the rollup to its settlement Manager, and holders claim them with zero-knowledge proofs. Partial withdrawals are burns paid by the ordinary withdrawal proof.

This competition covers the Solidity contracts, the Plonky2 circuits, the Plonky3 transfer AIRs and the on-chain MLE/WHIR verifier.

**Competition calendar**

| Milestone | Date | 
|---|---|
| Announcement | Dec 1, 2026 | 
| Launch (competition goes live) | Dec 7, 2026 | 
| Competition ends | Dec 20, 2026 | 
| Project deadline to resolve all reports | Dec 30, 2026 | 
| Results frozen and calculated | Dec 31, 2026 | 
| Final 48-hour dispute deadline | Jan 4, 2027 | 
| Results published | Jan 13, 2027 | 
| Payment complete | Jan 14, 2027 | 

*The dates in this calendar may be adjusted by Immunefi as needed for the execution of the competition.*

For more information about INTMAX, please visit [https://intmax.io/](https://intmax.io/?utm_source=immunefi).

### KYC not required

No KYC information is required for payout processing.

### Proof of Concept

Proof of concept is always required for all severities.

### Prohibited Activities

- Testing on the Sepolia deployment or on any public testnet or mainnet is prohibited. Run PoCs in the test suites or on a local chain.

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

[Total Assets in Scope4](/audit-competition/audit-comp-intmax-v3/scope/#assets)
