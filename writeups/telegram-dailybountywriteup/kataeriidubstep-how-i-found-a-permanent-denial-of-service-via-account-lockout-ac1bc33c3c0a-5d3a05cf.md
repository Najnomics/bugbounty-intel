# How i found a Permanent Denial of Service via Account Lockout

- **Source URL:** https://medium.com/@kataeriidubstep/how-i-found-a-permanent-denial-of-service-via-account-lockout-ac1bc33c3c0a?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250627115416/https://medium.com/@kataeriidubstep/how-i-found-a-permanent-denial-of-service-via-account-lockout-ac1bc33c3c0a
- **Fetched:** 2026-12-17
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/4718 (id 4718)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# **How i found a Permanent Denial of Service via Account Lockout:**

# Overview

During the security assessment of example.com, I identified a significant vulnerability that could lead to a Permanent Denial of Service (DoS) to the victim through an account lockout mechanism. By exploiting the website’s account lockout feature, an attacker could cause a legitimate user to be permanently blocked from accessing their account, creating a disruptive and impactful security issue.

# Discovery Process

# Step 1: Identifying Account Lockout

**Access Login Page:**

- Navigated to the login page of example.com.

**Invalid Login Attempts:**

- Entered a valid account email along with intentionally incorrect passwords.

**Multiple Login Attempts:**

- Repeated the login attempts using a tool like Burp Suite’s repeater or intruder to simulate multiple invalid login attempts.

**Observing Account Lockout:**

- Monitored the website’s response to invalid login attempts and observed if an account lockout mechanism was triggered.

# Step 2: Analyzing Lockout Duration

1. **Check for Account Block:**

- Confirmed if the account was successfully locked due to repeated invalid login attempts.

**Determine Blocking Time:**

- Analyzed the blocking time period imposed on the user’s account.

**Verification of Permanent Lockout:**

- Checked if the blocking time period exceeded 30 minutes, indicating a potentially permanent account lockout.

# Vulnerability Impact

The identified vulnerability allows an attacker to abuse the account lockout feature, resulting in a Permanent Denial of Service to the victim. By deliberately triggering the account lockout mechanism with numerous invalid login attempts, the attacker can effectively block the legitimate user from accessing their account, causing severe disruption.

# Mitigation

To address this vulnerability, the following steps are recommended:

**Temporary Lockout:**

- Implement a temporary lockout mechanism that prevents login attempts for a short duration, discouraging brute-force attacks.

**Incremental Lockout Duration:**

- Gradually increase the lockout duration for subsequent failed login attempts to deter persistent attackers.

**Account Recovery:**

- Provide a robust account recovery mechanism for users who encounter lockouts, allowing them to regain access to their accounts securely.

**Monitoring and Alerts:**

- Implement real-time monitoring and alerts for suspicious login activity, enabling timely responses to potential attacks.

# Conclusion

This Permanent Denial of Service vulnerability poses a serious threat to the availability and usability of the example.com platform. By promptly addressing and implementing the recommended mitigations, the platform can enhance its security posture and protect users from abusive account lockout attempts. Ongoing security assessments and monitoring will contribute to maintaining a resilient and secure authentication system.
