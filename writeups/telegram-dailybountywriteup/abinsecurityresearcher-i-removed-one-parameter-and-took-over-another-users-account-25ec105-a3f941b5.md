# I Removed One Parameter… and Took Over Another User’s Account ($3000 — $10,000)

- **Source URL:** https://medium.com/@abinsecurityresearcher/i-removed-one-parameter-and-took-over-another-users-account-25ec1052c6ac?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260713094909/https://medium.com/@abinsecurityresearcher/i-removed-one-parameter-and-took-over-another-users-account-25ec1052c6ac
- **Fetched:** 2026-12-14
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/14363 (id 14363)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# I Removed One Parameter… and Took Over Another User’s Account ($3000 — $10,000)

**Impact — Critical**

**CVSS v3.1 Score — 9.8**

## Summary

Password reset functionality is one of the most security-critical features of any web application. Even if the authentication mechanism is implemented correctly, a flaw in the password reset workflow can allow attackers to completely compromise user accounts.

During a recent security assessment, I discovered a server-side validation issue in the password reset API. Although the application required a verification code through the user interface, the backend failed to enforce the same validation. As a result, an attacker could change another user’s password simply by knowing the victim’s email address and user ID.

I discovered this vulnerability while assessing a web application. I cannot disclose the website name as the issue has been responsibly reported and fixed, and I prefer not to reveal domain-specific details for security reasons. To demonstrate the vulnerability safely, I recreated a similar scenario in a controlled local environment.


## Understanding the Password Reset Workflow

The intended password reset process was designed as follows:

1. The user clicks **Forgot Password**.
2. The user enters their registered email address.
3. The application sends a password reset email.
4. The email contains a unique password reset link.
5. Clicking the link automatically inserts a `verificationCode` into the password reset page.
6. The user enters a new password.
7. The application validates the verification code before updating the password.

This workflow appears secure because the verification code acts as proof that the user owns the registered email address.

While intercepting the request, I observed how the backend API handled the password reset process.

The `verificationCode` should be mandatory because it is generated only after the user receives the password reset email.

My initial attempt to bypass this validation was to retain the original `verificationCode` while modifying the `email` and `userId` to those of another user. However, the request failed because the verification code was correctly bound to the original user's account.

I then removed the entire `verificationCode` parameter from the API request, as shown below.

The password was still updated successfully. To confirm the vulnerability, I logged in using the newly set password, and the login was successful.

At this point, I wondered how the application determined which user’s password to update without validating the `verificationCode`. Since the API accepted only the `email` and `userId`, I suspected that the backend was relying solely on these user-supplied parameters.

To verify my assumption, I replaced the `email` and `userId` with those of another user and sent the request again. Surprisingly, the server accepted the request and updated the other user's password as well. I was then able to log in to that account using the newly assigned password, confirming a complete account takeover.

You might be wondering why this vulnerability is considered **critical**.

The reason is that the application exposed other users’ email addresses and user IDs through a separate API endpoint. Although the user interface displayed only usernames, the underlying API responses revealed the associated `email` and `userId` values. By combining this information disclosure with the missing server-side validation in the password reset API, it became possible to reset the password of any user whose identifiers were exposed, resulting in a critical Account Takeover (ATO) vulnerability.

## Impact:

- Account Takeover (ATO)
- Unauthorized Password Reset
- Unauthorized Access to User Accounts
- Exposure of Sensitive User Information
- Potential Privilege Escalation (if privileged accounts are targeted)

## Recommendations:

- Enforce server-side validation of the `verificationCode` parameter.
- Reject password reset requests when the verification code is missing, invalid, or expired.
- Bind each verification code to the intended user account and email address.
- Ensure verification codes are single-use and expire after a short duration.
- Never trust client-supplied identifiers such as `email` or `userId` without validating ownership on the server.

## Conclusion:

Password reset functionality is often considered a secondary feature compared to authentication, but in reality it is another authentication mechanism. Any weakness in this workflow can completely undermine an application’s security model.

In this case, the frontend correctly enforced the presence of a verification code, creating the impression of a secure implementation. However, because the backend failed to validate the same requirement, the entire password reset process could be bypassed. By combining this flaw with another API that exposed users’ email addresses and user IDs, it became possible to reset another user’s password and achieve full account takeover.

This vulnerability serves as a reminder that security controls implemented only on the client side should never be trusted. Every security-critical validation especially those involving authentication and password reset mechanisms must be enforced on the server. A single missing validation can turn an otherwise secure workflow into a critical vulnerability.
