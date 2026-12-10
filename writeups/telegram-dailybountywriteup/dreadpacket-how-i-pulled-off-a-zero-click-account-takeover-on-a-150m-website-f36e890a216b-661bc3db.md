# How I Pulled Off a Zero-Click Account Takeover on a $150M Website

- **Source URL:** https://medium.com/@dreadpacket/how-i-pulled-off-a-zero-click-account-takeover-on-a-150m-website-f36e890a216b
- **Fetched from:** https://medium.com/feed/@dreadpacket
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15041 (id 15041)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
### About Me

Hello, I’m DREADPACKET I’m a cybersecurity specialist with a focus on web application penetration testing. My work involves identifying vulnerabilities, improving security, and staying ahead of emerging cyber threats.

### My Journey

Hello guys,

While testing a production website with an estimated $150 million in annual revenue

I decided to review the **password reset system**.

I created a normal account and noticed that each user was assigned a **sequential numeric account ID**.

For example, my account ID was: 9546525

By increasing and decreasing the account number in the **Forgot Password (by Account ID)** flow, I was able to access other users’ reset processes, confirming an **IDOR (Insecure Direct Object Reference)** vulnerability.

### Password Reset Flow

The platform allowed password resets using:

Account Id

Using the Account ID option, I was able to target **any user** simply by changing the numeric value.

### OTP Verification Request

During the reset process, the following request was sent:

POST /authentication/login?handler=VerifyCode HTTP/2

code=1111

The server responded:

```
{
  "redirectUrl": "",
  "errorMessage": "The verification code you entered is not valid.",
  "success": false,
  "result": 0,
  "resultCode": 0
}
```
### Response Manipulation (Logic Flaw)

The application relied on the client-side success value.

By modifying:

"success": false

to:

"success": true

the system accepted the verification and allowed me to proceed to the password reset page.

No valid OTP was required.

### Zero‑Click Account Takeover

By chaining the **IDOR vulnerability** with the **OTP logic flaw**, I was able to:

- Reset any user’s password
- Log in as any account
- Fully take over user profiles

This required **no interaction from the victim**, making it a **zero‑click Account Takeover**.

### Impact

This issue allowed full account compromise across the platform and posed a serious risk to:

- User data
- Account security
- Business trust

Because the website generates around **$150 million in revenue**, the potential damage was extremely high.

### Responsible Disclosure

I documented the vulnerability with screenshots and network logs and reported it responsibly to the company so they could fix the issue.

### Final Result

The issue was validated and resolved.

For this discovery, I received a **$4,000 reward**.

### Contact

If you’d like to connect or learn more about my work, you can reach me at:
