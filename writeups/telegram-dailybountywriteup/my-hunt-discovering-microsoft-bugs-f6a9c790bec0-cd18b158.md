# My Hunt

- **Source URL:** https://infosecwriteups.com/my-hunt-discovering-microsoft-bugs-f6a9c790bec0?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250505073141/https://infosecwriteups.com/my-hunt-discovering-microsoft-bugs-f6a9c790bec0
- **Fetched:** 2026-12-17
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/6096 (id 6096)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# My Hunt: Discovering Microsoft Bugs

Navigating the Terrain of Microsoft’s Software: Insights from a Bug Hunter

If you’ve been following along, you’ll know that I used to be a bug hunter. However, as exploiting vulnerabilities evolved into a means of exploiting those trying to learn about cybersecurity, I transitioned to the private sector. Make no mistake, whenever I come across an opportunity to report on something juicy or that could earn me some cash for the time invested, I’ll take it. That’s how I recently discovered four bugs.

This was the case with Microsoft. As mentioned earlier, I now do Bug Bounty work but for a monthly paycheck. I have to be honest, it’s disheartening when you uncover issues like **RCE, SQLI, IDORs, PE, SSRF, BOLA,** and more that in a Bug Bounty program could fetch you months’ or years worth of paychecks, but what can you do? For better or for worse, at least it’s consistent even if is not much.

During one of these private engagements, I was granted access to a ***Microsoft SharePoint*** environment. While testing their product, I stumbled upon a **Stored XSS** vulnerability.
