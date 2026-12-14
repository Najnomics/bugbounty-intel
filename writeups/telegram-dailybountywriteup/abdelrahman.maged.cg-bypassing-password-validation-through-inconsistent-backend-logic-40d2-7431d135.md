# # Bypassing Password Validation Through Inconsistent Backend Logic

- **Source URL:** https://medium.com/@abdelrahman.maged.cg/bypassing-password-validation-through-inconsistent-backend-logic-40d246a0709f?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260505060343/https://medium.com/@abdelrahman.maged.cg/bypassing-password-validation-through-inconsistent-backend-logic-40d246a0709f
- **Fetched:** 2026-12-14
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/13476 (id 13476)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# # Bypassing Password Validation Through Inconsistent Backend Logic

While testing Plumsail authentication flow, I identified a business logic vulnerability caused by inconsistent password validation during user registration.

\## Overview

During the registration process, the application sends the user’s password to a dedicated API endpoint responsible for checking whether that password has already been used by another account.

The endpoint returned:

- true → Password already exists.
- \- false → Password not found.

At first glance, the mechanism appeared to work as intended. However, further testing revealed inconsistent behavior based on password length.

\## Discovery

When testing passwords with different lengths, the following behavior was observed:

- Passwords with 12 characters or fewer were validated correctly.
- \- Passwords with more than 12 characters bypassed the validation check.

This meant that if a password longer than 12 characters had already been used by an existing account, the validation endpoint incorrectly returned false, allowing the same password to be reused during registration.

\## Exploitation Scenario

The issue could be reproduced with the following steps:

1. Create a user account using a password longer than 12 characters.
2. 2\. Start a second registration session.
3. 3\. Intercept the password validation request sent to:

/api/account/password/check-common

4\. Submit the exact same password.

5\. Observe that the API incorrectly responds with false.

6\. Complete registration successfully.

7\. Authenticate successfully using both accounts with the same password.

\## Security Impact

This inconsistency introduces multiple security concerns:

- Bypass of intended password uniqueness enforcement
- \- Weakening of authentication integrity
- \- Exposure of password enumeration behavior
- \- Increased attack surface for credential-based attacks when chained with other weaknesses

\## Severity ( low - Medium )

Finally accepted as informative

Business logic vulnerabilities often hide in features that appear “secure by design.” In this case, a simple input-length inconsistency was enough to bypass an authentication control entirely.
