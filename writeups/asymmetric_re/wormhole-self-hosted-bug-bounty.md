# wormhole-self-hosted-bug-bounty

- **Source URL:** https://wormhole.com/blog/introducing-the-wormhole-bug-bounty-program
- **Fetched:** 2026-12-10
- **Researcher:** asymmetric_re
- **Method:** curl + trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---

# Introducing the Wormhole Bug Bounty Program

December 1, 2026
Since February 2022, security researchers have helped protect Wormhole through our bug bounty on Immunefi. We're grateful to Immunefi for hosting the program and to every whitehat who submitted through it.

On December 1, 2026, the Wormhole Bug Bounty Program opened on its own platform, and our Immunefi listing is closed to new reports.

# Why we're making the change

Running the program ourselves puts researchers in direct contact with the engineers who review and fix their findings. Questions about a report go straight to the people who know the code, with no intermediary in between.

It also lets us keep scope current. Wormhole ships new products and chain integrations often, and we can now add them to the program as they launch instead of waiting on a third-party listing to catch up.

We're also building the program for how security research works now. AI tools have made it easy to generate reports that look plausible but describe code that doesn't exist. Those reports take time away from real vulnerabilities. The new program welcomes AI-assisted research, but asks every researcher to stand behind what they submit.

# What's changing

- **Where you submit:** All new reports go through the Wormhole Bug Bounty platform at [https://bounty.wormhole.com/](https://bounty.wormhole.com/). **Reports sent by email, DM or social media are not submissions**.
- **Submission deposits**: Every report needs a deposit in W.
- **Rewards in USDC**: Rewards are set in US dollars and paid in USDC.
- **AI disclosure**: You can use AI tools, but you must disclose how you used them and personally verify every line of the report.
- **Reports already on Immunefi**: Reports submitted on Immunefi before December 1, 2026 stay under Immunefi's terms and are handled there. A bug first reported on Immunefi can't be rewarded again under the new program.

# Rewards

Rewards are set by severity under the Reward Matrix on the program page. Within each range, the amount depends on impact, likelihood, exploitability, funds at risk and the quality of the report.

| Severity | Reward in USDC | 
|---|---|
| Critical | $50,000 to $500,000 | 
| High | $10,000 to $50,000 | 
| Medium | $2,000 to $10,000 | 
| Low | Up to $2,000 | 

## How payment works:

- The dollar reward is converted to USDC.
- One reward is paid per root cause, however many contracts or chains it affects.
- Payment goes out within 30 days of the final decision and completed identity checks. We may wait up to 90 days if an on-chain payment could reveal an unfixed bug.

# Submission deposits

Each report needs a deposit in W, posted from a wallet you own. There are no waivers.

# How to submit a report

1. Read the terms and the program page. Check the in-scope assets, known issues, reward matrix and deposit amounts at [https://bounty.wormhole.com/](https://bounty.wormhole.com/) and the [Program Terms](https://bounty.wormhole.com/terms.html).
2. Test only in your own environment. Use local forks, local deployments or private test environments. Testing on mainnet, on public testnets, or against Guardian infrastructure is prohibited.
3. Write the report in English using the template. Cover one root cause; the affected asset and commit or deployment address; the attack path and realistic impact; the severity you claim and why; and your AI disclosure.
4. Include a runnable proof of concept. Every severity level needs one, with clear steps to reproduce it against the in-scope version. Run it yourself before you submit.
5. Post your deposit and submit. Your report is received once both the report and the on-chain deposit are confirmed.
6. Respond to questions. Reply to our questions within 10 business days. We review reports as soon as practicable and notify you of every decision on the platform.
7. Ask for a review if you disagree. You can request one review of a decision within 14 days.
8. Get paid. For a valid report, complete identity verification, sign the release and receive your reward in USDC.

*Active exploit? Email [\[email protected\]](/cdn-cgi/l/email-protection#0b786e687e79627f724b7c6479666364676e256d647e656f6a7f626465) right away. That alert is not a submission; to be eligible for a reward, also submit through the platform.*

# Rules to know

- Keep it private. Don't disclose a bug, even in hints, without our written consent. You can ask to publish a write-up starting 90 days after a fix.
- No live-network intervention. No rescues, front-running or whitehat recoveries during an exploit.
- Credit is opt-in. We'll only name you in public disclosures if you choose that on the platform.

# FAQ

- **Is the Immunefi program still open?** No. From  December 1, 2026, all submissions should be made through [https://bounty.wormhole.com/](https://bounty.wormhole.com/)
- **I have an open report on Immunefi. Do I need to resubmit?** No. It stays under Immunefi's terms and is handled there.
- **Why a deposit?** Reviewing reports takes skilled engineers. A deposit keeps their time on real bugs.
- **Can I use AI?** Yes. Disclose it, check every reference against the code, and run the proof of concept yourself.
- **What will I be paid?** All rewards are paid in USDC.
- **How fast will you respond?** We review every report as soon as practicable and prioritize by claimed severity. There's no fixed response time.

*The best security comes from people who look hard at the code. If that's you, we'd like to hear what you find.*

Read the Program Terms: [https://bounty.wormhole.com/terms.html](https://bounty.wormhole.com/terms.html)

Submit a report: [https://bounty.wormhole.com/](https://bounty.wormhole.com/)
