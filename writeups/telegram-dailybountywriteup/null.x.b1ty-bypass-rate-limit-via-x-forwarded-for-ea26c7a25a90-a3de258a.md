# Bypass Rate-Limit via X-Forwarded-For

- **Source URL:** https://medium.com/@null.x.b1ty/bypass-rate-limit-via-x-forwarded-for-ea26c7a25a90?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20241115224048/https://medium.com/@null.x.b1ty/bypass-rate-limit-via-x-forwarded-for-ea26c7a25a90
- **Fetched:** 2026-12-24
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7864 (id 7864)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Hello, hackers! I hope you’re having a great day. This is my first write-up, and I’d like to share how I bypassed a rate-limit filter using the “X-Forwarded-For” header.

First, I registered an account and checked the login page. I noticed that after 10 requests, the WAF (Web Application Firewall) would block my IP. I tried using different headers, including:

- “X-Forwarded-Host”
- “X-Real-IP”
- “X-Original-IP”
- “X-Forwarded-For”

With the “X-Forwarded-For” header, I successfully bypassed the WAF.

Source on HackerOne: [https://hackerone.com/reports/2714304](https://hackerone.com/reports/2714304)
