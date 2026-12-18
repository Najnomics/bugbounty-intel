# 6 Burp Suite Tips & Tricks

- **Source URL:** https://infosecwriteups.com/6-burp-suite-tips-tricks-60592cf843ba?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250512183421/https://infosecwriteups.com/6-burp-suite-tips-tricks-60592cf843ba
- **Fetched:** 2026-12-18
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/2244 (id 2244)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# 6 Burp Suite Tips & Tricks

## Turbocharge your web application security testing, bug bounty hunting, and pentesting with these essential Burp Suite configuration hacks

Welcome, fellow hacking enthusiasts! Today, we’re diving deep into the world of **Burp Suite**, the popular web security testing tool, to help you supercharge your workflow. Let’s get started!

# 1. Disable Interception at the Start 🚫

Ever fired up Burp Suite, all geared up to hack away, but somehow, it just doesn’t seem to cooperate? Until it dawns on you: **Intercept enabled!** 🤦

Never waste time wondering again by **disabling Intercept** on start-up under `Settings -> Tools -> Proxy -> Disable interception`.

# 2. Filter Your Proxy: Show Only In-Scope Items 📄

To avoid getting bogged down with irrelevant data, head over to `Proxy -> HTTP History -> Filter`. Apply these filters to keep your HTTP history clean and focused:

- Hide these file types: `gif,jpg,png,css,woff,woff2,svg,mp4,map`
