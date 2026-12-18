# Aztec Labs Announces Our Largest-Ever Bug Bounty Of $450,000

- **Source URL:** https://medium.com/aztec-protocol/aztec-labs-announces-our-largest-ever-bug-bounty-of-450-000-434ab2477b3a?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251126143005/https://medium.com/aztec-protocol/aztec-labs-announces-our-largest-ever-bug-bounty-of-450-000-434ab2477b3a
- **Fetched:** 2026-12-18
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/4221 (id 4221)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Aztec Labs Announces Our Largest-Ever Bug Bounty Of $450,000

*Recommitting to open-source security*

Today we’re announcing that as a result of Aztec Labs’ full investigation into a vulnerability in [Aztec Connect](https://aztec.network/blog/sunsetting-aztec-connect-2/), we have paid $450,000 to a whitehat independent security researcher through our Immunefi bug bounty program.

On September 12th, independent security researcher [lucash-dev](https://github.com/lucash-dev) discovered a vulnerability in Aztec Connect, Aztec Labs’ zkRollup system designed to enhance privacy in DeFi operations.

Recognizing the gravity of the situation, Aztec’s team moved swiftly to mitigate any potential damage, temporarily restricting public access to the affected workflow.

The team has conducted a full technical postmortem, the result of which you can view here:

[https://hackmd.io/@aztec-network/claim-proof-bug](https://hackmd.io/@aztec-network/claim-proof-bug)

We remain extremely committed to open-source software development, and see the treatment of this vulnerability as further evidence of the robustness of the open source community.

As a reminder, Aztec Labs will no longer support its first-party front-end [zk.money](http://zk.money) after March, 2024. Users are reminded and urged to withdraw funds as soon as possible by navigating to [zk.money](http://zk.money).

💸 Full withdrawal documentation can be found [here](https://docs.aztec.network/misc/aztec_connect_sunset).


## Summary

At the heart of the issue was the computation related to determining a user’s output from an intended DeFi interaction-in other words, the funds a user gets back after initiating a transaction within Aztec Connect. Due to this oversight, a malicious sequencer-and only a malicious sequencer-could exploit this computation via Aztec Connect’s escape hatch, a mechanism for individuals to exit funds directly to L1 Ethereum.

The primary challenge emanated from the inherent complexities of executing integer arithmetic within ZK circuits. These circuits are designed to operate over finite fields, making integer operations particularly tricky.

The crux of the problem was tied to the system’s handling of integer division and the subsequent remainders. In the absence of proper constraints, a sequencer could manipulate the \`user\_output\` value, adjusting the remainder to ensure the primary equation still held true. This opened up avenues for multiple valid decompositions for a single value, making it a target for exploitation.

The remedy involved introducing stringent constraints to ensure a consistent and direct mapping between the original values and their decomposed counterparts. Furthermore, to prevent any undue advantage to the sequencer, the remainder value was also carefully constrained.

This incident with Aztec Connect serves as a poignant reminder of the complexities and potential pitfalls inherent in developing large-scale projects, even with extensive auditing. It underscores the necessity for continuous scrutiny, highlighting the invaluable role of bug bounty programs in maintaining the security and reliability of such systems.

## Conclusion

Our $450,000 bug bounty payment to [lucash-dev](https://github.com/lucash-dev) is our largest ever, and a reiteration of our commitment to open source software development.

We appreciate him and the broader ZK community for maintaining a high degree of vigilance over complex crypto systems.

We strongly encourage all users of [zk.money](http://zk.money) and third party Aztec Connect products to withdraw funds as soon as possible. Support for [zk.money](http://zk.money) will be sunset in March 2024, after which individuals will have to withdraw funds by running their own sequencers.

*Originally published at https://aztec.network on October 24, 2023.*
