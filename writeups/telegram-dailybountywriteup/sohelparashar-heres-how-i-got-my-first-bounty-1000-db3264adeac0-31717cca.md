# Here's How I Got My First Bounty

- **Source URL:** https://medium.com/@sohelparashar/heres-how-i-got-my-first-bounty-1000-db3264adeac0?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905092455/https://medium.com/@sohelparashar/heres-how-i-got-my-first-bounty-1000-db3264adeac0
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9731 (id 9731)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 💰 Here's How I Got My First Bounty: €1000 by **Exploiting a Stored XSS**

**Exploiting a Stored XSS in a Document Signing Platform**

Bug bounty hunting is a journey of curiosity, persistence, and precision. After countless hours of recon, trial, and error, I finally achieved a milestone I’ll never forget: **my first bug bounty of €1000**. It came through a serious vulnerability I discovered in a widely used **document signing portal**. This blog breaks down how I found and responsibly disclosed a **High Severity Stored XSS** vulnerability affecting multiple users across the platform.

## 🎯 Target Scope

- **Platform Type:** Secure document signing web application
- **Vulnerability Type:** Stored Cross-Site Scripting (XSS)
- **Impact:** Multi-level attack — attacker to single or multiple victims
- **Severity:** High
- **Reward:** €1000

## 🔍 Vulnerability Overview

**Stored XSS** is a particularly dangerous form of Cross-Site Scripting, where malicious scripts are permanently stored on the server and executed every time a victim accesses the affected page or feature. In this case, I discovered that malicious payloads inserted in the attacker’s **first and last name fields** were **persistently reflected** in several key areas of the application, including document-sharing interfaces visible to other users.

This attack worked consistently across major browsers: Chrome, Firefox, and Edge.

## 🧪 One-by-One-By-One-Step Exploitation

Here’s how I exploited the XSS vulnerability end-to-end:

### 🔐 Attacker Setup:

1. **Login** to the application with the attacker’s account.
2. Go to **Settings → Profile**.
3. Click **Change** under “Personal Details”.
4. Replace **First Name** with:

`<script>alert(document.domain)</script>`
5\. Replace **Last Name** with:

`<script>alert(document.cookie)</script>`
6\. Click **Save**.

### 📤 Triggering the XSS:

7\. Go to the **Documents** tab.

8\. Upload a **PDF file**.

9\. In Step 3 of the upload flow, **add a victim user** as a participant via the search box.

10\. Click **Continue to sign**.

11\. On the next screen, click **Decline to sign**, enter a reason (e.g. `a`), and click **Decline**.

12\. At this point, the Stored XSS is triggered:

- First Name → `alert(document.domain)`
- Last Name → `alert(document.cookie)`

### 🧑💼 Victim Interaction:

1. Login with the **victim’s account**.
2. Open the **shared document**.
3. Stored XSS is triggered again if the attacker’s name is rendered in the **“Participants”** section.

## 💥 Impact

- **Persistent execution** of JavaScript payloads across all user accounts.
- Potential to **steal session cookies**, impersonate users, or carry out advanced phishing attacks.
- Attackers could **target multiple victims** through shared documents.
- Fully functional across Chrome, Firefox, Edge, and other major browsers.

## 🧩 Technical Summary

Stored XSS vulnerabilities are critical because they allow malicious scripts to be saved and served from the application itself, bypassing browser-origin checks. This vulnerability stemmed from improper sanitization of user profile data (first name, last name), which was then reused across several pages **without encoding or filtering**.

## 📢 Reporting It Responsibly

I immediately documented the findings and reported them to the platform’s security team through their Vulnerability Disclosure Policy.

The team acknowledged the issue, resolved it promptly, and rewarded me with a **€1000 bounty,** making this my **First successful payout** as a bug bounty hunter.

## 🛡️ Remediation Suggestions

- Apply **output encoding** before rendering any user input into HTML.
- Enforce strict **server-side validation and sanitization** of profile fields.
- Consider implementing a **Content Security Policy (CSP)** to limit inline script execution.

📚 Additional Reading:

## 🏁 Final Thoughts

This vulnerability marked a major milestone for me, not just because of the **€1000 bounty**, but because it validated the hours I’ve poured into learning the art of ethical hacking. The most rewarding part? Knowing that I helped make a platform safer for its users.

To all aspiring hunters: **Stay curious. Stay ethical. Stay persistent.** Your first win is closer than you think.

If this helped you or you want to talk cybersecurity, feel free to reach out:

Thanks for reading and good luck with your bug bounty journey!

**#bugbounty #cybersecurity #infosec #responsibledisclosure #websecurity #ethicalhacking #burpsuite #securityresearch #sohelparashar**

**Happy hacking! 🐞💻**
