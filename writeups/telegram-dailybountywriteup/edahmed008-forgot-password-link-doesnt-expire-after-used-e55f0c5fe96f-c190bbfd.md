# Forgot password link doesn’t expire after used.

- **Source URL:** https://medium.com/@edahmed008/forgot-password-link-doesnt-expire-after-used-e55f0c5fe96f?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251010100616/https://medium.com/@edahmed008/forgot-password-link-doesnt-expire-after-used-e55f0c5fe96f
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11170 (id 11170)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Forgot password link doesn’t expire after used.

## “سُبْحَانَكَ لا عِلْمَ لَنَا إِلَّا مَا عَلَّمْتَنَا إِنَّكَ أَنْتَ الْعَلِيمُ الْحَكِيمُ”

Hello, I’m Ahmed Mahmoud.

I work as a penetration tester on HackerOne.

In this write-up, I’ll share how I discovered a **replayable password reset token vulnerability,** which allowed reusing the same reset link multiple times — potentially leading to **account takeover**.

### Overview of the Vulnerability :

Normally, when you reset your password, the reset link (or token) should be **valid only once**.

After you use it to change your password, it should immediately become invalid.

However, during my testing, I found that the password reset link remains active even **after it has been used successfully** — meaning that **anyone with access to the same link can reuse it to change the password again.**

### Scenario Example :

1. A user receives a password reset email and uses the link to change their password.
2. Later, someone else finds that same reset link (through email compromise, referrer leakage, or shared browser history).
3. Surprisingly — that old link still works, allowing the attacker to set a **new password** again, taking full control of the victim’s account.

### Steps to Reproduce :

1. Go to the **“Forgot password”** page, Request a password reset for an existing account.

2\. Receive the password reset email and open the link provided.

3\. Set a new password — everything works as expected.

4\. **Reuse the same reset link** again in a new browser or private tab.

5.Observe that the link **still allows setting a new password.**

Repeat the process multiple times — the link remains valid

### Impact :

1. An attacker who obtains the reset link (email compromise, referer leakage, shared browser history, etc.) can take over the account and reuse the token multiple times.
2. Even after the legitimate user changes their password, the attacker can **reuse the same link** to reset it again.

### Recommended Fixes :

1. Make reset tokens single-use — revoke a token upon first successful use.
2. Invalidate all active sessions after a password change.
3. Shorten token validity where possible and add rate-limiting to reset requests.

### Final Note

Not all impactful vulnerabilities involve injections or XSS.

Sometimes, it’s a simple **logic flaw** — like forgetting to revoke a token — that can completely compromise account security.

A single reusable reset link can turn a simple convenience feature into a full **account takeover vector**.
