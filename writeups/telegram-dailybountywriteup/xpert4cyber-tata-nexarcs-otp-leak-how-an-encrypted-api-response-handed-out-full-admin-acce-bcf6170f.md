# Tata Nexarc’s OTP Leak

- **Source URL:** https://medium.com/@xpert4cyber/tata-nexarcs-otp-leak-how-an-encrypted-api-response-handed-out-full-admin-access-b5c673781539
- **Fetched from:** https://web.archive.org/web/20261014163915/https://medium.com/@xpert4cyber/tata-nexarcs-otp-leak-how-an-encrypted-api-response-handed-out-full-admin-access-b5c673781539
- **Fetched:** 2026-12-14
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/14885 (id 14885)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Tata Nexarc’s OTP Leak: How an “Encrypted” API Response Handed Out Full Admin Access

Title: Tata Nexarc’s OTP Leak: How a “Encrypted” API Response Handed Out Full Admin Access

Subtitle: One phone number. Zero hacking skills. Here’s how a critical B2B login flaw exposed thousands of Indian businesses to account takeover.

🚨 A security researcher just uncovered one of the simplest yet most dangerous authentication flaws in recent memory — inside Tata Nexarc, the B2B procurement platform used by thousands of small and medium businesses across India.

No phishing. No SIM swap. No brute force. Just a browser, a phone number, and a few clicks.

Here’s what happened:

Tata Nexarc’s login API returned the OTP directly inside its own response. The data was technically “encrypted,” but the decryption logic ran entirely in client-side JavaScript — meaning anyone could set a browser breakpoint, read the OTP in plaintext, and log straight into a victim’s account.

The real-world impact? Full account takeover on accounts linked to Tata Business Hub and Tata Steel — exposing employee data, order history, and licensing information.

The researcher reported the issue to CERT-In on July 30, 2026. It was confirmed fixed the very next day, July 31, 2026 — a genuinely fast turnaround.

The bigger lesson for developers and security teams:

“Encrypted” doesn’t mean “safe” if the client can decrypt it too. If sensitive data like an OTP is ever present in a browser-accessible response — even encrypted — it’s exposed. Authentication codes should be validated server-side, never returned to the client in any form.

This case is a textbook example of broken authentication design, and a reminder that security researchers continue to find these flaws in even the biggest, most trusted platforms.

[https://www.xpert4cyber.com/2026/08/tata-nexarc-account-takeover-phone-number.html](https://www.xpert4cyber.com/2026/08/tata-nexarc-account-takeover-phone-number.html)

#CyberSecurity #InfoSec #DataBreach #AppSecurity #EthicalHacking #TataNexarc #OTPSecurity #TechSecurity #BugBounty #WebSecurity #APIVulnerability #AccountTakeover #SoftwareEngineering #CyberAwareness
