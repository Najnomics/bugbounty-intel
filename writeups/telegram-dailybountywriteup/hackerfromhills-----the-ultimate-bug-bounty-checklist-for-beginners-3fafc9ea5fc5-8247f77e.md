# ️ The Ultimate Bug Bounty Checklist for Beginners

- **Source URL:** https://medium.com/@hackerfromhills/%EF%B8%8F-the-ultimate-bug-bounty-checklist-for-beginners-3fafc9ea5fc5?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905104404/https://medium.com/@hackerfromhills/%EF%B8%8F-the-ultimate-bug-bounty-checklist-for-beginners-3fafc9ea5fc5
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9719 (id 9719)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 🛡️ The Ultimate Bug Bounty Checklist for Beginners

*Everything You Need to Start Hunting Bugs Like a Pro*

## 🧭 Introduction

Bug bounty programs offer ethical hackers and cybersecurity enthusiasts the opportunity to discover and report security vulnerabilities in exchange for rewards. Whether you’re just getting started or looking to improve your process, having a comprehensive, structured approach is key to success.

This guide is designed to provide a **step-by-step bug bounty checklist** for beginners, from reconnaissance to responsible disclosure — and everything in between.

## ✅ 1. Understand the Scope Thoroughly

Before launching any tests, **read the rules and scope** of the program carefully. This avoids legal issues and ensures you stay within permitted boundaries.

## 🔍 Key Points:

- **In-Scope Assets**: Domains, subdomains, IPs, APIs, and mobile apps that are authorized for testing.
- **Out-of-Scope Assets**: Anything outside the approved list. Testing these can lead to bans or legal actions.
- **Targeted Vulnerabilities**: Some programs prioritize high-impact bugs and may ignore low-severity findings like `Clickjacking`.

## 🧠 Pro Tip:

Use a **scope tracking sheet** to document in-scope domains, notes, and live hosts for each program.

## 🔎 2. Initial Reconnaissance

Recon is the foundation of successful bug hunting. The more information you gather, the better your chances of finding valuable vulnerabilities.

## 🛠️ Recon Tools:

- **Subdomain Enumeration**: `Amass`, `Sublist3r`, `crt.sh`, `Assetfinder`, `Subfinder`
- **WHOIS Lookup**: `whois.domaintools.com` or `whois` CLI
- **DNS Recon**: `dnsenum`, `dnsrecon`, `dig`, `MassDNS`
- **Directory Brute-Forcing**: `Dirsearch`, `Gobuster`, `feroxbuster`
- **JS File Analysis**: Look into public JS files using tools like `LinkFinder` or `SecretFinder` to discover hidden endpoints or keys.

## 🧬 3. Fingerprinting & Tech Stack Discovery

Identify the technologies, CMS, or frameworks being used. This gives you clues about potential known vulnerabilities.

## 🔧 Tools to Use:

- **Wappalyzer**, **BuiltWith** — Browser extensions to detect CMS and web frameworks.
- **WhatWeb**, **Nmap**, **Wig** — For identifying server software, open ports, and services.
- **Shodan**, **Censys** — For Internet-wide search of vulnerable or exposed assets.

## 🐞 4. Test for Common Web Vulnerabilities

Once reconnaissance is complete, start testing for well-known vulnerabilities, manually and with tools.

## a) Cross-Site Scripting (XSS)

- Test for Reflected, Stored, and DOM-based XSS.
- Tools: `XSStrike`, `Dalfox`, `Kiterunner`, or manual payloads (`"><script>alert(1)</script>`)

## b) SQL Injection (SQLi)

- Inject payloads in form fields, URL parameters, and cookies.
- Tools: `SQLmap`, `Burp Suite`, manual payload crafting

## c) Cross-Site Request Forgery (CSRF)

- Target password resets, email changes, etc.
- Test using `Burp Collaborator`, manually crafted HTML forms

## d) File Upload Vulnerabilities

