# How I Escalated N/A to High and Got Rewarded £££

- **Source URL:** https://medium.com/@iamrizwanvp/how-i-escalated-n-a-to-medium-and-got-rewarded-bug-hunting-journey-c6e6097fe93c?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240818052205/https://medium.com/@iamrizwanvp/how-i-escalated-n-a-to-medium-and-got-rewarded-bug-hunting-journey-c6e6097fe93c
- **Fetched:** 2026-12-25
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/6876 (id 6876)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Peace be upon you, guys! Welcome to another write-up.

After some deep learning and projects, I found it challenging to focus on write-ups, but today, I bring you a rewarded submission write-up. This submission was initially out of scope, but I escalated it from N/A to high. Let me tell you how I did it.

During a break from bug hunting and after focusing on my Python project, I received a private invitation from an asset management company in Norway via YesWeHack. Their scope was a single domain, and I needed a VPN to connect to it. Upon basic checking, I found the domain had limited access and only discovered a clickjacking vulnerability due to a missing header. Initially, I avoided the domain, but then I thought about escalating it to XSS.

I crawled the user input areas and found only one input field in the help search bar. I tried injecting a script, and it accepted \<noscript>. I then tried my obfuscated payload, and boom! I got a reflected XSS. I reported it to the organization, and they triaged and rewarded me within one day with £££. Their triage team was very friendly, and I loved the experience.

Tip for fellow hunters: Don’t waste your time on basic vulnerabilities in public programs, as skilled hunters have likely already cleaned them up. Instead, try fantastic methods like RCE to earn points and reputations, get private invitations, and hunt on private programs to earn money. Don’t be fast and furious; focus on skill. When you focus on skill, rewards will come automatically. Remember, everything takes time. Be patient and trust the process. Don’t be in a hurry.
