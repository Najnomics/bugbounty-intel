# escalating rxss with httponly samesite session cookies a1ba3b9e50c1

- **Source URL:** https://medium.com/@dhakatedeep909/escalating-rxss-with-httponly-samesite-session-cookies-a1ba3b9e50c1?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20241109190502/https://medium.com/@dhakatedeep909/escalating-rxss-with-httponly-samesite-session-cookies-a1ba3b9e50c1
- **Fetched:** 2026-12-24
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7812 (id 7812)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
**Escalating RXSS with HttpOnly SameSite Session Cookies 🍪🚀**

Recently, I found a reflected XSS (RXSS) bug 🪲 on a well-known API documentation platform. Here’s how I escalated this bug to high severity, leading to an **admin account takeover** 🔓.

**Overview:** The application used a `GET` `redirect` parameter that was only partially sanitized, allowing an attacker to escape it using `"`. Since the input parameter was hidden 🕵️ and the body had an `onload` listener that auto-submitted the form 📤, crafting a payload was tricky. Here’s the payload that worked for me(only works for chromium based browsers):

`a" oncontentvisibilityautochange="alert(1)" style="content-visibility: auto`
The next challenge was to work around the session cookies marked with `HttpOnly` and `SameSite` 🔒. After some enumeration 🧑💻, I discovered multiple same-site endpoints for updating user and project settings. By crafting a `fetch` request to the email change endpoint and including the `XSRF` token from the cookies 🍪, I achieved account takeover! 🎉

Hope this helps other researchers! 🔍✨ Happy hunting! 🕵️♂️
