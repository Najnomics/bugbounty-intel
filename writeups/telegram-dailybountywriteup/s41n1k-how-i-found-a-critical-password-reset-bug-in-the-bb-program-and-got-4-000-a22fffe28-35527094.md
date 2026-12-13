# How I Found a Critical Password Reset Bug in the BB program(and Got $4,000)

- **Source URL:** https://medium.com/@s41n1k/how-i-found-a-critical-password-reset-bug-in-the-bb-program-and-got-4-000-a22fffe285e1?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250831145801/https://medium.com/@s41n1k/how-i-found-a-critical-password-reset-bug-in-the-bb-program-and-got-4-000-a22fffe285e1
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10733 (id 10733)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How I Found a Critical Password Reset Bug in the BB program(and Got $4,000)

As a bug bounty hunter, I often test mobile apps by routing traffic through [Burp Suite](https://portswigger.net/burp/documentation/desktop/mobile/config-android-device) to see how the backend APIs behave. One of my recent hunts led me to an interesting endpoint in the **BB Parents app** that turned into a serious vulnerability.

### Finding the Endpoint:

1. While testing the Android app, I noticed a request to this endpoint: [https://www.redact.com/parents/application/v4/admin](https://www.securly.com/parents/application/v4/admin)
2. Naturally, I decided to **fuzz the endpoint**. By appending random words and observing responses, I eventually discovered: [https://www.redact.com/parents/application/v4/admin/doRegistrationEntries](https://www.securly.com/parents/application/v4/admin/doRegistrationEntries)
3. At first glance, it looked like an endpoint for **new user registration**. I confirm that this use for new registration.

## The Bug:

Here’s where things got interesting.

This endpoint didn’t just allow new account creation — it also let me overwrite the password of **any existing account** without verifying if the email was already registered.

In simple terms:

- If a user already had an account, sending their email + a new password to this endpoint would reset their password.
- Their existing data and profile remained untouched; only the password changed.

That meant I could take over any parent’s account just by knowing their email address.

### Reproducing the Issue

The reproduction steps were very straightforward:

1. Intercept a request from the mobile app in Burp Suite and get the endpoint.
2. FUZZ THE endpoint \`[https://www.redact.com/parents/application/v4/admin/FUZZ\`](https://www.securly.com/parents/application/v4/admin/FUZZ`)
3. Modify the endpoint to: \`[https://www.redact.com](https://www.securly.com/parents/application/v4/admin/FUZZ`)/parents/application/v4/admin/doRegistrationEntries\`
4. When I hit the `Send` Button, Response said to `Only POST` request is allowed.
5. I switched to the post method and changed the header, `Content-Type: application/json` and got the are asking for two required parameters.

6\. Replace the email field with the victim’s email, and set any new password.

`{"email":"victim@example.com","password":"New@12345"}`
7\. The response came back with \`success: 1\`, and now I could log in to the victim’s account.

### Impact

This was a **critical authentication bypass**.

Any parent’s account could be hijacked with just their email address.

Considering that the Program is used for student safety, parent communication, and school monitoring, the impact was **very high**.

### Reporting & Reward

I reported the bug responsibly through the H1 BB program.

The team at Redact was very responsive, acknowledged the issue quickly, and fixed it.

As a token of appreciation, I received a **$4,000 reward** for this finding.

### Key Takeaways

*Always fuzz API endpoints — hidden functions often reveal themselves this way.*

*Registration endpoints can sometimes double as password reset mechanisms.*

*Simple parameter manipulation (like email + password) can lead to critical account takeover issues.*

*Always report responsibly so that users stay protected.*


*Happy Hunting*

*—* 

#bug-bounty #write-up
