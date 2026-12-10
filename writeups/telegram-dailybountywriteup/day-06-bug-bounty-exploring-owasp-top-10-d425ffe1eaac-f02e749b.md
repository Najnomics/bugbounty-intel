# Day 06 — Bug Bounty

- **Source URL:** https://iamrudhh.medium.com/day-06-bug-bounty-exploring-owasp-top-10-d425ffe1eaac
- **Fetched from:** https://iamrudhh.medium.com/feed
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15001 (id 15001)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
*Part of my Bug Bounty learning series. Follow along on Instagram: @iamrudhh*

Day 06, and today is about the most useful map a bug hunter can have: the **OWASP Top 10**. It tells you what kinds of bugs show up most in real web applications, so you know what to look for first.

Today I’m covering four concepts:

1. OWASP Top 10
2. Injection
3. Broken Access Control
4. Security Misconfiguration

### 01. OWASP Top 10

OWASP (Open Worldwide Application Security Project) is a nonprofit that publishes free security resources. The **OWASP Top 10** is its awareness document listing the most critical web application security risks, based on data from real applications.

The 2025 edition:

#CategoryA01Broken Access ControlA02Security MisconfigurationA03Software Supply Chain FailuresA04Cryptographic FailuresA05InjectionA06Insecure DesignA07Authentication FailuresA08Software or Data Integrity FailuresA09Logging & Alerting FailuresA10Mishandling of Exceptional Conditions

**Bug hunter’s angle:** it’s not a full testing checklist, but it’s the best starting point. When you open a new target, ask yourself which of these categories could apply to its features.

### 02. Injection

**Injection happens when untrusted input is treated as part of a command or query.**

If an application takes what a user types and puts it straight into a database query, OS command, or template without handling it safely, the user’s input can change what the application does.

Common types:

- **SQL Injection:** input changes a database query
- **XSS (Cross-Site Scripting):** input runs as JavaScript in another user’s browser
- **Command Injection:** input reaches the operating system shell
- **Template Injection:** input is evaluated by a template engine

**Bug hunter’s angle:** every place an app accepts input is a candidate: search boxes, login forms, URL parameters, headers, JSON fields, file names. Notice how the application reacts to unexpected input, such as errors, delays and changed output.

**Defence:** parameterized queries, input validation, output encoding, and least-privilege accounts.

### 03. Broken Access Control

**Broken Access Control means users can act outside the permissions they should have.** It has been #1 on the list, and it connects directly to Day 05’s authorization topic.

Examples:

- **IDOR:** changing id=101 to id=102 and viewing someone else's data
- **Privilege escalation:** a normal user reaching admin functions
- **Missing function-level checks:** a hidden button in the UI, but the endpoint works for anyone
- Accessing other users’ files, orders or invoices by changing a value in the request

**Bug hunter’s angle:** create two test accounts on a program you’re allowed to test. Perform an action as User A, then try to repeat it or view the result as User B. Test the same for a normal user against admin endpoints.

**Defence:** enforce permission checks on the server for every request, deny by default, and never trust the client.

### 04. Security Misconfiguration

**Security Misconfiguration is a secure system set up insecurely.** The code may be fine, but the configuration weakens it.

Common examples:

- Default usernames and passwords left unchanged
- Debug mode or verbose error messages enabled in production
- Directory listing turned on
- Missing security headers
- Publicly accessible cloud storage or admin panels
- Unnecessary services and features left enabled

**Bug hunter’s angle:** look at the response headers, error pages, exposed paths and technologies in use. Many of these findings are quick to spot, though impact varies, so always check what the program accepts.

**Defence:** harden configurations, remove defaults, disable what isn’t needed, and review settings regularly.

### Quick Recap

ConceptOne-line summaryOWASP Top 10The most critical web security risksInjectionUntrusted input changes application behaviorBroken Access ControlUsers do things they shouldn’t be allowed toSecurity MisconfigurationWeak settings undermine secure code

### Important Note

Only test applications you have **explicit permission** to test, such as bug bounty programs with a defined scope, your own labs, or platforms like TryHackMe, PortSwigger Academy and OWASP Juice Shop. Always read the program’s scope and rules first.

### What’s Next

In Day 07 I’ll keep going with the rest of the OWASP Top 10. Follow along on Instagram **@iamrudhh** and on Medium so you don’t miss it.

*If this helped you, a clap and a follow go a long way.*
