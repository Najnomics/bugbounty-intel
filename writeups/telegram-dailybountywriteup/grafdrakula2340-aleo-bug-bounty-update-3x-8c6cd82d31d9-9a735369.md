# Aleo Bug Bounty Update 3x

- **Source URL:** https://medium.com/@grafdrakula2340/aleo-bug-bounty-update-3x-8c6cd82d31d9?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251126143118/https://medium.com/@grafdrakula2340/aleo-bug-bounty-update-3x-8c6cd82d31d9
- **Fetched:** 2026-12-18
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/4189 (id 4189)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Aleo Bug Bounty Update **3x**

## Aleo hears his community.

We’ve heard our community’s feedback that our bounties were quite low for Web3 standards. Thus, for the majority of October, we’re running a Campaign with bounties that are up to 3x more than previously, which we believe puts us on par with many other Web3 bug bounty programs. We hope that aligning with the industry standard will make our program much more attractive to exceptional hackers like you!

## New Rewards

Our rewards are based on severity as defined in our Program Policy. Please note these are general guidelines, and reward decisions are up to the discretion of the Aleo core team. We also reserve the right to award an additional bonus for exceptional reports regardless of bug severity.

## Overview

Welcome to the Aleo Bug Bounty Program! We care deeply about the security of the Aleo network and want to incentivize white hat hackers and security researchers to find vulnerabilities in our core protocol.

Aleo is a developer platform that uses zero-knowledge technology to enable decentralized apps that are private, programmable, secure, and scalable. We are launching a fully permissionless, next-generation blockchain & new consensus protocol that is faster, more efficient, and more decentralized than traditional models. Aleo is more than a blockchain. It’s a new computing paradigm defined by client-side execution & cutting-edge cryptography designed for the web.

## Eligibility

