# Bug Bounty

- **Source URL:** https://medium.com/@rajkumarkumawat/bug-bounty-broken-access-control-when-hackers-walk-right-in-ffb6e04ee756?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250822120034/https://medium.com/@rajkumarkumawat/bug-bounty-broken-access-control-when-hackers-walk-right-in-ffb6e04ee756
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10555 (id 10555)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Bug Bounty: Broken Access Control — When Hackers Walk Right In

# 🔍 Introduction

Imagine locking your house but forgetting to bolt the back door — that’s **Broken Access Control** in the digital world. It’s when attackers gain unauthorized access to sensitive areas of a website or system — not through clever exploits, but through **poorly implemented access policies**.

Broken Access Control is the **#1 security risk in the OWASP Top 10**, and it’s shockingly common across modern web apps.

In this blog, we’ll uncover:

- Types of access control issues
- Step-by-step exploitation examples
- Real-world attack stories
- Labs & tools to practice
- How to lock all the doors (mitigation)

# 🧠 What is Access Control?

**Access Control** is the system that determines:

- Who can access **what**
- Under **which conditions**

When broken, attackers can:

- Access other users’ data
- Modify admin-only content
- Invoke restricted functions
- Change roles (horizontal & vertical privilege escalation)

# 🚨 Common Broken Access Control Vulnerabilities

# 1. 🔁 Insecure Direct Object Reference (IDOR)

*A user can access or manipulate someone else’s data by modifying a reference (e.g., changing user ID in URL).*


**Example:**

```
GET /invoice/12345 → shows user A’s invoice
GET /invoice/12346 → shows user B’s invoice 😱
```
# 2. 🔧 Missing Function Level Access Control

*Backend allows sensitive actions without checking the user’s role.*


**Example:**

`POST /admin/delete_user?id=20`
Even a regular user can invoke this because role validation is missing.

# 3. 🎭 Forced Browsing

*Accessing unauthorized pages directly without links (e.g., /admin or /debug).*


# 4. 🧪 Method-Based Bypass

*Switching GET to POST or using PUT to bypass rules that only check one method.*


# 5. 🔄 Parameter Tampering

*Changing role=user to role=admin in request bodies or cookies.*


# 🧪 Step-by-Step: Exploiting Access Control

Let’s walk through a typical attack on an application with IDOR and missing access control.

# 🔹 Step 1: Login as Regular User

`GET /profile/1001  → Shows your own data`
# 🔹 Step 2: Change the ID Parameter

`GET /profile/1002  → Shows someone else's data 🤯`
# 🔹 Step 3: Try Admin-Only Features

`POST /delete_user?id=1002  → Works without admin role 😵`
# 🧰 Tools to Find Broken Access Control

Tool Use

🔍 [Burp Suite](https://portswigger.net/burp) Intercept and tamper with requests

🔍 [OWASP ZAP](https://owasp.org/www-project-zap/) Fuzzing, scanning hidden pages

🛠️ [AuthMatrix](https://github.com/SecurityInnovation/AuthMatrix) Test role-based permissions

🧪 [Postman](https://www.postman.com/) Manual role switching and API testing

# 🧪 Practice Labs

Platform Link

🔓 PortSwigger Academy [https://portswigger.net/web-security/access-control](https://portswigger.net/web-security/access-control)

🧪 Web Security Academy [https://owasp.org/www-project-web-security-testing-guide/](https://owasp.org/www-project-web-security-testing-guide/)

🧑💻 HackTheBox Machines Search for “Access Control” tag

# 🛡️ How to Fix Broken Access Control

✅ Enforce role-based access **on the server side** (never trust client input)

✅ Use **deny-by-default** permissions — only allow what’s explicitly permitted

✅ Regularly **test privilege boundaries** with automated tools & pentests

✅ Implement logging & alerting for **unauthorized access attempts**

✅ Disable directory listing, debug paths, and hidden admin panels

# 📌 Real-World Cases

- 🔓 **Facebook IDOR Bug (2015)** — Allowed deletion of any photo on the platform
- 🕵️♂️ **Uber (2016)** — Riders could view driver details of others
- 💸 **Indian Fintech App** — Lacked role checks, letting users become admins

# 👨💻 Final Thoughts

Broken Access Control isn’t a flashy zero-day — it’s **low-hanging fruit** that’s devastating in the wrong hands.

🔑 As a security researcher or developer, it’s critical to:

- Always test user boundaries
- Never assume the frontend enforces permissions
- Think like an attacker: “Can I access what I shouldn’t?”

# 🧑🎓 Author Card

*Written by Rajkumar Kumawat*

🧠 Offensive Security | Educator | AI-Powered Cybersecurity Tools

🔗 *LinkedIn | GitHub*


📌 *Follow for more blogs on offensive security and hands-on recon workflows.*
