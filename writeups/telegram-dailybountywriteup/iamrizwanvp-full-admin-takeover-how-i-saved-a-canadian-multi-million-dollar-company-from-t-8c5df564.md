# How I Saved a Canadian Multi-Million Dollar Company from Total Compromise

- **Source URL:** https://medium.com/@iamrizwanvp/full-admin-takeover-how-i-saved-a-canadian-multi-million-dollar-company-from-total-compromise-209f3f1d26b7?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251127021451/https://medium.com/@iamrizwanvp/full-admin-takeover-how-i-saved-a-canadian-multi-million-dollar-company-from-total-compromise-209f3f1d26b7
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11675 (id 11675)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Full Admin Takeover: How I Saved a Canadian Multi-Million Dollar Company from Total Compromise

I’ve been doing security research for a few years now, mostly focusing on APIs, production systems, and building automation tools to scan large sets of domains. Since I work independently, I rely heavily on my own scripts, so debugging them is a regular part of my day.

While testing one of these scripts, I ended up discovering something far bigger than the small issues I usually expect. I found **two separate critical vulnerabilities** inside the infrastructure of a Canadian multi-million-dollar company (name redacted).

Combined, these issues allowed:

- full admin takeover
- complete data exposure
- privilege escalation
- destructive operations
- all with zero authentication

This turned out to be **one of the biggest findings of my career**.

Here’s how everything unfolded.

## How It Started

I was running a permutation-based script to detect hidden or internal subdomains. One subdomain stood out:

`api.report.[REDACTED].com`
It looked like an internal API domain, so I checked it manually. I then looked for Swagger documentation — and it was open to the public.

Inside the Swagger page was a huge list of internal endpoints. Some required authentication, but many didn’t. A few authenticated endpoints were related to database backups, which made the situation even more sensitive.

I extracted all endpoints that required no authentication and tested them carefully.

That’s when the real problem started to appear.

## Vulnerability #1 — Unauthenticated Admin API

One of the unauthenticated endpoints returned internal data immediately. No login, no API key, nothing.

This API exposed:

- all admin users
- names and emails
- roles
- admin accounts
- admin passwords

And it also allowed admin-level actions:

- **DELETE /users/{id}** — delete any user
- **PUT /users/{id}** — modify any account
- **DELETE /roles/{id}** — remove internal roles
- **GET /roles** — view all permission groups

This was a complete breakdown of authentication and authorization.

An attacker could:

- take over accounts
- remove all admins
- break the role system
- shut down parts of the platform

This alone was critical.

But something even more dangerous was waiting.

## Vulnerability #2 — Chatbot Admin Console Takeover

While mapping other assets, I discovered a staging subdomain:

`staging.chat.[REDACTED].com`
At first, I thought it was just a normal staging environment. Nothing looked special. I opened the login page, checked the functionality — it seemed simple.

Then I inspected the page source.

Inside the HTML, I found the **admin username and password hard-coded directly into the login form**.

The credentials were visible as plain text.

So I tested them on staging. They worked.

I was able to log in, read conversations, create accounts, delete users, modify settings — everything I thought that was part of staging, not production level.

At this point I thought:

**“If staging has hard-coded credentials, maybe production uses the same ones?”**

I checked the production chatbot domain:

`chat.[REDACTED].com`
I entered the same staging credentials.

They worked on production too.

This meant anyone with that URL could fully take over the live chatbot system by simply viewing the page source on staging.

This included:

- reading all chat history
- seeing customer messages
- viewing agent replies
- accessing timestamps and IDs
- creating new admin accounts
- deleting admins
- editing permissions
- gaining permanent access

This was a classic case of developers forgetting to isolate staging from production — and leaving staging credentials active in the live environment.

Together with the unauthenticated API flaw, this opened the door to a complete takeover of the company’s internal systems.

## Impact

If someone malicious had found these issues, they could have:

- fully controlled both systems
- read sensitive internal and customer conversations
- created long-term admin access
- deleted or altered accounts
- destroyed permission structures

This was easily one of the most serious real-world vulnerabilities I’ve found so far.

## Responsible Disclosure

The company didn’t have a bug bounty program.

It was a **responsible disclosure case**, so I handled it carefully.

Both vulnerabilities were fixed properly and they give a thanks to me :(.
