# 7 Realistic VAPT & Bug Bounty Triage Interview Questions (With Answers) Part 3

- **Source URL:** https://medium.com/@cybersenpai/7-realistic-vapt-bug-bounty-triage-interview-questions-with-answers-part-3-f441aaf28e40?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905083103/https://medium.com/@cybersenpai/7-realistic-vapt-bug-bounty-triage-interview-questions-with-answers-part-3-f441aaf28e40
- **Fetched:** 2026-12-12
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10885 (id 10885)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 7 Realistic VAPT & Bug Bounty Triage Interview Questions (With Answers) Part 3

Bug bounty hunters, product security analysts, and aspiring triagers often struggle with one thing: **thinking deeply about “why” a vulnerability exists** rather than just spotting it.

This post is the third in a running series where I share **scenario-based vulnerability questions**. If you missed them, check out:

[7 Realistic Vulnerability Scenarios, Part 1](/@cybersenpai/7-realistic-vapt-bug-bounty-triage-interview-questions-with-answers-feb735f2dcc6)

[7 More Vulnerability Scenarios, Part 2](/@cybersenpai/7-realistic-vapt-bug-bounty-triage-interview-questions-with-answers-part-2-9238b55f7af9)

Now let’s dive into the next set.

## 1. Forgotten Debug Endpoint

**Context:** A production API still responds to `/debug/info`.

**What could go wrong:** Leaks stack traces and system variables.

**Why exploitable:** Attackers gain environment details, tokens, and framework internals.

**Root cause:** Debug endpoints not disabled in production.

**Suggested fix:** Treat as **sensitive information disclosure** with possible privilege escalation impact.

## 2. Password Reset Link Reusable

**Context:** A reset token works multiple times within its validity window.

**What could go wrong:** An attacker who intercepts it can keep resetting the victim’s password.

**Why exploitable:** Token should be one-time use.

**Root cause:** Token not invalidated post-use.

**Suggested fix:** Report as **broken authentication** with high severity.

## 3. Client-Side Role Enforcement

**Context:** User role (admin/user) is stored in a JavaScript variable and enforced only on the client side.

**What could go wrong:** A normal user flips the variable and accesses admin features.

**Why exploitable:** No server-side authorization.

**Root cause:** Trusting the client for access control.

**Suggested fix:** Flag as **broken access control**.

## 4. Hidden Admin Panel

**Context:** An admin panel is hidden behind `/admin123/` with no authentication.

**What could go wrong:** Anyone who discovers it can manage content.

**Why exploitable:** “Security through obscurity” is not security.

**Root cause:** No authentication/authorization checks.

**Suggested fix:** Critical **broken access control** issue.

## 5. SSRF in File Upload

**Context:** Image upload fetches files from external URLs.

**What could go wrong:** Attacker fetches `http://169.254.169.254/latest/meta-data/`.

**Why exploitable:** Can read internal metadata services.

**Root cause:** Lack of URL validation.

**Suggested fix:** Report as **Server-Side Request Forgery (SSRF)**, high/critical severity.

## 6. Overly Permissive CORS Policy

**Context:** API uses `Access-Control-Allow-Origin: *`.

**What could go wrong:** Malicious sites can make authenticated requests on behalf of users.

**Why exploitable:** Misconfigured CORS exposes sensitive endpoints.

**Root cause:** Misapplied wildcard in CORS headers.

**Suggested fix:** Report as **CORS misconfiguration**.

## 7. Missing Rate Limiting on OTP

**Context:** OTP endpoint allows unlimited attempts.

**What could go wrong:** Attacker brute-forces OTP and compromises accounts.

**Why exploitable:** No brute-force protection.

**Root cause:** Absence of rate limiting.

**Suggested fix:** Report as **broken authentication** with serious account takeover risk.

## Final Thoughts

This was **Part 3** of the vulnerability scenario series. The goal is simple: help you sharpen triage and analysis thinking.

👉 Did you like these scenarios?

👉 Want me to continue this series with harder cases?

💬 Drop a comment below and let me know. Your feedback helps me decide what to post next!

Also, if you haven’t read the earlier ones yet:
