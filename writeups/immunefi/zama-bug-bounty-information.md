# zama-bug-bounty-information

- **Source URL:** https://immunefi.com/bug-bounty/zama/information/
- **Fetched:** 2026-12-10
- **Researcher:** immunefi
- **Method:** curl + trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---

Zama Protocol offers on-chain compliant privacy using confidential smart contracts on public blockchains using Fully Homomorphic Encryption (FHE). Contracts compute on encrypted data without ever decrypting it, with decryption secured by a threshold Key Management Service. This program covers the FHEVM host contracts on Ethereum, which enforce access control, input and decryption verification, and key management for the protocol. It also covers the confidential token wrappers registered in the ConfidentialTokenWrappersRegistry on the implementations listed in the Assets section, and the registry itself.

- Triaged by Immunefi
- Runnable PoC Required
- KYC required
- Arbitration enabled

### Rewards

**cUSDC**on

**Ethereum**, denominated in USD.

### Rewards by Threat Level

**Max: $250,000**Min: $25,000

**Max: $25,000**Min: $2,000

### Mainnet assets:

Reward amount is 10% of the funds directly affected up to a maximum of:

$250,000
Minimum reward to discourage security researchers from withholding a bug report:

$25,000
**Rewards by scenario**

| Scenario | Impacts | Reward (USD) | With a precondition (USD) | 
|---|---|---|---|
| Decrypt, or compute on, a value the attacker has no right to | Unauthorized decryption; use of a handle without permission | 250,000 | 100,000 | 
| Forged decryption result or input accepted, wrong computation result, change of signers or keys, or contract takeover | Forged decryption result; forged input; signer, threshold, context or epoch change; key or CRS registration; proxy or ACL takeover; wrong FHE result | 250,000 | 100,000 | 
| Brick the protocol permanently (only an upgrade restores it) | Permanent bricking | 50,000 | 25,000 | 
| Protocol-wide DoS, or temporary freezing of funds held in a wrapper in scope, of 24 hours or more that ends without an upgrade | Protocol-wide DoS or temporary freezing (High) | 10,000 | 5,000 | 
| Any other High impact with no funds at risk | Other High impacts | 25,000 | 10,000 | 

The "Reward" column applies when the attack needs nothing from the victim beyond normal use, as defined below. The "With a precondition" column applies when the attack also needs an uncommon but legitimate action by the victim, a delegation or permission the victim would not grant in normal use, a protocol state that only follows a routine or expected admin operation (for example, collecting fees), or up to one fewer than the threshold of KMS nodes or coprocessors acting maliciously. Attacks that need the threshold or more are out of scope. The same conditions apply to funds impacts: with a precondition, a funds impact pays 10% of the funds directly affected, up to USD 100,000 for Critical and USD 10,000 for High.

Rewards follow the impact that a runnable PoC demonstrates, using the reward table and the scenario table. Impacts that put funds at risk pay 10% of the funds directly affected, within the range of their severity. The Critical Reward Calculation shown with the reward table (10% of the funds directly affected, from USD 25,000 to USD 250,000) applies only to these funds impacts, and with the limits set in this section: up to USD 100,000 with a precondition, and the permanent bricking row for permanent freezing whose root cause is in a host contract. Every other Critical impact pays the scenario table amount. The amount at risk sets the severity of a funds impact, as shown in the impacts table: USD 250,000 or more for Critical, USD 20,000 to 249,999 for High, and less than USD 20,000 for Medium. A Medium funds impact pays the flat Medium reward. This applies only to loss-of-funds impacts. Funds at risk are the funds the PoC shows can be stolen or permanently frozen. They are counted in underlying tokens at the block of the report's submission and valued in USD at that time using the CoinGecko price of the underlying token; an underlying token with no CoinGecko price, such as a vault share, is valued at the assets it redeems for at that block. Balances are encrypted, so funds at risk are counted from public data at that block. When one run of the attack can reach every holder's balance, they are all the underlying tokens the wrapper holds. Otherwise they are the underlying tokens that public data ties to the holders one run reaches (what they wrapped minus what they unwrapped, or the amount of a pending unwrap), up to all the underlying tokens the wrapper holds. Amounts moved in a local setup, such as the Foundry setup, show how the attack works and do not set the funds at risk. The funds directly affected, in this section and in the Critical reward calculation, are the funds at risk. When one bug reaches several wrappers, for example because they share an implementation, their funds at risk are added up. Repeats of the same attack follow the repeatable-attack rule: the first attack counts in full, and each repeat within 24 hours of the previous one counts with a 50% reduction (the second at 50%, the third at 25%, and so on). Repeats more than 24 hours apart count in full. An attack that reaches one holder per run is a repeated attack: each run counts the funds of the holder it reaches, under this rule. Moving another user's confidential balance counts as theft of funds held in the wrapper. Theft of funds held in a wrapper, and permanent freezing of those funds caused by a bug in a wrapper or the registry, are paid only as funds impacts, at 10% of the funds at risk within the range of their severity, whatever the mechanism: using a handle the attacker has no right to, making a wrapper accept an unverified decryption result, or producing a wrong computation result. These mechanisms are not separate impacts when they happen in a wrapper or the registry. A scenario table amount is paid for such a report only when its PoC also shows an impact of that row other than moving or freezing funds: the attacker decrypting a value they have no right to, or an impact whose root cause is in a host contract, for example a permission the ACL grants because of a bug in the ACL, a wrong result from FHEVMExecutor, or a forged decryption result accepted by KMSVerifier. The report is then paid the higher of that amount and the funds impact. This rule applies before the rule that a report is paid for its highest-reward impact.

