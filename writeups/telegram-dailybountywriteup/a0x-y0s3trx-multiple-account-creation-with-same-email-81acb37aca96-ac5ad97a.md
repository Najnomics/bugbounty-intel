# Multiple Account Creation with Same Email

- **Source URL:** https://medium.com/@A0X-Y0S3TRX/multiple-account-creation-with-same-email-81acb37aca96?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250501131558/https://medium.com/@A0X-Y0S3TRX/multiple-account-creation-with-same-email-81acb37aca96
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9041 (id 9041)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Multiple Account Creation with Same Email

*السلام عليكم ورحمه الله وبركاته*


*Hello Hacker’s, I’m Yousef (A0X-Y0S3TRX)*


**I’ve found a vulnerability in your account registration process that allows creating multiple accounts with the same email address, which goes against your company policy stating that each email should be tied to only one account. Here’s how it works and how it impacts the system!**


**The registration system fails to enforce email uniqueness during account creation if the first account isn’t activated. An attacker can register an account with an email, skip the activation step (via email token), and then create another account with the same email. The system accepts the second registration without throwing an error. Once both accounts are activated, it causes database inconsistencies, forcing users to log in with usernames instead of emails, despite the site allowing email-based logins.**

## Steps to Reproduce:

**1- Go to the registration page of \[target-domain\].**

**2- Create an account using your email (e.g., test@example.com) and complete the signup process.**

**3- Do not activate the account using the token sent to your email.**

**4- Return to the registration page and create another account using the same email (test@example.com).**

Observe that the system accepts the second registration without displaying an error (e.g., “Email already in use”).


— — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — —

**Now, activate both accounts by clicking the activation links from the emails.**

- ***Result: After activating both, login with email fails or prompts for username, despite email login being an advertised feature.***
- **Try signing in with the email (test@example.com). The system will fail or require you to sign in with the username only, showing a database issue.**

*Impact >>*

*Policy Violation: This breaks the company’s rule of one account per email, allowing duplicate accounts.*

*Database Integrity: Multiple accounts with the same email create conflicts in the database, disrupting the email login feature and forcing username-only login.*

*User Experience: Users expecting to sign in with their email (as advertised) will face issues, needing to use usernames instead.*

*Potential Abuse: Attackers could exploit this to create multiple accounts for spamming,*


**Unfortunately, the vulnerability turned out to be a duplicate, meaning someone else reported it before me, but I wanted to explain the scenario to you guys so you can benefit from how I found it!**

**Page FB — My Personal Account — Linked-in**

*إن أحسنت فمن الله، وإن أسأت فمن نفسي والشيطان*

السلام عليكم ورحمه الله وبركاته
