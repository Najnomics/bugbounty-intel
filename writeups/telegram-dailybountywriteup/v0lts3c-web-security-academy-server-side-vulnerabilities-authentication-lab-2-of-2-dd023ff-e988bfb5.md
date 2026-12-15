# [Web Security Academy] — Server-Side Vulnerabilities / Authentication Lab 2 of 2

- **Source URL:** https://medium.com/@v0lts3c/web-security-academy-server-side-vulnerabilities-authentication-lab-2-of-2-dd023ff17bb4?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905182503/https://medium.com/@v0lts3c/web-security-academy-server-side-vulnerabilities-authentication-lab-2-of-2-dd023ff17bb4?source=rss------bug_bounty-5
- **Fetched:** 2026-12-15
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10546 (id 10546)
- **Method:** trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# \[Web Security Academy\] — Server-Side Vulnerabilities / Authentication Lab 2 of 2

## Authentication (2FA) Bypass

This article is part of my series on authentication vulnerabilities. Previously, I covered theory and demonstrated how username enumeration can be combined with brute force to compromise accounts. In this write-up, I’ll analyze another Web Security Academy lab that focuses on bypassing two-factor authentication (2FA). At the end, I’ll also provide a bug bounty style report.

## 🔗 Lab Link

## 🎯 Objective

This lab's two-factor authentication can be bypassed. You have already obtained a valid username and password, but do not have access to the user's 2FA verification code. To solve the lab, access Carlos's account page.

- Your credentials: \`wiener : peter\`
- Victim's credentials \`carlos : montoya\`

## 🧪 Step-by-Step Walkthrough

📸 Screenshot 1: Login as wiener

We start by logging in with the provided credentials \`wiener:peter\`. After entering the password, we are prompted to complete the second factor using a 2FA code received via email.

📸 Screenshot 2: 2FA verification page and Screenshot 2.1: working area

At this stage, the application expects us to enter the verification code. After enter code we get to the account’s working area. Notice that the URL contains a query parameter: \`/my-account?id=wiener\`.

We now try to log in as another user, \`carlos:montoya\`. Again, we are prompted to enter a 2FA code.

📸 Screenshot 4: Carlos

Instead of completing the 2FA challenge, we directly access \`/my-account?id=carlos\`. The server does not verify whether the 2FA step was completed, and we are logged in successfully as Carlos.

## 💡 Key Insight

The vulnerability exists because the application does not enforce server-side validation of the second authentication factor. The account page can be accessed directly by manipulating the \`id\` parameter, effectively bypassing 2FA.

## 📄 Bug Bounty-Style Report

🛠 Vulnerability: Two-Factor Authentication (2FA) Bypass via Direct URL Access


🔍 Affected Endpoint:

GET /my-account?id=\<username>


🧪 Steps to Reproduce:

1. Log in with any user credentials (e.g., \`wiener:peter\`).

2. Observe that after entering the password, the application prompts for a 2FA code.

3. Notice the account page is accessed via \`/my-account?id=\<username>\`.

4. Log in as another user (\`carlos:montoya\`).

5. When prompted for 2FA, skip it and directly navigate to \`/my-account?id=carlos\`.

6. The server grants access without verifying the second factor.


📌 Impact:

— 2FA protection can be completely bypassed.

— Attackers can gain access to arbitrary user accounts.

— Critical risk of account takeover.


✅ Recommendation:

— Enforce 2FA checks strictly on the server side.

— Ensure that access to sensitive resources requires confirmation that both authentication steps were completed.

— Do not rely on client-side or URL-based indicators of authentication state.

## ✅ Conclusion

This lab demonstrates how weak implementation of 2FA can make it trivial to bypass. Instead of verifying the second factor server-side, the application simply relies on direct access to \`/my-account\`. In the next articles, I’ll continue covering labs from Web Security Academy to explore more real-world flaws.

[👉 Previous: *Authentication Vulnerabilities: Theory*](https://web.archive.org/web/20250905182503/https://medium.com/@v0lts3c/web-security-academy-server-side-vulnerabilities-authentication-a6eefdcc58ff)

[👉 Previous: *Lab 1 of 2: Username Enumeration + Optimized Brute Force*](https://web.archive.org/web/20250905182503/https://medium.com/@v0lts3c/web-security-academy-server-side-vulnerabilities-authentication-lab-1-of-2-50f32c7df27a)
