# [Web Security Academy] — Server-Side Vulnerabilities / Authentication Lab 1 of 2

- **Source URL:** https://medium.com/@v0lts3c/web-security-academy-server-side-vulnerabilities-authentication-lab-1-of-2-50f32c7df27a?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905090604/https://medium.com/@v0lts3c/web-security-academy-server-side-vulnerabilities-authentication-lab-1-of-2-50f32c7df27a?source=rss------bug_bounty-5
- **Fetched:** 2026-12-15
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10545 (id 10545)
- **Method:** trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# \[Web Security Academy\] — Server-Side Vulnerabilities / **Authentication Lab 1 of 2**

This article is part of my series on authentication vulnerabilities. In the previous article, I explained the theory behind these issues. Now, I’ll walk through a hands-on lab from Web Security Academy that demonstrates how subtle differences in login error messages can be leveraged to enumerate valid usernames and significantly reduce the effort required for a brute force attack. At the end, I’ll also provide a bug bounty style report and link to the next lab in this module.

## 🔗 Lab Link

[https://portswigger.net/web-security/authentication/lab-username-enumeration-via-different-responses](https://web.archive.org/web/20250905090604/https://portswigger.net/web-security/authentication/password-based/lab-username-enumeration-via-different-responses)

## 🎯 Objective

This lab is vulnerable to username enumeration and password brute-force attacks. It has an account with a predictable username and password, which can be found in the following wordlists:

To solve the lab, enumerate a valid username, brute-force this user’s password, then access their account page.

## 🧪 Step-by-Step Walkthrough

📸 Screenshot 1: Login form

The lab provides a login form. Submitting an invalid username returns the error message: \`Invalid username\`. Submitting a valid username with an incorrect password returns: \`Incorrect password\`. This discrepancy reveals whether a given username exists in the system.

📸 Screenshot 2: Burp Suite Intruder (Usernames)

We intercept the login request in Burp Suite and send it to Intruder. Using \*\*Sniper\*\* mode, we configure payload set: candidate usernames


By analyzing the responses, we discover which usernames are valid — they trigger the \`Incorrect password\` response instead of \`Invalid username\`.

📸 Screenshot 3: Burp Suite Intruder (Passwords)

Once a valid username is identified, we test against a list of candidate passwords.

📸 Screenshot 4: Successful login

After 201 requests, we identify the correct password and log in successfully as the target user. The lab is solved.

## 💡 Key Insight

Without username enumeration, brute forcing would require 101 usernames × 100 passwords = 10,100 requests (Cluster bomb attack in Burp). By first identifying valid usernames, the total drops to just 201 requests. This lab highlights how minor information disclosure in error messages can make brute force attacks far more practical.

## 📄 Bug Bounty-Style Report

🛠 Vulnerability: Username Enumeration + Optimized Brute Force


🔍 Affected Endpoint:

POST /login


🧪 Steps to Reproduce:

1. Navigate to the login form.

2. Submit an invalid username and observe: \`Invalid username\`.

3. Submit a valid username with the wrong password and observe: \`Incorrect password\`.

4. Use Burp Suite Intruder in Sniper mode to test usernames

5. Identify valid usernames by analyzing error message differences.

6. Brute force passwords only for valid usernames.

7. Successfully log in as another user.


📌 Impact:

— Attackers can enumerate valid usernames.

— Authentication can be bypassed with far fewer requests.

— Increases the likelihood of account takeover.


✅ Recommendation:

— Standardize error messages for login attempts (do not differentiate between invalid username and invalid password).

— Implement account lockout, CAPTCHA, or rate limiting.

— Monitor and alert on suspicious login activity.

[👉 Previous: *Authentication Vulnerabilities: Theory*](https://web.archive.org/web/20250905090604/https://medium.com/@v0lts3c/web-security-academy-server-side-vulnerabilities-authentication-a6eefdcc58ff)

[👉 Next: *Lab 2 of 2: Two-Factor Authentication (2FA) Bypass*](https://web.archive.org/web/20250905090604/https://medium.com/@v0lts3c/web-security-academy-server-side-vulnerabilities-authentication-lab-2-of-2-dd023ff17bb4)