To be eligible for a payout from the Aleo Bug Bounty Program, your submission must meet the following requirements in addition to the Aleo [ecosystem contributor program terms of service](https://www.aleo.org/aleo-general-terms)

- To receive a bounty, the security researcher or white hat hacker MUST NOT reside in a country currently on any United States sanctions list. Aleo will not be able to pay out bounties to hackers who are subject to any OFAC programs.
- The researcher must undergo KYC/AML & OFAC screening.
- The bug report must be original. If multiple researchers discover the same bug, the first researcher to submit a valid report shall be credited and paid out.
- The reported vulnerability must primarily affect the Aleo core protocol (i.e., the [snarkOS](https://github.com/AleoHQ/snarkOS/) and/or [snarkVM](https://github.com/AleoHQ/snarkVM/) GitHub repositories) or related infrastructure (e.g., something we can fix or help fix).
- The researcher must not be a current employee, former employee/contractor of Aleo, or a family or household member of any current or former employee/contractor.
- The researcher must not be the author of the vulnerable code.

## Response Targets

Aleo will make its best effort to meet the following SLAs for hackers participating in our program:

We’ll try to keep you informed about our progress throughout the process.

## Disclosure Policy

- Please do not discuss any vulnerabilities (even resolved ones) outside of the program without express consent from the organization.
- Follow HackerOne’s [disclosure guidelines](https://www.hackerone.com/disclosure-guidelines).

## Program Rules

Please provide detailed reports with reproducible steps as well as a working proof-of-concept (PoC) that shows how the vulnerability can be exploited. If the report is not detailed enough to reproduce the issue, the issue will not be eligible for a reward.

- Submit one vulnerability per report, unless you need to chain vulnerabilities to provide impact.
- When duplicates occur, we only award the first report that was received (provided that it can be fully reproduced).
- Multiple vulnerabilities caused by one underlying issue will be awarded one bounty.
- Social engineering (e.g. phishing, vishing, smishing) is prohibited.
- Make a good faith effort to avoid privacy violations, destruction of data, and interruption or degradation of our service.
- Only interact with accounts you own or with explicit permission of the account holder.

## Program Scope

For this bug bounty program we will be focusing on the [snarkOS](https://github.com/AleoHQ/snarkOS/) & [snarkVM](https://github.com/AleoHQ/snarkVM/) GitHub repositories. Bug reports submitted are considered in-scope if they produce a vulnerability that impacts either of these two repos. Below you will find guidance of what critical, high, medium, and low submissions look like for this program. These are general guidelines; final severity ratings and rewards are up to the sole discretion of the Aleo team, and will be decided on the holistic security impact to the network. We also reserve the right to award an additional bonus for exceptional reports regardless of bug severity.

## P1 / Critical

- Network not being able to confirm new transactions (total network shutdown)
- Unintended permanent chain split requiring hard fork (network partition requiring hard fork)
- Direct loss of funds
- Double spending
- Ability to steal/burn/freeze other people’s tokens
- Permanent freezing of funds (fix requires hardfork)

## P2 / High

- Unintended chain split (network partition)
- Temporary freezing of network transactions by delaying one block by 500% or more of the average block time of the preceding 24 hours beyond standard difficulty adjustments
- Causing network processing nodes to process transactions from the mempool beyond set parameters
- RPC API crash affecting projects with greater than or equal to 25% of the market capitalization on top of the respective layer

## P3 / Medium

- Increasing network processing node resource consumption by at least 30% without brute force actions, compared to the preceding 24 hours
- Shutdown of greater than or equal to 30% of network processing nodes without brute force actions, but does not shut down the network
- A bug in the network code that results in unintended smart contract behavior with no concrete funds at direct risk

## P4 / Low

- Shutdown of greater than 10% or equal to but less than 30% of network processing nodes without brute force actions, but does not shut down the network
- Modification of transaction fees outside of design parameters

## Out of Scope Vulnerabilities

### When reporting vulnerabilities, please consider (1) attack scenario / exploitability, and (2) security impact of the bug. The following issues are considered out of scope:

- Anything NOT dealing with the Aleo core protocol (i.e., [snarkOS](https://github.com/AleoHQ/snarkOS/) and/or [snarkVM](https://github.com/AleoHQ/snarkVM/)).
- Issues or vulnerabilities related to dApps or other software built on top of the Aleo blockchain.
- Issues involving user interfaces, web or mobile applications, or other client-side components used to interact with the Aleo blockchain.
- Theoretical vulnerabilities without actual proof of concept (PoC).
- Use of known libraries without actual proof of concept (PoC).
- Missing security headers that do not lead to direct exploitation.
- Vulnerabilities related to aleo.org or other subdomains.
- Assets that do not belong to Aleo.
- Reports from automated tools or scans.
- Social engineering or phishing attacks.
- Non-technical issues such as general product feedback, feature requests or legal and compliance matters.
- Clickjacking on pages with no sensitive actions
- Cross-Site Request Forgery (CSRF) on unauthenticated forms or forms with no sensitive actions
- Attacks requiring MITM or physical access to a user’s device.
- Previously known vulnerable libraries without a working Proof of Concept.
- Comma Separated Values (CSV) injection without demonstrating a vulnerability.
- Missing best practices in SSL/TLS configuration.
- Any activity that could lead to the disruption of our service.
- Content spoofing and text injection issues without showing an attack vector/without being able to modify HTML/CSS
- Rate limiting or bruteforce issues on non-authentication endpoints
- Missing best practices in Content Security Policy.
- Missing HttpOnly or Secure flags on cookies
- Missing email best practices (Invalid, incomplete or missing SPF/DKIM/DMARC records, etc.)
- Vulnerabilities only affecting users of outdated or unpatched browsers \[Less than 2 stable versions behind the latest released stable version\]
- Software version disclosure / Banner identification issues / Descriptive error messages or headers (e.g. stack traces, application or server errors).
- Public Zero-day vulnerabilities that have had an official patch for less than 1 month will be awarded on a case by case basis.
- Tabnabbing
- Open redirect — unless an additional security impact can be demonstrated
- Issues that require unlikely user interaction

If you have any questions about the program, please email us at [security@aleo.org](mailto:security@aleo.org) with “Bug Bounty Question” in the subject. Our team will respond as quickly as possible. Thank you for helping keep Aleo and our users safe!

Thank you for reading this article to the end, and sign up for notifications.

See below for all the official links to Aleo:

Website — [https://www.aleo.org/](https://www.aleo.org/)

Discord — [https://discord.gg/aleohq](https://discord.gg/aleohq)

Twitter — [https://twitter.com/AleoHQ](https://twitter.com/AleoHQ)

GitHub — [https://github.com/AleoHQ](https://github.com/AleoHQ)
