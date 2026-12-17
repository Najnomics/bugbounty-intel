# How i found a Password Reset Token Leak via Referer Header

- **Source URL:** https://medium.com/@kataeriidubstep/how-i-found-a-password-reset-token-leak-via-referer-header-7d71d35b0ea8?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240105161807/https://medium.com/@kataeriidubstep/how-i-found-a-password-reset-token-leak-via-referer-header-7d71d35b0ea8
- **Fetched:** 2026-12-17
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/4713 (id 4713)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# **How i found a Password Reset Token Leak via Referer Header:**

--

# Overview

During a security assessment, I discovered a vulnerability in the password reset functionality of the web application, which allows an attacker to leak password reset tokens through the Referer header. Exploiting this vulnerability involves a series of steps following a password reset attempt.

# Steps to Reproduce:

**Initiate Password Reset:**

- Request a password reset using a valid email address.

**Access Password Reset Link:**

- Click on the password reset link received in the email.

**Do Not Change Password:**

- Do not change the password and keep the password reset page open.

**Click on 3rd Party Link:**

- Open a new browser tab and click on any third-party link (unrelated to the password reset process).

**Intercept Request in Burp Suite:**

- Use a tool like Burp Suite to intercept and analyze web traffic.

**Check Referer Header:**

- Inspect the Referer header in the intercepted requests to check if it contains the password reset token.

# Vulnerability Impact:

The vulnerability arises due to inadequate handling of the Referer header, which is included in requests made from one web page to another. In this scenario, the password reset token is leaked through the Referer header when clicking on a third-party link after initiating a password reset but without completing the process.

An attacker who can intercept network traffic (e.g., through man-in-the-middle attacks) can exploit this vulnerability to obtain valid password reset tokens without changing the user’s password. This could lead to unauthorized access to the targeted user’s account.

# Mitigation

To address this vulnerability, the following steps are recommended:

**Validate Referer Header:**

- Implement server-side validation to ensure that the Referer header is expected and matches the authorized domains.

**Token Expiry:**

- Ensure that password reset tokens have a limited validity period, reducing the window of opportunity for attackers.

**Use of Secure Channels:**

- Encourage users to reset their passwords in a secure environment and avoid clicking on unrelated links during the password reset process.

**Monitoring and Logging:**

- Implement logging mechanisms to track suspicious activities, especially multiple failed password reset attempts.

**Security Awareness:**

- Educate users about safe password reset practices and the importance of not clicking on unrelated links during the reset process.

# Conclusion

This vulnerability poses a risk to the confidentiality and integrity of user accounts by potentially allowing unauthorized access through leaked password reset tokens. Following the recommended mitigation steps will help protect users from exploitation and enhance the overall security of the password reset mechanism.
