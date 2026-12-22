# How to Detect API Keys and Secrets Hiding in a Web Application

- **Source URL:** https://medium.com/@aviwolicki/how-to-detect-api-keys-and-secrets-hiding-in-a-web-application-8470945c229d?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250324174411/https://medium.com/@aviwolicki/how-to-detect-api-keys-and-secrets-hiding-in-a-web-application-8470945c229d
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9156 (id 9156)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
When you load a login page, you might think you’re seeing just a simple form asking for a username and password. But in modern web applications — especially Single Page Applications (SPAs) — the login page is often **just the tip of the iceberg**.

# The Problem: Login Pages Aren’t Security Boundaries

Many developers forget that the browser loads **most of the app’s scripts** even on the login screen. That means while users see a form, the entire JavaScript bundle (which might include sensitive information) is already sitting in their browser — ready for inspection.

This creates a hidden risk:

✅ API keys hardcoded into JavaScript

✅ Internal service URLs or IP addresses

✅ Developer emails or environment variables

✅ Third-party keys that should be private

Attackers know this and routinely scrape login pages looking for these kinds of exposed secrets.

# How to Detect Secrets on Login Pages

Manual scanning can be annoying. That’s why there are tools like [**secrets.tools**](https://secrets.tools) to do the following automaticlly:

✅ Loads a login page

✅ Crawls all accessible scripts

✅ Automatically scans for API keys, URLs, IPs, and emails

**You can try it here:** [https://secrets.tools](https://secrets.tools)

Here is an example of an anlyzed website and the results:

# Conclusion

Exposing secrets in frontend code is a **silent risk** — it won’t show up in a typical bug bounty test or pen test unless someone looks manually. But once exposed, API keys can be used immediately.

Here’s what you can do to better protect a web application:

- Keep secrets server-side

- Use environment variables properly in your build process

- Regularly scan your production app for exposed secrets

Remember: **Login pages don’t protect your frontend code — they just hide it behind a form.**
