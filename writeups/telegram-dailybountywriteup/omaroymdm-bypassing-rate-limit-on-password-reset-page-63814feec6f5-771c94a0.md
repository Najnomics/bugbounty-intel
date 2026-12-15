# Bypassing Rate Limit on Password Reset Page

- **Source URL:** https://medium.com/@omaroymdm/bypassing-rate-limit-on-password-reset-page-63814feec6f5?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250501112017/https://medium.com/@omaroymdm/bypassing-rate-limit-on-password-reset-page-63814feec6f5?source=rss------bug_bounty-5
- **Fetched:** 2026-12-15
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8722 (id 8722)
- **Method:** trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Bypassing Rate Limit on Password Reset Page

## Introduction

While testing the security of a web application, I discovered a **Rate Limit Bypass vulnerability** in the **password reset page**. This issue allowed an attacker to send an **unlimited number of password reset requests** without triggering any restrictions.

This type of vulnerability can be dangerous because it enables:

✅ **User enumeration** — Identifying registered accounts.

✅ **Brute-force attacks on password reset tokens** — Gaining unauthorized access.

✅ **Denial of Service (DoS) attacks** — Overloading the system with reset requests.

After responsible disclosure, the issue was patched, and a **bug bounty reward** was received for the finding! 🎉

# Discovery & Testing

# Identifying the Issue

During the assessment, multiple password reset requests were sent using **Burp Suite**, and it was observed that the system allowed continuous attempts **without any rate limiting**.

To confirm this behavior, a **Python script** was used to automate and accelerate the attack, sending multiple requests rapidly.

# Automation with Python

A simple script was written to test how the application handled a large number of password reset requests:

import requests

from concurrent.futures import ThreadPoolExecutortarget\_url = "[https://target.com/endpoint](https://web.archive.org/web/20250501112017/https://target.com/endpoint)"credentials = {

"user": "test",

"pass": "wrongpass"

}headers = {

"Content-Type": "application/x-www-form-urlencoded"

}attempts = 100def attempt\_login(index):

try:

res = requests.post(target\_url, data=credentials, headers=headers)if res.status\_code == 429:

return "Blocked" # Rate Limiting detectedif res.status\_code == 403:

return "Forbidden" # Access denied (not necessarily rate limiting)return res.status\_code # Other responsesexcept:

return "Error"with ThreadPoolExecutor(max\_workers=20) as executor:

results = \[executor.submit(attempt\_login, i) for i in range(attempts)\]for future in results:

outcome = future.result()

if outcome in \["Blocked", "Forbidden"\]:

breakprint("Execution finished.")# If the response is "Blocked" (HTTP 429), it indicates Rate Limiting is in place.

# If the response is "Forbidden" (HTTP 403), it may indicate access restrictions but not necessarily Rate Limiting.

# If other status codes appear (e.g., 200, 401), there is likely no Rate Limiting implemented.

# Observed Behavior

- The server **did not block** any of the requests.
- No `429 Too Many Requests` response was received.
- The vulnerability was confirmed.

# Impact

# How Attackers Can Exploit This

1️⃣ **User Enumeration**

- Attackers can check if an email is registered based on different server responses.

2️⃣ **Brute-Forcing Password Reset Tokens**

- If tokens are predictable, an attacker could flood the system with reset attempts and try to guess valid tokens.

3️⃣ **Denial of Service (DoS) Attack**

- A high volume of reset requests could **overload the mail server**, preventing legitimate users from receiving emails.

# Remediation

To prevent such vulnerabilities, the following **security measures** should be implemented:

✅ **Rate Limiting** — Restrict the number of password reset requests **per IP or user** (e.g., max 5 attempts per hour).

✅ **CAPTCHA** — Introduce CAPTCHA verification after a few failed attempts.

✅ **Account Lockout** — Temporarily **lock the account** after multiple failed password reset requests.

✅ **Logging & Monitoring** — Detect and alert administrators about **suspicious activity**.

✅ **Strong Token Generation** — Ensure reset tokens are **randomized and expire quickly** to prevent brute-force attempts.

# Conclusion

This was an interesting finding that highlights how **even non-login endpoints** can introduce security risks. The issue was responsibly reported, patched, and resulted in a **bug bounty reward**.

It serves as a reminder that **every aspect of authentication**, including password reset functionalities, should be properly secured against automated attacks.

#BugBounty #CyberSecurity #EthicalHacking #WebSecurity #BruteForce #RateLimit #Infosec #BugBountyHunter
