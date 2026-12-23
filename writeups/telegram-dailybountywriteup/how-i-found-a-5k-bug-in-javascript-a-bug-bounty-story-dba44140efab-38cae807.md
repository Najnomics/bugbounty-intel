# How I Found a $5K Bug in JavaScript — A Bug Bounty Story

- **Source URL:** https://krishna-cyber.medium.com/how-i-found-a-5k-bug-in-javascript-a-bug-bounty-story-dba44140efab?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250502104618/https://krishna-cyber.medium.com/how-i-found-a-5k-bug-in-javascript-a-bug-bounty-story-dba44140efab
- **Fetched:** 2026-12-23
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9518 (id 9518)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# v💰 How I Found a $5K Bug in JavaScript — A Bug Bounty Story 🔍🐞

Hey hackers! 🧑💻 Today I’m sharing a real bug bounty journey where I turned a single overlooked JavaScript file into a **$5,000 bounty**. This is a breakdown of how I discovered a sensitive API key, chained it with an insecure endpoint, and responsibly disclosed it.

Let’s dive in 👇

# 🚀 Reconnaissance: The First Step

Like most hunts, it began with passive recon. I ran tools like `gau`, `waybackurls`, and `hakrawler` on the target domain to gather all publicly available JavaScript files.

**Command Example**

`gau target.com | grep ".js" > jsfiles.txt`
I found a juicy candidate:

`https://target.com/static/js/main.js`
It wasn’t minified. Jackpot! 😏

# 🔎 Digging Through the JavaScript

Scrolling through the JS file manually (yes, sometimes old-school is best), I found this snippet:

`const STRIPE_PUBLIC_KEY = "pk_live_51JxEY...sensitive_part_here";`
I thought, “Hmm… a live Stripe key?” It was a **public key**, which on its own isn’t critical, but I didn’t stop there.
