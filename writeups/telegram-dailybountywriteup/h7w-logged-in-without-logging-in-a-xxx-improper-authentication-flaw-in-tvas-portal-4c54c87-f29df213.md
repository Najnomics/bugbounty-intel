# Logged in Without Logging In

- **Source URL:** https://medium.com/h7w/logged-in-without-logging-in-a-xxx-improper-authentication-flaw-in-tvas-portal-4c54c87bd512?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905123524/https://medium.com/h7w/logged-in-without-logging-in-a-xxx-improper-authentication-flaw-in-tvas-portal-4c54c87bd512?source=rss------bug_bounty-5
- **Fetched:** 2026-12-15
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9803 (id 9803)
- **Method:** trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# Logged in Without Logging In: A $xxx Improper Authentication Flaw in TVA’s Portal

## How Accessing Internal Pages Like ‘Reset Password’ and ‘Profile Info’ Didn’t Require a Login

### Intro

Sometimes, the most dangerous bugs aren’t flashy — they’re quiet oversights that leave doors open. Security researcher mohs3n uncovered one such issue in the Tennessee Valley Authority’s (TVA) portal: users were effectively logged in by default, allowing access to internal pages like profile information and password reset, without any authentication.

Let’s break down how this occurred, why it’s critical, and what other researchers can learn from it.

**TL;DR**


- Target: valleyconnect.tva.gov
- Vulnerability: Improper Authentication
- Exposed Endpoints:
- /customapi/v1/user/getbasicprofileinfo
- /customapi/v1/user/getuserfavorites
- Impact: Access to internal pages and sensitive functions without logging in
- Reported by: mohs3n
- Report ID: [2213337](https://web.archive.org/web/20250905123524/https://hackerone.com/reports/2213337)

**What Was the Bug?**
