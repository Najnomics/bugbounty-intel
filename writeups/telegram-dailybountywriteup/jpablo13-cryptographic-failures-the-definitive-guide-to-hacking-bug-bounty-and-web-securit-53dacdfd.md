# Cryptographic Failures

- **Source URL:** https://medium.com/@jpablo13/cryptographic-failures-the-definitive-guide-to-hacking-bug-bounty-and-web-security-cd79728201cf?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250715153550/https://medium.com/@jpablo13/cryptographic-failures-the-definitive-guide-to-hacking-bug-bounty-and-web-security-cd79728201cf
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10191 (id 10191)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# Cryptographic Failures: The Definitive Guide to Hacking, Bug Bounty, and Web Security

5 min read3 days ago

In today’s cybersecurity landscape, data protection is paramount. OWASP’s A02:2021 category, known as Cryptographic Failures, addresses one of the most critical vulnerabilities: when an application fails to adequately protect sensitive information, whether in transit or at rest.

This is not limited to encryption failures, but encompasses the absence or faulty implementation of any cryptographic controls necessary to ensure data confidentiality and integrity.

Common causes of these failures include:

- **Inappropriate Use of Encryption:** Failure to implement encryption where it is essential (e.g., using HTTP instead of HTTPS).
- **Weak or Obsolete Algorithms:** Employing cryptographic algorithms that are no longer considered secure (such as MD5 or SHA1 for passwords, or TLS 1.0).
- **Unnecessary Exposure of Sensitive Data:** Leaving confidential information visible in logs, API responses, or public files.
- **Poor Key and Certificate Management:** Using default or hardcoded keys, expired or self-signed certificates, or storing secrets insecurely.
- **Incorrect Implementation of Cryptographic Functions:** Failures such as using non-unique Initialization Vectors (IVs), insecure…
