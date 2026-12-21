# ️‍♂️ The Unwanted Guest

- **Source URL:** https://medium.com/@iski/%EF%B8%8F-%EF%B8%8F-the-unwanted-guest-how-misconfigured-firebase-gave-me-all-the-data-80e0e23b7250?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250821171953/https://medium.com/@iski/%EF%B8%8F-%EF%B8%8F-the-unwanted-guest-how-misconfigured-firebase-gave-me-all-the-data-80e0e23b7250
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9597 (id 9597)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# 🕵️♂️ **The Unwanted Guest: How Misconfigured Firebase Gave Me All the Data** 📲🎁

Free [Link](/@iski/%EF%B8%8F-%EF%B8%8F-the-unwanted-guest-how-misconfigured-firebase-gave-me-all-the-data-80e0e23b7250?sk=f2ce9d303c89837c5c13c108ac76ed4a)🎈

Hey there!😁

*“I came looking for one param, and ended up as the admin of someone else’s database.”*

It all started like any other day: I was sipping chai, scrolling through HackerOne’s public reports, and getting rejected by LinkedIn job bots. But then… boom. My recon script pinged me with a juicy find. The bug gods were finally smiling. 😌🙏

So buckle up. Let me tell you how I, an unwanted guest, got full access to a company’s Firebase database — without even knocking.

# ☕ The Recon Phase: From Boring URLs to Database Doors

Like every bug bounty hunter worth their caffeine, I was running a mass recon:

- `waybackurls`
- `gau`
- `subfinder`
- `httpx`

Suddenly, I spotted something… different. Inside a `main.bundle.js` from a React app, I found this:
