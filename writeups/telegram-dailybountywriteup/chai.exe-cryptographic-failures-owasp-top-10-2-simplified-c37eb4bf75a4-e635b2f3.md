# Cryptographic Failures (OWASP Top 10 #2) — Simplified

- **Source URL:** https://medium.com/@chai.exe/cryptographic-failures-owasp-top-10-2-simplified-c37eb4bf75a4?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250916065249/https://medium.com/@chai.exe/cryptographic-failures-owasp-top-10-2-simplified-c37eb4bf75a4
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10894 (id 10894)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Cryptographic Failures (OWASP Top 10 #2) — Simplified

The OWASP Top 10 are the most researched and documented web application vulnerabilities. Cryptographic Failures is #2 on the list. This article simplifies the vulnerability for myself and others looking to commit it to memory.

Let’s dive right in.

## What are **Cryptographic Failures?**

**Cryptographic Failures** is the misuse (or lack of use) of cryptographic algorithms for protecting sensitive information.

**Cryptographic failures** occur when developers fail to use strong or proper encryption. This can happen due to improper implementation, misconfiguration, or the improper use of cryptographic algorithms, protocols, or key management practices. The mistake leaves sensitive data (e.g., passwords, credit card details, personal messages, or usernames and passwords) exposed to adversaries for exploitation.

**Examples of What Can Go Wrong:**

- A website saves your password without hiding it — an adversary can see it clearly.
- Your personal info is sent over the internet without proper protection, and an malicious user steals your data.
- A company uses weak encryption that is easy to break.

### **Example Write-up**

I used TryHackMe’s OWASP Top 10 2021 room to create a full write-up example for this vulnerability. The challenge objective is to demonstrate how easily improperly protected data can be exploited by adversaries and identify any cryptographic failures present within the targeted database.

📝 Full write-up on my GitHub: [https://github.com/chaiexe/TryHackMe-Write-ups/tree/main/OWASP-Top-10-2021/02-Cryptographic-Failures](https://github.com/chaiexe/TryHackMe-Write-ups/tree/main/OWASP-Top-10-2021/02-Cryptographic-Failures)

— — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — —

I hope this article and my write-up gave you a clearer understanding of Cryptographic Failures, and that you enjoyed learning about it as much as I did.

Until next time! ☕