Impacts that break confidentiality, integrity, verification or key management, and High impacts with no funds at risk, pay the amounts in the scenario table, whatever the value of the data involved. Learning part of a value counts as decrypting it when the method can be repeated to recover the whole value. Inference from information that is public by design never counts. A partial leak (one bit, a range, an equality check) pays the "With a precondition" amount of its row, unless the method can be repeated to recover the whole value. This applies also when the attacker gets the partial leak by computing on a handle they have no right to: the computation is not paid separately.

A precondition lowers the amount, not the severity. Normal use is what a user does to use the protocol as its documentation describes: wrapping, unwrapping and transferring confidential tokens, granting permissions to the applications they use, and requesting decryptions. An uncommon but legitimate action is any other action a user can take through the contracts in scope that does not hand the attacker their funds, keys or permissions. Phishing and other social engineering are out of scope, not downgraded. Attacks that need an admin to collude, to be compromised or to hand a privileged role to the attacker are out of scope. Bugs that no unprivileged caller can reach are not security issues and are not eligible. For this rule, KMS nodes and coprocessors count as unprivileged callers: a bug that needs up to one fewer than the threshold of them to act maliciously is eligible and paid in the "With a precondition" column. A wrong revert, view output or event payload that any caller gets is eligible as the Low impact "A contract fails to deliver what it promises", unless an honest off-chain component acting on it produces a higher impact; that report is paid at the off-chain result, as set out in the Off-chain components section. Attacks that only reach the attacker's own values, or applications the attacker deploys, are not eligible.

A report is paid once. When its PoC demonstrates more than one impact in scope, it is paid for the one with the highest reward. A permission that lasts longer or reaches further than it should is paid at its High impact, not as an unauthorized decryption or use of a handle without permission: a user-decryption delegation used after it expired or was revoked, a decryption signature accepted after invalidateDecryptionSignaturesBefore, or a transient permission that leaks into a later transaction or to another caller. A permanent brick of the protocol is paid at the permanent bricking row, even when it also freezes funds in the wrappers. Permanent freezing of wrapper funds is paid as a funds impact only when its root cause is in a wrapper or the registry. When its root cause is in a host contract, it is paid at the permanent bricking row (USD 50,000, or USD 25,000 with a precondition), even when the protocol is not bricked; this is the most such a report is paid.

Scenarios that this page does not map, including reports where it is unclear which row, impact or definition applies, are paid at Zama's discretion within the reward range of the severity of the impact the PoC demonstrates.

Rewards are paid in Confidential USDC (cUSDC, 0xe978F22157048E5DB8E5d07971376e86671672B2) on Ethereum, denominated in USD.

### Program Overview

This bug bounty program invites security researchers to find vulnerabilities in the FHEVM host contracts that power Zama Protocol on Ethereum. It also covers the confidential token wrappers, which turn ERC-20 tokens into confidential ERC-7984 tokens and hold the underlying funds, and the registry that lists them. These contracts protect the confidentiality and integrity of encrypted on-chain data for every application built on the protocol. We want to find and fix issues before they can affect users or the funds held in confidential applications.

Zama Protocol uses Fully Homomorphic Encryption (FHE), a kind of encryption that lets you compute on data while it stays encrypted. Smart contracts work with encrypted values through handles that point to ciphertexts. The FHE computation itself runs off-chain on coprocessors, and the on-chain contracts record each operation and enforce the rules. Decryption happens only when the access control rules allow it, and it is carried out by a threshold Key Management Service (KMS) built on multi-party computation, so no single party ever holds the full decryption key.

Key features of our technology:

- Confidential smart contracts: balances, transfers, bids, votes and other state stay encrypted on a public blockchain, and the results remain verifiable.
- Solidity-native: developers use encrypted types and operations directly in Solidity, with no cryptography expertise needed.
- On-chain access control: the ACL contract decides who can compute on or decrypt each encrypted value, including temporary permissions and delegated user decryption.
- Verified inputs and outputs: encrypted user inputs are checked against coprocessor signatures, and decryption results are checked against KMS threshold signatures before contracts accept them.
- Threshold key management: KMS signer sets, thresholds and key/CRS generation are managed on-chain through ProtocolConfig and KMSGeneration, and key rotation is coordinated in epochs.
- Resource limits: HCULimit caps how much FHE computation each transaction and block can request, which protects the coprocessor network from overload.
- Composable and multi-chain: confidential applications can call each other like ordinary smart contracts. Ethereum is the canonical host chain, and the protocol also runs on other EVM chains.
- Upgradeable under governance: the host contracts are UUPS proxies upgraded by the Zama Protocol DAO, except PauserSet, which is not upgradeable. The confidential token wrappers and the registry are UUPS proxies, also upgraded by the Zama Protocol DAO.

**Program Response SLA**
Zama defines its own response and resolution SLA's as described below:

| Severity | Acknowledgement + Triage SLA | Resolution + Payment SLA (starting from date ack'd by Zama) | 
|---|---|---|
| Critical | 2 weeks | 5 weeks | 
| High | 2 weeks | 6 weeks | 
| Medium | 2 weeks | 7 weeks | 
| Low | 2 weeks | 8 weeks | 

### KYC required

The submission of KYC information is a requirement for payout processing.

### Proof of Concept

Proof of concept is always required for all severities.

### Responsible Publication

Category 3: Approval Required

### Prohibited Activities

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
