# StaFi Integrates DVT for rETH with The Bug Bounty Program

- **Source URL:** https://medium.com/stafi/stafi-integrates-dvt-for-reth-with-the-bug-bounty-program-3cd19f48eb64?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251126142728/https://medium.com/stafi/stafi-integrates-dvt-for-reth-with-the-bug-bounty-program-3cd19f48eb64
- **Fetched:** 2026-12-18
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/3739 (id 3739)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# StaFi Integrates DVT for rETH with The Bug Bounty Program

## Overview

StaFi is taking strides to bolster the decentralization and security of Ethereum by incorporating DVT into its ETH liquid staking service. With this integration, StaFi has introduced a Router to integrate existing validator services with the upcoming support for SSV. Furthermore, it employs a sophisticated allocation algorithm to delegate user-staked ETH to the appropriate validator. For a deeper dive into the technical aspects, please refer to this [proposal](https://dao.stafi.io/t/sip-7-stafi-router-and-integration-of-ssv-dvt-infrastructure/108).

Following an extensive phase of development and testing, we have successfully integrated DVT into the Goerli testnet for rETH in the past week. Currently, validators and operators are functioning optimally. Check here for more [cluster setup](https://twitter.com/StaFi_Protocol/status/1694664099995795870) details.

Recognizing the importance of rigorous testing, we’re rolling out a Bug Bounty program for the ETH SSV Client. This initiative aims to fortify asset security for our users and offer validators a refined experience before the official mainnet launch. The StaFi team cordially invites all community members to participate in this Bug Bounty. To encourage participation, we’ve set aside attractive incentives and a significant bounty for those who identify bugs and vulnerabilities, especially those that could lead to the loss of user funds.

## Bug Bounty

### 1.Test Content:

ETH SSV Client: [https://github.com/stafiprotocol/eth-ssv-client](https://github.com/stafiprotocol/eth-ssv-client)

### 2.Time

August 30th, 2023 — September 12th, 2023

### 3.Criteria

- **Critical**: Abnormal function, ineffective function, or security breach, etc.
- **Moderate**: Defects that do not affect the function, non-security issues, such as the room for optimization, performance improvement, etc.
- **Low:** Unimportant issues, some minor issues that can be modified during updates, such as modifying text or notes.
- **Bugs and vulnerabilities category:** loss of user funds.

**The following aspects are not covered within the scope of the bounty program:**

- Repeated reports on security issues, including security issues that have been confirmed by the StaFi team;
- Theoretical security issues without pragmatic application scenarios, or issues that require complex user-interactions.

### 4.Eligibility

To participate in the Bug Bounty Program you must:

- Not be a resident of any country that does not allow participation in these types of programs
- Be at least 14 years old and have legal capacity to agree to these terms and participate in the Bug Bounty Program
- Have permission from your employer to participate
- Not be (for the previous 12 months) an StaFi employee, immediate family member of an StaFi employee, StaFi contractor, or StaFi service provider.

### 5.Rules

- It must be a newly discovered bug(s) that has/have not been reported before.
- The bug(s) found must be related to security issues in StaFi GitHub page code, but not other third-party code.
- Have not written any codes of StaFi around the bug(s), and have not participated in any process that generated the bug(s) of StaFi in other ways.
- Bugs must be reproducible in order for us to verify the vulnerability. Submissions with a working proof of concept is necessary
- The StaFi team reserves the right to make the final decision on eligibility for the event and all rewards.
- Rewards and the validity of bugs are determined by the StaFi team and any payouts are made at their sole discretion

### 6.Rewards

The bounty will be issued in the form of FIS, and the amount will depend on the severity of the bugs found.

In addition to severity, the bounty amount will be determined (but not limited to) by other factors including:

- The accuracy and details of the bug description.
- The quality of reproducibility, such as test code, scripts, and detailed instructions.

### 7.Submission Method

When you find a bug(s), please create an issue on StaFi Github: [https://github.com/stafiprotocol/eth-ssv-client/issues](https://github.com/stafiprotocol/eth-ssv-client/issues)

Please attach your name, StaFi native address(), description of the bug(s), your opinion on what is the potential impact of that bug on rMATIC App, and how you discovered that bug.

### 8.FAQ

- **What should I do if I submit a bug but do not get a reply?**

Please provide us some time to review the bugs reported, and we will reply to you ASAP. If you have not received a reply two weeks after submission, please join the [StaFi Discord server](https://discord.com/invite/jB77etn) to get more progress updates.

- **In what form is the bounty issued?**

The bounty is issued in the form of FIS on the StaFi Chain. We will announce the winners through StaFi social channels and send bounties to their submitted addresses.

## About StaFi

StaFi is the first DeFi protocol unlocking liquidity of staked assets. Users can stake PoS tokens through StaFi and receive rTokens in return, which are available for trading, while still earning staking rewards. rToken is a synthetic staking derivative issued by StaFi to users when users stake PoS tokens through StaFi [rToken App](https://app.stafi.io/) . rTokens are anchored to the PoS tokens staked by users and the corresponding staking rewards. rTokens can be transferred and traded at any time.
