# ‍♂️Unauthenticated Account Enumeration and Login Metadata Disclosure via Login Hint Endpoint

- **Source URL:** https://medium.com/@0xMo7areb/%EF%B8%8Funauthenticated-account-enumeration-and-login-metadata-disclosure-via-login-hint-endpoint-55ebd1235e37?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260519134639/https://medium.com/@0xMo7areb/%EF%B8%8Funauthenticated-account-enumeration-and-login-metadata-disclosure-via-login-hint-endpoint-55ebd1235e37
- **Fetched:** 2026-12-14
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/13537 (id 13537)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 🤦♂️Unauthenticated Account Enumeration and Login Metadata Disclosure via Login Hint Endpoint

## ***الحمد لله الذي عَلَّمَ بالقلم.. عَلَّمَ الإنسانَ ما لم يَعْلَم والصلاةُ والسلامُ على خيرِ مُعَلِّمي الناسِ الخير محمد أما بعد***

## Let’s Dive into Today’s Simple Bug

During **API testing**, I found an unauthenticated endpoint that **leaks account existence and authentication details**. This allows user enumeration and exposes sensitive login configuration data. Also this leads to chaining this to another attaks.

## How I Found It

I tested the endpoint `/user-v2/v2/user/login-hint` with different email inputs and noticed different responses depending on whether the email exists.

## The Vulnerability

The endpoint is publicly accessible and returns different information based on the email provided.

For valid emails, it reveals:

- Whether the account exists
- Authentication method (password or SSO)
- Organization identifier

This enables attackers to gather sensitive account insights without authentication.

## Proof of Concept

1. Send request:

`GET /user-v2/v2/user/login-hint?email=Free@Palestine.com`
2\. Observe response:

- Valid email → detailed account info returned

- Invalid email → different or minimal response

This confirms user enumeration is possible.

## Impact

- User enumeration
- Better targeting for phishing and credential stuffing
- Disclosure of login method (SSO vs password)
- Exposure of internal organization identifiers
- Increased risk of account takeover attacks

## Root Cause

- No authentication required
- Response differs for valid vs invalid emails
- Sensitive metadata included in response

## Recommendation

- Require authentication for the endpoint
- Return identical responses for all emails
- Remove sensitive fields (auth method, org ID)
- Add rate limiting
- Use a generic message like: *“If the account exists, instructions will be sent.”*

## Takeaway

Small API leaks like this can significantly improve attacker efficiency in real-world targeting scenarios.


## Report Status

This report was marked as a **duplicate :)**

*Let’s Connect: x account || linkedin account*


D*on’t forget to follow me on this medium account :)*

*“سُبْحَانَكَ اللَّهُمَّ وَبِحَمْدِكَ ، أَشْهَدُ أَنْ لا إِلَهَ إِلا أَنْتَ ، أَسْتَغْفِرُكَ وَأَتُوبُ إِلَيْكَ”*
