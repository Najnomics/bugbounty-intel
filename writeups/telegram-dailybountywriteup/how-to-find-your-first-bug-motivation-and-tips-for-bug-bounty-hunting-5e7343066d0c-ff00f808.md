# How to Find Your First Bug

- **Source URL:** https://infosecwriteups.com/how-to-find-your-first-bug-motivation-and-tips-for-bug-bounty-hunting-5e7343066d0c?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250505064449/https://infosecwriteups.com/how-to-find-your-first-bug-motivation-and-tips-for-bug-bounty-hunting-5e7343066d0c
- **Fetched:** 2026-12-18
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/1907 (id 1907)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# How to Find Your First Bug: Motivation and Tips for Bug Bounty Hunting

Have you recently entered the world of bug bounty hunting and are having trouble locating your first bug?

Don’t worry, you’re not alone. It’s a common challenge that requires persistence and dedication. In this article, I have prepared some helpful tips to guide you on your bug bounty journey.

First and foremost, it’s essential to take your time to research the application. Don’t rush directly into testing bugs. Instead, take some time to register on the app, look around, and see if you can create new users with different roles, upload any docs, export something into PDF, or call external services using webhooks.

Just play with the app like a regular user, and start questioning yourself:

- What will happen if a regular user can access this admin section?
- Can a non-admin user view this secret doc?
- Can a user upload non-basic doc types, such as PHP files in a PHP application?
- Is it possible to inject HTML tags into exported PDFs, and if so, is it possible to read internal files using an \<iframe> tag?
- Is it possible to call localhost when creating a new webhook, or even an AWS metadata address?
- Does the app require an old…
