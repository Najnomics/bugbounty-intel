# $5,000 Bounty

- **Source URL:** https://medium.com/@arshadkazmi42/5-000-bounty-how-iscan-today-helped-me-find-a-verified-github-token-with-org-wide-write-access-615e999a0219?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250425164356/https://medium.com/@arshadkazmi42/5-000-bounty-how-iscan-today-helped-me-find-a-verified-github-token-with-org-wide-write-access-615e999a0219
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9456 (id 9456)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# **$5,000 Bounty: How iScan.today Helped Me Find a Verified GitHub Token with Org-Wide Write Access**

While testing a target listed on HackerOne, I used [**iScan.today**](https://iScan.today) — a tool I built and use for my own bug bounty hunting. iScan.today runs deep scans across various services and repositories, making it easy to spot leaked secrets at scale. Here’s a breakdown of how I found a critical GitHub token that resulted in a **$5,000 bounty**.

**Recon: Finding the Target’s GitHub Org**

I started by identifying the target’s GitHub organization using a simple Google dork:

`site:github.com "target.com"`
This led me to several GitHub profiles of employees, along with the official org.

**Setting Up the Scan on iScan.today**

In iScan.today’s GitHub scanner module, I selected the organization and enabled the “Scan employees” setting. This tells iScan.today to not only scan the org’s public repos, but also look into any repositories that appear to be owned by employees (often personal accounts, forks, test repos, etc.).

**Scan Complete: A Verified Token Appears**

After a short while, iScan.today flagged a **Base64-encoded GitHub token**. The scanner automatically decoded it and marked it as “verified,” meaning it was active at the time of detection.

**Quick Verification**

Without wasting time, I copied the token and used [Secrets.Ninja](https://secrets.ninja) for a second opinion. The result shocked me — the token had **write access to all repositories in the organization**, including **private repositories**. Full org-wide write access from a personal repo!

**Reporting and Outcome**

I submitted a detailed report on HackerOne. There was no triage message, but within a few hours, the token was rotated. A few weeks later, I was awarded a **$5,000 bounty**.

**Takeaway**

This find wouldn’t have been possible without **iScan.today**. The tool’s ability to:

- Scan employee-linked repos
- Decode and verify secrets automatically
- Focus on GitHub tokens with high precision made the entire process seamless.

I’ve designed iScan.today for bug bounty hunters like myself — where speed, depth, and automation are key to catching these high-impact issues before someone else does.

**PS:** If you’re hunting and not using **iScan.today**, you’re probably missing out on high-severity findings hiding in plain sight.

**Timeline**

**Reported**: June 16, 2024

**Token Rotated**: June 16, 2024

**Triaged**: June 17, 2024

**Bounty Awarded**: July 24, 2024
