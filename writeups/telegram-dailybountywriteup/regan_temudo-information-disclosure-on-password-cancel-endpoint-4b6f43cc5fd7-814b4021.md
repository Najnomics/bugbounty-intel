# Information Disclosure On Password cancel Endpoint

- **Source URL:** https://medium.com/@regan_temudo/information-disclosure-on-password-cancel-endpoint-4b6f43cc5fd7?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260513062811/https://medium.com/@regan_temudo/information-disclosure-on-password-cancel-endpoint-4b6f43cc5fd7
- **Fetched:** 2026-12-23
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8232 (id 8232)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# Information Disclosure On Password cancel Endpoint

In the world of cybersecurity, every bug uncovered strengthens the foundation of secure online systems. Here’s the story of an intriguing **Information Disclosure** vulnerability discovered on Mozilla’s Bugzilla platform by a skilled bug hunter, [@hackeriron1](https://hackerone.com/hackeriron1?type=user). This case highlights the vulnerability’s journey from initial discovery to public disclosure, emphasizing its importance in enhancing security for users.

## Understanding the Vulnerability

### Bug Summary

The vulnerability involved the **password reset cancellation functionality** on Mozilla’s Bugzilla platform. The issue allowed an attacker to exploit **CSRF (Cross-Site Request Forgery)** to trigger a password reset cancellation email, exposing sensitive information such as the victim’s **IP address**.

While IP addresses are often considered low-risk, they can sometimes provide critical information about a victim’s location or network details, especially when coupled with other vulnerabilities.

### How It Worked

When a password reset cancellation request was initiated, an email notification was sent to the account owner. This email included the victim’s IP address, unintentionally disclosing sensitive user information.
