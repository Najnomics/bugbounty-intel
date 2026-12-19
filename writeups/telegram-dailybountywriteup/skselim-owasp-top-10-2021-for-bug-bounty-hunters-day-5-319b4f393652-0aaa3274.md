# OWASP Top-10 [2021] for Bug Bounty Hunters (Day-5)

- **Source URL:** https://medium.com/@skselim/owasp-top-10-2021-for-bug-bounty-hunters-day-5-319b4f393652?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20221211102045/https://medium.com/@skselim/owasp-top-10-2021-for-bug-bounty-hunters-day-5-319b4f393652
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/319 (id 319)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# OWASP Top-10 \[2021\] for Bug Bounty Hunters (Day-5)

Hello geeks, it’s Selim back here with another interesting article. In our previous article, we learn what is the importance of programming languages in bug bounty hunting and how we can learn it, here is the 👉 [link](/@skselim/how-many-programming-languages-should-i-learn-for-bug-bounty-hunting-day-4-200f2197c331). Alright, this is the 5th part (Day-5) of our “100 Days Bug Bounty Challenge” series and today we’ll discuss about OWASP Top 10, check out our previous articles \[👉[link](/@skselim/list/100-days-bug-bounty-challenge-c562a7603c13)👈\] to get more clarity.

# Basic Overview

**What is OWASP Top 10?**

OWASP stands for Open Web Application Security Project It is

founded by Mark Curphey in 2001, it is a non-profit online community that provides free articles, video content, tools, documentation, methodologies etc about application security and secure application development, and published the OWASP Top-10 list every 3–4 years.

*The OWASP 2021 vulnerability list-*

1) Broken Access Control

2) Cryptographic Failures

3) Injection

4) Insecure Design

5) Security Misconfiguration

6) Vulnerable and Outdated Components

7) Identification and Authentication Failures

8) Software and Data Integrity Failures

9) Security Logging and Monitoring Failures

10) Server-Side Request Forgery (SSRF)


**Broken Access Control-**

Before learning about broken access control we will learn about access control, what is access control? access control is a system or program that ensures what kind of privileges a particular user should have for example a normal user can do certain kinds of things, a premium user (subscribers of special or extra features) can do some extra things, and an admin can change everything to the application, these are controlled by the access control system. So in a broken access control attack, an attacker can break down an application’s access control system and that can cause some serious security issues like a user can control or manipulate another user’s account and sometimes even can gain admin-level privileges.

**Cryptographic Failures-**

A cryptographic failure is a type of security vulnerability on a web application that exposes sensitive application data, and user credentials on a weak or non-existent cryptographic algorithm. Those can be passwords, patient health records, business information, credit card data, email addresses, employee data, or other personal user information.

**Injection-**

An injection is a type of critical vulnerability which allows an attacker to gain complete access and control the web application. Injection vulnerabilities can occur when malicious code or command modifiers are passed through to servers or systems by a variety of different attack vectors including calls to the operating system’s system calls, shell commands, or back-end databases. That could be the cause of some serious security issues like- complete database access, web content manipulation, cookies stealing, sensitive data exposure etc.

Different categories of Injection attacks-

SQL Injection 

NoSQL Injection 

RCE (Remote Code Execution)

OS Command Injection

XSS (Cross-Side Scripting)

LDAP Injection

And many more…

**Insecure Design-**

Insecure design vulnerabilities occur when developers and application security teams fail to analyse, anticipate and determine threats during the application design phase. And that could cause some serious security issues like- complete user or admin account takeover, sensitive data exposed, DDoS attack etc. It is so difficult to identify and remedy architectural flaws without a secure design.

**Security Misconfiguration-**

Security misconfiguration is a type of security vulnerability that occurs when security settings are not adequately defined in the configuration process or maintained and deployed with default settings, and this might impact the application’s client-side and server-side, cloud or network.

**Vulnerable and Outdated Components-**

Almost 80–90 percent softwares depend on third-party components to build their applications. But the problem occurs when these components are out of date, unpatched or vulnerable to a known exploit, it is a bad news for us. If a vulnerable component is exploited, such attacks can facilitate serious data loss or server takeover.

**Identification and Authentication Failures-**

Identification and authentication failures are vulnerabilities related to application’s authentication system this vulnerability known as “broken authentication” in OWASP Top-10 2017. This kind of vulnerability can lead to serious and damaging data breaches.Using this vulnerability a attacker can broke down application session logic, brute-force login parameters etc.

**Software and Data Integrity Failures-**

Software and data integrity failures occur when the underlying infrastructure and the code implementations cannot protect the code against all integrity violations. Because of this attackers take advantage of this code and sneak into the system through unauthorized access. This kind of vulnerability can lead some others critical security issues like- RCE, command injection, dos attack, cache poisoning etc.

**Security Logging and Monitoring Failures-**

Security logging and monitoring failures is a type of critical web security vulnerability or bad consequence that depends on various factors like insufficiently manage logs and monitoring data or reports of security events, such as login attempts, suspicious behavior etc. This vulnerability can leads other security vulnerabilities like- RCE, command injection, xss, buffer overflow etc.

**Server-Side Request Forgery (SSRF)-**

SSRF or Server Side Request Forgery is type of security vulnerability that leads to sensitive information data breach from the back-end server of the application basically using SSRF attack a attacker create crafted http request and send this to the hosted cloud server and access all the sensitive information that intent for web servers, some types of SSRF attack gives the permission to modify server data to attackers.

**Resources to learn-**

Website — [https://owasp.org/Top10/](https://owasp.org/Top10/)

Youtube playlist — [https://youtube.com/playlist?list=PLyqga7AXMtPOguwtCCXGZUKvd2CDCmUgQ](https://youtube.com/playlist?list=PLyqga7AXMtPOguwtCCXGZUKvd2CDCmUgQ)

Book — [https://rnpg.ir/Documents/WSTG-V4.2.pdf](https://rnpg.ir/Documents/WSTG-V4.2.pdf)

**Practice lab-**

Kontra OWASP Top 10 for Web — [https://application.security/free/owasp-top-10](https://application.security/free/owasp-top-10)

TryHackMe OWASP Top 10 — [https://tryhackme.com/room/owasptop10](https://tryhackme.com/room/owasptop10)

OWASP Mutillidae II —[http://128.198.49.198:8102/mutillidae/index.php?page=documentation/usage-instructions.php](http://128.198.49.198:8102/mutillidae/index.php?page=documentation/usage-instructions.php)