- Try uploading `.php`, `.html`, or `.htaccess` files
- Tools: `Burp Suite`, custom payloads, `ExifTool` (to inject PHP in metadata)

## e) Insecure Direct Object Reference (IDOR)

- Manipulate parameters like `user_id`, `invoice_id`, etc.
- Tools: Manual testing, `Autorize` Burp extension

## f) Broken Authentication / Session Management

- Test for weak password policies, token leakage, session fixation.
- Tools: `JWT.io`, `Burp Suite`, session manipulation tools

## 🤖 5. Automated Scanning (Supplementary Use Only)

Automation helps speed up recon and scanning but should **never replace manual testing**.

## Recommended Tools:

- **OWASP ZAP** — Free and great for beginners
- **Nessus** — Network-level vulnerability scanning
- **Nikto** — Fast scanner for outdated server software
- **Burp Suite Pro** — With scanner, Collaborator, and extensions like `ActiveScan++`

## 📝 6. Professional Vulnerability Reporting

Your findings are only valuable if clearly communicated. A well-structured report increases the chances of getting accepted (and rewarded).

## 🧾 Reporting Checklist:

- **Title**: Clear and concise vulnerability name
- **Summary**: What the issue is and how it affects the system
- **Steps to Reproduce**: Click-by-click or API-level steps
- **Proof of Concept (PoC)**: Screenshots, payloads, videos, curl commands
- **Impact Assessment**: Severity level (low, medium, high, critical) with explanation
- **Remediation Advice**: Optional, but helpful for developers

## ♻️ 7. Handling Duplicates

Duplicates are common in bug bounty programs.

## 💡 How to Handle:

- Don’t take it personally — thank the triage team.
- Check if your recon or testing methods need improvement.
- Use this as a learning opportunity to go deeper next time.

## ☯️ 8. Staying Ethical & Professional

Ethical hacking is based on **trust**. Always:

- **Follow the rules**: Respect the scope and program policies.
- **Never test unauthorized targets**.
- **Avoid automated scanning that disrupts service**.
- **Don’t publicly disclose** bugs before coordinated disclosure.
- **Stay polite and professional** in all communications.

## 🚀 9. Continuous Learning

Bug hunting is a skill that sharpens with practice and study. Stay current with the latest techniques, tools, and vulnerabilities.

## 📚 Resources:

- **TryHackMe**, **Hack The Box**, **PortSwigger Labs**
- **Web Security Academy** — PortSwigger’s free interactive platform
- **Books**: *The Web Application Hacker’s Handbook*, *Bug Bounty Bootcamp*
- **Communities**: r/bugbounty (Reddit), Bugcrowd Forum, HackerOne Discord
- **Follow Experts**: @nahamsec, @LiveOverflow, @intigriti, @Jhaddix

## 🧠 Bonus: What Most Beginners Miss

- **Asset Inventory**: Always keep track of new subdomains or endpoints over time
- **Mobile App Testing**: Tools like `MobSF`, `APKTool`, `Burp Suite` for testing APIs
- **Rate Limiting & Bruteforce Checks**: Test API endpoints with tools like `ffuf`, `hydra`
- **CORS Misconfigurations**: Test for misconfigured cross-origin policies
- **Exposed Credentials & Secrets**: Use `GitHub dorks`, `truffleHog`, or `Gitleaks`

## 🏁 Conclusion

Bug bounty hunting is a journey — part curiosity, part skill, and a whole lot of persistence. This checklist serves as a roadmap for beginners who want to approach their targets systematically and ethically. Stick to the plan, keep sharpening your skills, and most importantly — **stay curious and ethical**.

**Happy Hunting, Hacker! 👾**

## 🧩 Want a Free Bug Bounty Tracker or Reporting Template?

Drop a comment or connect with me on [LinkedIn](https://www.linkedin.com/in/badal-kathayat-hackerfromhills/) — I’ve got something for you!
