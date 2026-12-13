# How I Found a Improper Input Validation in Minutes!

- **Source URL:** https://medium.com/@fuad_aliyev/how-i-found-a-bug-in-minutes-67b55c529ed9?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250822035006/https://medium.com/@fuad_aliyev/how-i-found-a-bug-in-minutes-67b55c529ed9
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9976 (id 9976)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How I Found a Improper Input Validation in Minutes!

Hi everyone!

Today, I’m sharing a bug that is very easy to find. While hunting I never use any tools even Burp Suit! let’s dive into it.

In site when users create an account they must choose a unique username. For example, if someone has already claimed “admin”, you can’t claim it again.

but in this case, I was able to claim it again. Let me explain! Let’s assume “admin” username was claimed by systems administrators. but as an attacker we want this username too.

During registration I entered “ admin” instead of “admin” and system perceived “ admin” as unclaimed

moreover, “ admin” looks exactly the same as “admin” in the site.

this bug occur so many problems such as Account impersonation, Reputation damage, Phishing attacks and etc.

I submitted report and triaged

(its a private program that is why I censored It)

Thank you for your time!
