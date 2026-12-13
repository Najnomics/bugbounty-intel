# How I Hacked The Chattisgarh High Court Government Portal

- **Source URL:** https://medium.com/@digvijaysunil/how-i-hacked-the-chattisgarh-high-court-government-portal-3c26f56186fe?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250403201110/https://medium.com/@digvijaysunil/how-i-hacked-the-chattisgarh-high-court-government-portal-3c26f56186fe
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9255 (id 9255)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How I Hacked The Chattisgarh High Court Government Portal

A few months ago, I discovered a critical security flaw on the official website of the Chhattisgarh High Court, specifically at [https://highcourt.cg.gov.in/vclink.html](https://highcourt.cg.gov.in/vclink.html). The vulnerability exposes the video conferencing (VC) passwords of all judges due to weak encryption practices. This article details my findings, the implications of this vulnerability, and recommendations for mitigating the risk.

# Discovery of the Vulnerability

# Step 1: Checking the Source Code

My initial approach was to inspect the website’s source code. Upon reviewing it, I found a JavaScript function named `hallcj` that appeared responsible for handling passwords.

# Step 2: Locating the External JavaScript File

Recognizing the significance of this function, I proceeded to examine the Sources tab in the browser’s developer console. There, I found an external JavaScript file that contained all password-handling functions, including `hallcj`.

# Step 3: Decrypting the Password

Although the passwords were hashed, they were protected using MD5 — a widely known weak hashing algorithm. Using an online MD5 decryption tool, I was able to retrieve the original passwords effortlessly.

# Step 4: Verifying the Breach

To confirm the severity of the issue, I tested the retrieved password, and it successfully granted access to the VC system, thereby validating the vulnerability.

# Security Implications

This vulnerability presents a severe security risk, as unauthorized individuals can easily extract and decrypt the passwords, gaining unauthorized access to sensitive court proceedings. Malicious actors could exploit this flaw to manipulate legal proceedings, disrupt court operations, or leak confidential judicial discussions.

# Reporting and Fixing the Issue

After discovering the vulnerability, I promptly reported it to the concerned authorities at the Chhattisgarh High Court. They never acknowledged my email — not even a courtesy response. But a few days later, I noticed something interesting: the password authentication mechanism had disappeared from the website as if it had never existed. Even though they removed this mechanism, the JavaScript files I mentioned earlier are still accessible (if you think I made this story up 😅).

Instead of addressing the weak encryption, they chose the path of least resistance — elimination. Now, authentication for video conferencing is handled directly through Zoom, meaning the passwords are no longer stored or exposed on the website. This effectively shifts the security burden onto Zoom, which, honestly, is a pretty solid strategy if you are not smart enough to deal with security by yourself.

# Recommendations

To address this vulnerability, the following security measures should be implemented immediately:

1. **Use a Stronger Hashing Algorithm** — MD5 is outdated and insecure. A more robust algorithm like bcrypt, Argon2, or SHA-256 should be used for password hashing.
2. **Avoid Exposing Sensitive JavaScript Files** — External JavaScript files containing security-sensitive functions should not be easily accessible. Implementing server-side authentication checks instead of client-side validation would mitigate this risk.
3. **Implement Salting and Key Stretching** — Adding a salt and using multiple iterations can further strengthen password security.
4. **Adopt Secure Authentication Mechanisms** — Instead of relying on weakly hashed passwords, a more secure authentication mechanism, such as OAuth, should be considered.

# Conclusion

The ease with which these passwords were compromised highlights a fundamental flaw in the security practices of the Chhattisgarh High Court’s website. Immediate action is required to prevent exploitation by malicious entities. While the court eventually removed the password mechanism, this does not excuse their lack of response to ethical disclosure efforts.

Bug hunters are an asset, not an enemy. Instead of ignoring or dismissing reports, organizations should engage with security researchers, acknowledge their contributions, and implement responsible disclosure policies. Ignoring vulnerabilities does not make them disappear — until they’re exploited by someone with malicious intent. A more proactive and cooperative approach to cybersecurity would serve everyone better.
