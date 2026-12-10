# Beldex Privacy Token Standard Audit Contest on HackenProof

- **Source URL:** https://beldexofficial.medium.com/beldex-privacy-token-standard-audit-contest-on-hackenproof-up-to-40-000-in-rewards-e71dd2e349dc
- **Fetched from:** https://beldexofficial.medium.com/feed
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15042 (id 15042)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
### What is the Beldex Privacy Token Standard Security Audit?

The Beldex Privacy Token Standard security audit is a crowdsourced audit contest hosted on HackenProof, with a reward pool of up to $40,000. It focuses on the Privacy Token Standard intended for Beldex mainnet and runs from December 9, 2026, to December 30, 2026, opening and closing at 3:00 PM CET (14:00 UTC). Security researchers worldwide can take part by examining the code and reporting the vulnerabilities they find.

Beldex is building privacy infrastructure for the decentralized web, where users can transact, communicate and browse without giving up control of their data. The Privacy Token Standard is designed to extend that goal from the native BDX coin to tokens issued on the Beldex layer 1 network.

### What is Being Audited?

The audit covers the Privacy Token Standard, which is not yet on mainnet. The standard is designed so that tokens carry privacy at the protocol level. According to the [token privacy model](https://github.com/Beldex-Coin/beldex/blob/feature-privacy-token/docs/token-privacy.md) repository, a token transaction hides:

- The amount held in each output
- The token identity (Token ID), which is blinded for each output
- The spender, concealed among the members of a ring

The model also states its limits. An observer can still tell that a transaction uses tokens, and can see the number of token inputs and outputs. A transaction with only one token input has no decoy token types. The token ID stays blinded, but there is only one candidate type.

These guarantees depend on the cryptographic proofs and validation rules working exactly as intended. A flaw could affect user privacy or the integrity of token supply, which is why we want many independent reviewers testing them.

### Contest Details

Platform — HackenProof

Reward pool — Up to $40,000

Focus — Privacy Token Standard

Starts — December 9, 2026, 14:00 UTC (3:00 PM CET)

Ends — December 30, 2026, 14:00 UTC (3:00 PM CET)

Repository — [Beldex Coin — Feature Privacy Token Branch](https://github.com/Beldex-Coin/beldex/tree/feature-privacy-token)

Commit — 51bdf70

How to join — [Beldex audit contest on HackenProof](https://hackenproof.com/audit-programs/beldex-audit-contest)

### Why a Crowdsourced Audit?

Privacy technology has to earn trust through scrutiny. Opening the code to a wide pool of researchers brings different skills and attack approaches to the same target. Cryptographers, protocol engineers and C++ security specialists can each probe the areas they know best.

### How do I join the Beldex Audit Contest on HackenProof?

1. Create or sign in to your account on HackenProof.
2. Open the Beldex Audit Contest and read its scope and rules.
3. Review the code at commit 51bdf70.
4. Submit your findings through HackenProof before December 30, 2026, at 3:00 PM CET.

For complete program rules about the Beldex Audit Contest, visit the [Beldex Audit Contest page on HackenProof](https://hackenproof.com/audit-programs/beldex-audit-contest).

### Frequently Asked Questions

#### Is the Beldex Privacy Token Standard live on mainnet?

No. The Beldex Privacy Token Standard is not yet on mainnet. This audit contest reviews its code.

#### What skills are useful for the Beldex audit contest?

Experience in cryptography, privacy protocols, blockchain protocol engineering and C++ security is useful.

#### Where should I report a vulnerability in the Privacy Token Standard?

Report vulnerabilities only through HackenProof, and do not disclose them publicly.

#### Put the Privacy Token Standard to the Test

If you research privacy protocols or hunt for bugs in blockchain systems, we invite you to take part in the [Beldex Audit Contest on HackenProof](https://hackenproof.com/audit-programs/beldex-audit-contest).
