# Open Redirect

- **Source URL:** https://medium.com/@EroHack0/open-redirect-the-hidden-doorway-for-phishing-and-session-hijacking-1a7afd64ca3b?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20261111075309/https://medium.com/@EroHack0/open-redirect-the-hidden-doorway-for-phishing-and-session-hijacking-1a7afd64ca3b
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10478 (id 10478)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Open Redirect: The Hidden Doorway for Phishing and Session Hijacking

In the world of cybersecurity, some vulnerabilities may seem simple at first glance but can lead to severe and even catastrophic consequences. One such vulnerability is **Open Redirect** — a flaw that allows an attacker to redirect a user’s browser to another website without their knowledge.

In this article, I’ll walk you through my experience of discovering an **Open Redirect vulnerability** on a **real-world website**. Due to security and responsible disclosure policies, the actual domain name will not be revealed. Instead, the domain `insecure-example.com` will be used as a placeholder to demonstrate the scenario.

## Vulnerability Discovery

During a security assessment, I identified that certain parameters in the blog section of the target website were being processed without proper validation before rendering to the user.

Example URL for demonstration:

`https://insecure-example.com/blog/?postid=122`
By injecting a simple JavaScript snippet, it was possible to force the browser to redirect the user to an external website.

## Get EroHack’s stories in your inbox

Join Medium for free to get updates from this writer.

**Proof of Concept (PoC):**

`<script>window.location='https://attacker-site.com'</script>`
## Step-by-Step Reproduction

1. Navigate to the vulnerable page:

[https://insecure-example.com/blog/?postid=122](https://insecure-example.com/blog/?postid=122)
- Insert the PoC code into the vulnerable parameter.
- The browser will automatically redirect to `https://attacker-site.com` without any user warning.

## Why This Matters

While Open Redirect may not appear as dangerous as XSS or SQL Injection on its own, in real-world attack scenarios, it can be exploited to:

- **Conduct phishing attacks:** The attacker can send a link containing a trusted domain (the original vulnerable site) that silently redirects to a malicious page.
- **Steal user sessions:** When combined with vulnerabilities such as XSS, it can be used to steal cookies and hijack user accounts.
- **Perform advanced social engineering:** Redirecting users to fake login pages to harvest sensitive credentials or financial details.

## Root Cause

This flaw typically arises due to **improper input validation** on the server or client side. If a website takes a destination URL from a user-controlled parameter and redirects the browser without verification, an attacker can replace it with any malicious URL of their choice.

## Recommended Mitigation

To prevent this vulnerability:

1. **Validate and sanitize inputs:** Ensure the destination URL is part of an allowed domain set.
2. **Implement a whitelist:** Only pre-approved domains or paths should be accepted for redirection.
3. **Display a warning page before redirecting:** Inform users when they are being redirected to an external site.
4. **Use signed or encrypted parameters:** Prevents tampering with redirect destinations.

## Conclusion

Open Redirect is a seemingly harmless flaw that can have serious consequences when combined with other attack vectors. Detecting, reporting, and fixing such vulnerabilities is a critical step toward securing any website.

📅 **Publication Date:** August 10, 2025

✍ **Author:** Shayan
