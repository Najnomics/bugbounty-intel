# How a Social Icon Can Become a Threat Vector

- **Source URL:** https://medium.com/@vaaditya320/how-a-social-icon-can-become-a-threat-vector-58a2266ff685?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905095818/https://medium.com/@vaaditya320/how-a-social-icon-can-become-a-threat-vector-58a2266ff685
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10125 (id 10125)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
In this write-up, I’ll walk through a **low severity vulnerability** discovered during a penetration test — the kind that bug bounty programs often ignore, but pentesters still care about. It’s a subtle one: *abusing social media icons on user profiles* to redirect unsuspecting users to malicious pages.

Yes, we’re talking about the LinkedIn and GitHub icons that everyone clicks on without a second thought. Turns out, when **improper validation meets UI trust**, even a blue button can become dangerous.

## 🔍 TL;DR

- Users could attach **malicious links** behind social media icons (LinkedIn, GitHub, etc.).
- The platform **did not validate** whether the link matched the selected provider.
- This opens up **phishing, redirection, and XSS chaining** vectors.
- Severity: **Low**, but accepted in pentest context.
- Target: `redacted.com`

## 🧪 Vulnerability Details

The application under test (`redacted.com`) allowed users to edit their profile and attach social media links. The idea was simple: pick a provider (say, LinkedIn), and paste your profile URL. The frontend then shows a small icon on your public profile that links to that URL.

But here’s the problem: **no validation**.

That means an attacker could:

1. Select “LinkedIn” from the dropdown.
2. Enter a completely unrelated, malicious URL, like:
[https://redacted.com/](https://redacted.com/xss-or-phish)route-where-xss-can-trigger
3. Save the profile.
4. Now on the public profile, **the LinkedIn icon links to the attacker’s page.**

This breaks a key user expectation — that clicking on a platform icon takes you to that platform.

## 🎯 Impact

While this isn’t a flashy RCE or SQLi, the consequences are real:

## 🔗 Open Redirection

Icons that appear trusted redirect users to **attacker-controlled URLs**.

## 🎣 Phishing

Users are conditioned to trust provider icons (e.g., GitHub, LinkedIn). This can be weaponized for **social engineering**.

## 🧬 XSS Chaining Potential

If an attacker points the icon link to an **XSS-prone page** elsewhere on the app, they can craft a complete payload chain:

- Victim clicks “LinkedIn”
- Redirects to attacker-controlled XSS
- Session hijack or credential theft

👉 **Worse yet, redacted.com was missing the HttpOnly flag on session cookies**, meaning an attacker who lands XSS can directly access `document.cookie` — and exfiltrate session tokens.

## 🔨 Recommendations

1. **Enforce strict mapping** between provider and domain.
e.g., LinkedIn should only allow URLs like`linkedin.com/in/username`.
2. **Validate on both frontend and backend.**
Never trust client-side enforcement.
3. **Sanitize all user-submitted links** before rendering in anchor tags.

## ✅ Why This Was Accepted

In public bug bounty programs, this might have been **ignored or marked Informative**. But in a pentest, **impact context matters**. When features can be chained or misused subtly, even small misconfigurations become reportable.

Security isn’t always about high CVSS scores — it’s about **trust boundaries**, **UX abuse**, and **composability** of bugs.

## 💭 Final Thoughts

This bug was a reminder that:

*If users can control what looks like a trusted UI element — they can weaponize it.*


Icons aren’t just icons. In the wrong hands, they’re clickbait.
