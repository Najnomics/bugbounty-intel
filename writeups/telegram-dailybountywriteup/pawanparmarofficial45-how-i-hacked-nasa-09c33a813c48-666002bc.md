# How I Hacked NASA

- **Source URL:** https://medium.com/@pawanparmarofficial45/how-i-hacked-nasa-09c33a813c48?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251105123348/https://medium.com/@pawanparmarofficial45/how-i-hacked-nasa-09c33a813c48
- **Fetched:** 2026-12-12
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11565 (id 11565)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How I Hacked NASA

How I Found a Bug at NASA — and Got an LOR for It

People love dramatic titles — “I hacked NASA” sounds like clickbait — but the truth is much more boring and, honestly, a lot more satisfying: curiosity, patience, and responsible disclosure. Over 15 days I went from casual recon to a formal Letter of Recognition (LOR) from NASA after reporting multiple issues. Below I tell the story, what I learned, and what worked and what didn’t.

My first few findings were informational and one P3 :

- **Exposed Google Maps API key** — leaked in a public artifact; reported as actionable.
- **phpinfo()**
 **page disclosure** — server configuration exposed in plain sight.
- **P3 information disclosure** — accepted, but later marked duplicate.

Small wins like these were motivating. The duplicate taught me that the security community often overlaps — don’t be discouraged.

I discovered a previously untested subdomain I’ll call it `sub.sub.nasa.gov`. Surface area looked small but interesting: several endpoints and a mix of public and admin functionality.

I ran passive recon, a nuclei scan, then moved to manual checks when the automated tools returned nothing conclusive.

A directory brute force revealed an endpoint (`/batwiki/`) that hosted many features. While admin features were gated, there was a **public signup** flow:

- The signup accepted extremely weak passwords — even single‑character values.

I reported the weak password policy as my first finding on that subdomain.

Because the login used username instead of email I tried XSS and SQL injection payloads in the username field. I saw a browser alert popup — a classic sign of reflected input executing in the client context.

I inspected the login request and noticed the endpoint accepted both POST and GET. By switching a POST to GET in a local testing environment, I found a way the payload could be delivered via a URL. That meant an attacker might craft a link that, if clicked by an authenticated user, would execute script in their session.

I carefully validated the issue without exposing cookies or secrets — screenshots and step‑by‑step reproduction were enough for triage.

I filed two reports for the subdomain:

1. **Weak password policy** — P4 depending on scope; included remediation (enforce complexity, rate‑limit, and lockout).
2. XSS — P3 — documented with safe PoC screenshots and precise reproduction steps.

Triage outcomes can surprise you: the password policy bug got the expected triage, but the XSS was classified as informational .

Don’t take triage decisions personally; take them as learning.

now i will tell you further process of NO Password Policy Bug

Bug submitted — 07 Oct 2025

Triaged — 08 Oct 2025

Accepted and Unresolved — 09 Oct 2025

Resolved and Got LOR — 22 Oct 2025
