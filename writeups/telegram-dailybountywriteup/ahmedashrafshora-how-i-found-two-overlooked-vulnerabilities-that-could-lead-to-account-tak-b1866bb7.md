# How I Found Two Overlooked Vulnerabilities That Could Lead to Account Takeover

- **Source URL:** https://medium.com/@ahmedashrafshora/how-i-found-two-overlooked-vulnerabilities-that-could-lead-to-account-takeover-d84f6cf8c169?source=rss------bug_bounty-5
- **Fetched from:** https://medium.com/feed/@ahmedashrafshora
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:**  (id 9681)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
### Introduction ✍️

In my recent exploration of a live web application, I encountered two subtle yet impactful vulnerabilities related to **session management** and **cache handling**. While they may seem minor at first glance, their combination could lead to serious security consequences — including **unauthorized access** and **potential account takeover**.

In this write-up, I’ll walk you through how I discovered these issues, how they can be exploited in real scenarios, and what developers can do to prevent them — all while maintaining a responsible disclosure approach.

### Vulnerability #1: Failure to Invalidate Sessions on Password Change 🔓

One of the foundational principles in web application security is that **all active sessions must be invalidated after a password change**. This ensures that if an attacker is already logged in, they get kicked out immediately. In this case, that didn’t happen.

#### 📌 Steps to Reproduce:

1. Login to the same account in two different browsers (e.g., Chrome and Firefox).
2. In **Browser A**, change the account password.
3. In **Browser B**, refresh the page — you’re still in.
4. The session in **Browser B** remains valid for approximately **5 minutes** before being invalidated.

#### Why It Matters 🧠 :

During this window, an attacker (who might have hijacked a session) could continue interacting with the account. While some systems rely on session expiration timers, **a password change should force instant reauthentication**

### Vulnerability #2: Broken Cache Management After Logout 🔁

After logging out, I noticed something strange — pressing the browser’s **Back** button brought me right back into the account dashboard. Personal data like email and purchase history was visible again.

#### 📌 Steps to Reproduce:

1. Log into the account.
2. Log out.
3. Press the back button (Alt + ←) or browser back arrow.
4. The previous page reloads — and sensitive information reappears.

#### 🧠 Why It Matters:

This issue is caused by **improper cache-control headers**. Sensitive pages should never be cached after logout. Without proper cache directives (no-store, no-cache, etc.), the browser may serve outdated but sensitive pages from memory

### How These Two Vulnerabilities Work Together 🔄

These issues might seem independent, but together they form a **security gap**.

- After the password is changed, a stale session can remain valid for several minutes.
- Even after that session expires, a user (or attacker) could **still access cached account pages** using browser navigation.
- In some conditions, this could allow **partial account access** or exposure of **PII (Personally Identifiable Information)** even after logout and session expiration.

### Potential Risks⚠️

- **Account Takeover:** An attacker with access to a stale session could continue operating unnoticed.
- **Sensitive Data Exposure:** Cached pages could reveal emails, purchase history, or even billing info.
- **Non-compliance:** These issues may lead to **GDPR** or **PCI-DSS** compliance violations, depending on the app’s nature.

### External Reference 📚

This issue resembles a publicly disclosed report on Bugcrowd :

[Failure to Invalidate Session After Password Change](https://bugcrowd.com/disclosures/05320b48-18b0-4b69-a767-0c2079bad982/failure-to-invalid-session-after-password-change)

### Severity Assessment 🏷️

While this was initially rated as a **P4** (Low Priority), I believe its **impact is underrated**. When combined, these flaws could lead to **account compromise**, warranting a **P3** or even **P2** rating in some contexts

### **Unfortunately, the bug was marked as a Duplicate…**

Despite all the effort, documentation, and testing — it turns out someone beat us to it. It’s a bit disappointing, sure. But remember:

**“Every attempt brings you one step closer to mastery. No experience is ever wasted.”**

This bug was simple, easy to reproduce, and gave us a deeper understanding of session management and cache control. That alone is a win.

We’re playing in a high-stakes arena where competition is always fierce. But what matters most is staying in the game — and next time, the report might just be yours.

### Final Thoughts 💬

This experience reminded me that **even common security concepts like session management can be overlooked**. It’s not always about finding flashy zero-days — sometimes, real-world security issues come from simple misconfigurations.

If you’re a developer, tester, or just someone passionate about web security, make sure to test for these often-ignored vectors.

**About Me**

I’m Ahmed Ashraf Shora, a passionate cybersecurity student and bug bounty hunter dedicated to uncovering vulnerabilities and improving digital security. This findin\]g is just one step in my ongoing journey to learn, explore, and contribute to the cybersecurity community.

Feel free to connect with me on LinkedIn to follow my progress and collaborate on future projects:

[LinkedIn: linkedin.com/in/ahmed-ashraf-shora-557ba3328](www.linkedin.com/in/ahmed-ashraf-shora-557ba3328)

This is only the beginning — I won’t stop until I make the internet a safer place.
