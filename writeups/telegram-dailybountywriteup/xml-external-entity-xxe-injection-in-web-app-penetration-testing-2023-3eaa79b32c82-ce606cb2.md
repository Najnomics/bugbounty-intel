# XML External Entity (XXE) Injection in Web App Penetration Testing | 2023

- **Source URL:** https://cyberw1ng.medium.com/xml-external-entity-xxe-injection-in-web-app-penetration-testing-2023-3eaa79b32c82?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20241015102811/https://cyberw1ng.medium.com/xml-external-entity-xxe-injection-in-web-app-penetration-testing-2023-3eaa79b32c82
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/4004 (id 4004)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# XML External Entity (XXE) Injection in Web App Penetration Testing | 2023

## In this section, we’ll explain what XML external entity injection is, describe some common examples, explain how to find and exploit various kinds of XXE injection, and summarize how to prevent XXE injection attacks | Karthikeyan Nagaraj

# What is XXE Injection?

XML External Entity (XXE) Injection is a type of security vulnerability that occurs when an application parses XML input from an untrusted source. It enables an attacker to exploit an XML parser’s processing of external entities and can lead to disclosure of confidential data, denial of service, server-side request forgery, and even remote code execution.

XML external entity injection (also known as XXE) is a web security vulnerability that allows an attacker to interfere with an application’s processing of XML data. It often allows an attacker to view files on the application server filesystem, and to interact with any back-end or external systems that the application itself can access.

In some situations, an attacker can escalate an XXE attack to compromise the underlying server or other back-end infrastructure, by…
