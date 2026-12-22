# Day 23

- **Source URL:** https://medium.com/@danielbelay/day-23-account-takeover-via-response-manipulation-90a1fe62dd8e?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250630092146/https://medium.com/@danielbelay/day-23-account-takeover-via-response-manipulation-90a1fe62dd8e
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8992 (id 8992)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Day 23: Account Takeover via Response Manipulation

Today’s **Account Takeover (ATO) vulnerability** was discovered by **Abhishek (Bug Hunter)**. This **critical authentication flaw** allowed **2FA bypass** and **password reset hijacking** using simple **response manipulation**.

# The Vulnerability: Response Manipulation in 2FA & Password Reset

The target (**Redacted.com**) was a **private bug bounty program** with features like:

✔️ **User groups**

✔️ **2FA authentication**

✔️ **Password reset via OTP**

# Steps to Exploit

🔹 **Step 1: Bypassing 2FA Using Response Manipulation**

- **Logged in** using valid credentials.
- **Redirected to the 2FA verification page.**
- **Entered a random OTP (e.g.,** **000000**
**).**
- **Intercepted the request in Burp Suite** and sent it to Repeater.
- In the **response**, found:
- json
- `{"error":false}`
- **Changed** **"error":false**
 **to** **"error":true**
- 🔥 **Bypassed 2FA and gained full access!**

🔹 **Step 2: Exploiting Password Reset Flow**

- Logged out and went to the **“Forgot Password”** page.
- **Entered the email address** and selected password reset via **2FA OTP**.
- Redirected to the OTP page → **Entered a random OTP (****000000**
**)**.
- **Captured the request in Burp Suite** and sent it to Repeater.
- **Again, modified the response from** **"error":false**
 **to** **"error":true**
- 🔥 **Website redirected to the password reset page!**
- **Changed the password and took over the account.**

🔹 **Step 3: Testing on Victim Accounts**

- **Repeated the same steps using a victim’s email address.**
- **Able to reset any user’s password without interaction!**
- 🔥 **Full Account Takeover within seconds!**

# Impact 🚨

💀 **P1 Severity — Authentication Bypass**

✅ **2FA bypass allows login without OTP verification.**

✅ **Password reset vulnerability allows an attacker to take over any account.**

✅ **No user interaction required — Just response manipulation.**

💀 **P3 Severity — 2FA Bypass**

✅ **2FA was ineffective, leaving accounts vulnerable.**

# Timeline & Reward 💰

📌 **2FA Bypass:** Reported as **P3 severity** ✅ Accepted

📌 **Authentication Bypass:** Reported as **P1 severity** ✅ Accepted

💰 **Both vulnerabilities were rewarded!** 🎉

# Prevention & Fixes

🔹 **2FA Verification Should Happen on the Server Side**

- The **server** must validate the **OTP** before proceeding.
- The response should **only return success if the OTP is valid**.

🔹 **Do Not Trust Client-Side Input**

- **Never allow response-based authentication decisions.**
- Instead, **return a generic error response** and verify authentication on the backend.

🔹 **Use Rate Limiting & Monitoring**

- Implement **rate limiting** on OTP attempts.
- Log and **alert on multiple failed OTP submissions**.

# Final Thoughts

💡 **If authentication relies on a client-side response, it’s already broken!**

🎯 **Lesson of the day:**

🚀 **Always test authentication flows for response manipulation vulnerabilities!**
