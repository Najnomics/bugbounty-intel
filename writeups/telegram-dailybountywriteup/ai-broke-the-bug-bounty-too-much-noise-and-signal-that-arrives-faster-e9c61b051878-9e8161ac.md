# AI Broke the Bug Bounty

- **Source URL:** https://ayekpleclemence.medium.com/ai-broke-the-bug-bounty-too-much-noise-and-signal-that-arrives-faster-e9c61b051878
- **Fetched from:** https://web.archive.org/web/20261013230213/https://ayekpleclemence.medium.com/ai-broke-the-bug-bounty-too-much-noise-and-signal-that-arrives-faster-e9c61b051878
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/14946 (id 14946)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# AI Broke the Bug Bounty: Too Much Noise, and Signal That Arrives Faster

**In the same week, AI showed both of its security faces. It flooded Google’s open-source bug bounty with so many bad reports that Google shut the front door. It also helped find a real, critical bug that attackers were exploiting within about a day of the write-up. For anyone who ships or maintains software, the bottleneck is no longer *finding* bugs. It’s *verifying* them.**

On **October 1, 2026**, Google stopped accepting product vulnerability submissions to its **Open Source Software Vulnerability Reward Program (OSS VRP)**. Google said the reason was “a significant rise in automated submissions, the vast majority of which are not valid.” Google promised an update in **Q1 2027**.

One day later, Horizon3 researcher Zach Hanley published a write-up of how Anthropic’s **Mythos** model helped chain a set of cryptographic mistakes in **Rejetto HTTP File Server (HFS)** into remote code execution. By the next evening, VulnCheck’s honeypots had caught a live attacker using it.

These look like opposite stories. They’re the same story, and if you work in data science, you already know its name: **a precision problem at a terrible base rate.**
