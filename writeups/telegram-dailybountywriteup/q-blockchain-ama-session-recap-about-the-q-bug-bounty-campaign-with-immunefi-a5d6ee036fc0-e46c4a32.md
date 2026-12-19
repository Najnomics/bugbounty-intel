# AMA session recap about the Q Bug Bounty campaign with Immunefi

- **Source URL:** https://medium.com/q-blockchain/ama-session-recap-about-the-q-bug-bounty-campaign-with-immunefi-a5d6ee036fc0?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20221009080618/https://medium.com/q-blockchain/ama-session-recap-about-the-q-bug-bounty-campaign-with-immunefi-a5d6ee036fc0
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/425 (id 425)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# **AMA session recap about the Q Bug Bounty campaign with Immunefi**

On September 28th, we ran our first [AMA session in Discord](https://discord.com/invite/YTgkvJvZGD). The topic was our ongoing Bug Bounty program in collaboration with Immunefi. You can find out more details about the campaign [here](https://immunefi.com/bounty/qblockchain/).

For now, let’s recap the main issues that were discussed by four members of the core team: Tobias, Gerrit, Carsten and me.

**What is a Bug Bounty and how can it improve the security of a product?**

The Bug Bounty is a rewards program, encouraging those who are helping to improve Q. Anyone can help with finding security threats to Q, so that we can mitigate them before any bugs are exploited. This way, [Q](https://linktr.ee/qblockchain) becomes more secure and everyone benefits.

**Which contracts and components of the system are covered by Bug Bounty?**

The Bug Bounty program covers smart contracts, the blockchain client, and our web apps. The included repos are:

- [https://gitlab.com/q-dev/q-client](https://gitlab.com/q-dev/q-client);
- [https://gitlab.com/q-dev/system-contracts/-/tree/mainnet/contracts](https://gitlab.com/q-dev/system-contracts/-/tree/mainnet/contracts),

but you can also find a detailed list on [Immunefi](https://immunefi.com/bounty/qblockchain/), which is the ultimate source of truth: refer to this list, to see if a certain bug is in scope and will be rewarded.

Our goal is to prevent the direct loss of funds, any manipulation of governance voting results or a total network shutdown. However, out-of-scope assets can also be rewarded based on their significance by a goodwill bounty.

**Is there a deadline for finding bugs?**

There is no deadline. It’s in our best interest to keep the program active to continuously improve the security of Q.

**When I find a bug or security threat, what do I do?**

The process goes as follows:

- Submit the bug to Immunefi! (not GitLab or Discord)
- Provide a Proof-of-Concept, a short explanation is not enough.
- Explain the impact of the bug and which asset is affected
- Provide suggestions for fixing the bug

**What happens after I submit my findings?**

There are several things to know about:

- You will receive **feedback** from our side within 48 hours if it’s a critical bug, and in 96 hours if it’s a bug of high to low severity
- Then there will be the need to perform KYC — how quickly this happens is based on the hacker’s responsiveness
- **After KYC, the payment will be processed within 2 weeks**
- The bug conditions will be made public in Immunefi’s documentation.

**Can I claim my reward anonymously and if not, what are the KYC requirements?**

KYC is needed for all payouts, so here are the major requirements:

- The exact KYC requirements depend on the reward to be paid out.
- We will obviously let the hacker know the specific requirements and guide them through the process.
- A passport copy and a “proof of ownership” for the payout address will always be required.
- A proof of ownership for the payout address shall be done through our website, by signing a message on the chain.

**But I don’t why we should do KYC if you pay in crypto. Any plans to change the rules?**

The reward will be paid out by the Q Development AG located in Liechtenstein. Under the law of Liechtenstein, KYC is required for larger sums of money. To the regulators, the currency in which the reward is paid out doesn’t matter. No matter if we pay in Fiat, USDC or in Q Tokens, KYC is required.

**How much will I receive for finding a bug?**

Here’s what you can expect from the Bug Bounty program:

- **Rewards range from $1K up to $50K**, depending on severity of the bug and where it’s located.
- For critical bugs with funds at risk, the upper ceiling is raised to $200K depending on the amount of funds at risk.
- A high impact website bug will, for example, be rewarded with $5K, while finding a critical smart contract bug can yield up to $200K.

**You mentioned rewards for critical smart contract vulnerabilities are capped at 10% of economic damage. Can I know the formula to calculate economic damage?**

The criteria is having funds at risk. For instance, if a bug permits $1M stolen or locked, the hacker is eligible for 10 % of this funds at risk which is $100k. However, there’s a limit of $200k, even if more than $2M can be stolen. The same applies for the minimum payout: even if there are less than $500k at risk but the bug is nonetheless critical, the hacker can receive $50K.

**Can you give examples of low vs. high severity bugs? What does critical (the highest severity) mean?**

Types of bugs could include the following:

- Critical smart contract bugs which result in protocol insolvency or governance voting result manipulation,
- critical DLT or application bugs which result in direct loss of funds,
- high severity smart contract bugs like the freezing of unclaimed yield in pools,
- and medium severity smart contract bugs like unbounded gas consumption

Obviously there are constraints here depending on the complexity of an exploit. If for example a very limited governance privilege like being a root node is required to perform an exploit, this exploit can be handled by the Q governance structure itself and thus becomes less severe.

**Will the rewards be paid out in stablecoin or in the native token Q?**

Until the Q token has been listed, all payouts will be made in USDC. Goodwill bounties will be paid in Q.

**Have some bugs been already found?**

Of course, the details are confidential, but we were amazed how quickly the community reviewed our code. Some bugs are indeed already confirmed for payout. Around one third of the submitted bugs were valid, and about half of those regarded assets in scope and are eligible for payout, while the other half are goodwill bounties.

Do you have more questions about Bug Bounty or Q?

[Join our Discord](https://discord.com/invite/YTgkvJvZGD) server and ask the team.
