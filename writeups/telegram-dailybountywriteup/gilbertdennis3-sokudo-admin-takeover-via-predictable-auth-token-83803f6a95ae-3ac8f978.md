# Sokudo

- **Source URL:** https://medium.com/@gilbertdennis3/sokudo-admin-takeover-via-predictable-auth-token-83803f6a95ae?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260509000438/https://medium.com/@gilbertdennis3/sokudo-admin-takeover-via-predictable-auth-token-83803f6a95ae
- **Fetched:** 2026-12-14
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/13513 (id 13513)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Sokudo: Admin Takeover via Predictable Auth Token

**Platform:** BugForge 

**Category:** Broken Access Control / Insecure Authentication

**Date:** May 8, 2026

## Objective

Escalate privileges from a regular user to admin by exploiting a weak token generation mechanism.

## Recon

Logged in as a regular user and explored the app. The Stats page had a public leaderboard showing all users and their **last login timestamps** — including the admin.

While intercepting traffic in Burp Suite, I noticed my Bearer token looked very familiar:

Authorization: Bearer 20260508202724

Compared it to my `last_login` from the API response:

“last\_login”: “2026–05–08T20:27:24.290Z”

**The token was just my login timestamp in YYYYMMDDHHMMSS format. No signing. No randomness.**

## Exploitation

**Step 1 — Craft the admin token**

The admin’s `last_login` from the leaderboard: `2026-05-08T20:26:30.397Z`

Converted: `Bearer 20260508202630`

**Step 2 — Discover admin endpoints**

Used an endpoint finder tool to enumerate hidden routes. Found /api/admin/users and /api/admin/sessions.

**Step 3 — Access admin API**

Sent `GET /api/admin/users` with the crafted admin token in Burp Repeater.

**Response: 200 OK** — returned full user list with emails, roles, and PII.

Flag returned at the bottom of the response:

flag: bug{HfKPI5g8uAZZHkWRjOASXTU72zfwNsXu}

## What Didn’t Work

- Accessing `/api/admin/users` with my regular token → 403
- Using a slightly wrong timestamp → 401 (confirmed exact matching)

## Key Takeaway

Tokens must be **random and cryptographically signed** — never derived from observable data like login timestamps. Endpoint-level access control is useless when the token itself is broken.

**OWASP:** A01 Broken Access Control · A07 Identification & Authentication Failures
