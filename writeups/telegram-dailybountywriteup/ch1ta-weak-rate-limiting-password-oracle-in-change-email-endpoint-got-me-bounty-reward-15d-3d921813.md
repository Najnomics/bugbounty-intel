# Weak Rate Limiting & Password Oracle in Change Email Endpoint Got me bounty reward.

- **Source URL:** https://medium.com/@ch1ta/weak-rate-limiting-password-oracle-in-change-email-endpoint-got-me-bounty-reward-15de040a656f?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250828101719/https://medium.com/@ch1ta/weak-rate-limiting-password-oracle-in-change-email-endpoint-got-me-bounty-reward-15de040a656f
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10817 (id 10817)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Weak Rate Limiting & Password Oracle in Change Email Endpoint Got me bounty reward.

While bug bounty hunting, not every vulnerability you find will be a flashy RCE or a zero-day. Sometimes, even “basic” bugs can have **real security implications** — and they’re absolutely worth reporting.

Recently, I found a vulnerability in t**arget.com’s** platform that demonstrated this perfectly.

## **Summary**

During my testing, I identified that the **Change Email** functionality on Target.com allowed brute force attempts to verify a user’s password. Combined with **weak rate limiting** and distinct error messages, this created a **password oracle** — allowing attackers to confirm valid passwords with enough attempts.

This was a straightforward bug, but its **impact was significant**:

- Possible **account takeover** if an attacker had a stolen session.
- Potential for **credential verification** that could aid phishing or stuffing campaigns.
- Risk of **email hijacking** and locking out legitimate users.

## Vulnerability Details

**Endpoint Tested:**

Authenticated Account Settings → Change Email API

**Behavior Observed:**

- **Incorrect password:** Response returned `{"error":"Bad credentials"}`
- **Correct password (after \~10k attempts):** Response returned `{"error":"You have been rate limited. Please try again later or contact support."}`

The **distinct responses** made it possible to tell when the correct password was guessed, effectively making this a password oracle.

Combined with **lenient rate limiting**, an attacker with a **valid session token** could:

1. Confirm correct passwords for a given account.
2. Change the email to their own address.
3. Lock out the actual user and take over the account.

## Suggested Fixes

I recommended:

- Implementing **uniform error messages** for failed password verification.
- Applying **strict rate limiting** (per IP and per account) on this endpoint, similar to login.
- Adding **CAPTCHA** or other friction after multiple failed attempts.
- Revalidating sensitive changes with **2FA or email confirmation**.

## 💰 Reward

For this submission, I received a **bounty of ₹2700 (\~$32)**. Not bad for a straightforward vulnerability that’s easy to miss!

## Key Takeaways

- Not every bug needs to be a “critical” finding to add value. Even simple issues, if chained with other weaknesses, can become **powerful attack vectors**.
- Always look for **inconsistencies in responses** — they often leak useful information to attackers.
- Responsible disclosure not only helps secure platforms but also builds trust between researchers and companies.
