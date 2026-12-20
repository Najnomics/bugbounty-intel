# The Leaky Bucket Bug

- **Source URL:** https://medium.com/@RaunakGupta1922/the-leaky-bucket-bug-aa725b031cc5?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250912062849/https://medium.com/@RaunakGupta1922/the-leaky-bucket-bug-aa725b031cc5
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10936 (id 10936)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# The Leaky Bucket Bug

## My Introduction

Hiyya, I am Raunak Gupta, a Security Researcher and Bug Bounty Hunter for fun and profit.

*All sensitive data is blurred due to privacy reasons.*


## Target Overview

Target Overview is not relevant to this bug, as it was discovered while testing static resources on the application.

## Now Main Story

While casually testing some endpoints, I came across a file hosted on the domain `redacted.com`.

The file was being served from an Amazon S3 bucket, but when I accessed it directly, I got a simple **Access Denied** error. Nothing unusual at this point.

Out of curiosity, I appended a `jsessionid` parameter to the request. Surprisingly, the response was totally different this time. Instead of a plain denial, the request triggered Amazon’s Signature V4 signing process, and since the signature didn’t match, the error message revealed a lot more details than expected.

The verbose XML response exposed:

- The **AWS Access Key ID** (partially).
- The **Signing algorithm** being used.
- The **Region** (`us-east-1`).
- Most importantly, the **S3 bucket name** → `redacted-www-live`.

appended a jsessionid parameter to the request.

Instead of a simple denial, the backend (or proxy in front of S3) tried to sign the request using AWS Signature v4.

Since my jsessionid didn’t match what the app expected, the request failed with SignatureDoesNotMatch.

But this failure returned debugging details in the XML error:

AWSAccessKeyId (partially exposed).

The StringToSign and CanonicalRequest (shows signing process).

The Host header → XXXXXXXXX.s3.amazonaws.com.

→ This directly leaks the S3 bucket name (XXXXXXXX).

## Why This Matters

Normally, users should only see a plain access denied message. But due to this misconfiguration, just appending a parameter (`jsessionid`) forced the backend to handle the request differently and leak internal AWS storage details.

This might not directly allow full compromise, but such information disclosure is very useful for attackers during reconnaissance and can help in chaining bigger bugs like bucket takeover or privilege escalation.

## Learnings

1. Never rely on default error handling for signed requests.
2. Always sanitize and restrict error messages exposed to end users.
3. Even a simple parameter change can reveal critical internal details.

## Connect with me

LinkedIn: [https://www.linkedin.com/in/raunak-gupta-772408255/](https://www.linkedin.com/in/raunak-gupta-772408255/?utm_source=chatgpt.com)

My Discord server: [https://discord.gg/8SSx5Ma9ve](https://discord.gg/8SSx5Ma9ve?utm_source=chatgpt.com)

My YouTube Channel: [https://www.youtube.com/@BiscuitSecurity/featured](https://www.youtube.com/@BiscuitSecurity/featured?utm_source=chatgpt.com)
