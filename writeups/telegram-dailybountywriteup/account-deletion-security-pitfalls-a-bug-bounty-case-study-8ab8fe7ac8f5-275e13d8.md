# Account Deletion Security Pitfalls — A Bug Bounty Case Study

- **Source URL:** https://sohanxp56.medium.com/account-deletion-security-pitfalls-a-bug-bounty-case-study-8ab8fe7ac8f5?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260321171650/https://sohanxp56.medium.com/account-deletion-security-pitfalls-a-bug-bounty-case-study-8ab8fe7ac8f5
- **Fetched:** 2026-12-23
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10521 (id 10521)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Account Deletion Security Pitfalls — A Bug Bounty Case Study

## 📌 Overview

During an API security review, I encountered a design flaw in an account deletion process.

The API allowed accounts to be deleted by sending a single HTTP request containing only a **bearer token** — no secondary checks, no confirmation, and no recovery option.

While this example was discovered in a **sandbox environment**, it highlights a dangerous pattern that could cause severe damage in production systems.

🔍 Test Scenario Setup

To replicate the risk in a safe, controlled way, I created two test accounts:

Test User A — “victim”

Test User B — “attacker”

While reviewing the account deletion process for Test User A, I observed:

The request was a DELETE /user call (anonymized for safety).

No user ID was included in the request URL or body.

The action succeeded using only the bearer token tied to the account.

In the lab environment, swapping this token with another valid token instantly deleted the account linked to it — without any additional verification.

Why This Matters

If such a design flaw existed in a live production environment, it could lead to:

Account Takeover → Destruction — A stolen bearer token could wipe an account.

Targeted Denial of Service — Attackers could disable accounts at will.

Business Workflow Disruption — Automated systems relying on bearer tokens could be broken.

Lack of Visibility — Victims might never know why they lost access.

Potential Business Impact

Loss of customer trust due to unexpected account loss.

Permanent data loss affecting service integrity.

Regulatory risks under GDPR, CCPA, or similar laws.

Operational disruption if key accounts are deleted.

How to Prevent This

Require Identity Verification — Re-enter password or use MFA before deletion.

Validate the User ID — Ensure the authenticated user matches the account being deleted.

Use CSRF Protection — Prevent unauthorized deletion requests.

Add a Deletion Delay — Allow users to reverse deletion requests.

Send Alerts — Notify users when a deletion request is initiated.

If you found this useful, hit the 👏 button, share it with your fellow hunters, and follow me here so you don’t miss the next drop.

[https://x.com/Comrade\_proxy](https://x.com/Comrade_proxy) follow me
