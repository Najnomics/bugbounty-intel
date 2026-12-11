# Subdomain Takeover

- **Source URL:** https://ehteshamulhaq198.medium.com/subdomain-takeover-my-450-win-how-you-can-do-it-too-3337ca0513b6?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250511214350/https://ehteshamulhaq198.medium.com/subdomain-takeover-my-450-win-how-you-can-do-it-too-3337ca0513b6
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9552 (id 9552)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# Subdomain Takeover: My $450 Win & How You Can Do It Too

Free Article Link: [Click for free!](/subdomain-takeover-my-450-win-how-you-can-do-it-too-3337ca0513b6?sk=4c43e57739e91f66d224ae6c484fb784)

# What is Subdomain Takeover?

Subdomain takeover is a vulnerability that occurs when a subdomain (like `app.target.com`) points to a third-party service (e.g., Vercel, GitHub, Heroku), but that service is no longer in use or claimed. If the DNS entry still points to that service, an attacker can claim it and host content under the victim's domain — perfect for phishing, impersonation, and other malicious activities.

# My Discovery: `sportsbook.target.com`

While casually hunting, I came across an interesting subdomain: `sportsbook.target.com`. On visiting it, it redirected me to `dev-app.target.sh`. But instead of a proper response, I was greeted with a Vercel error message — the type you see when a project is unclaimed.

🔍 **The CNAME was still active, but the Vercel project was deleted. Jackpot.**

This meant I could go to Vercel, claim the project name `dev-app.target.sh`, and Vercel would happily point that back to `sportsbook.target.com`. Just like that, I could host whatever I wanted — even a login page to phish users. A classic subdomain takeover.
