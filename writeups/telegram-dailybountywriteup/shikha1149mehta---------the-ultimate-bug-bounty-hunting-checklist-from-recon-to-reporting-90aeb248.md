# ️‍♀️ The Ultimate Bug Bounty Hunting Checklist

- **Source URL:** https://medium.com/@shikha1149mehta/%EF%B8%8F-%EF%B8%8F-the-ultimate-bug-bounty-hunting-checklist-from-recon-to-reporting-99010d5402f3?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905212948/https://medium.com/@shikha1149mehta/%EF%B8%8F-%EF%B8%8F-the-ultimate-bug-bounty-hunting-checklist-from-recon-to-reporting-99010d5402f3
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10089 (id 10089)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 🕵️♀️ The Ultimate Bug Bounty Hunting Checklist: From Recon to Reporting

**Ever wondered how ethical hackers dig up hidden vulnerabilities and earn bounties for doing so?**

Bug bounty hunting is more than just poking around websites — it’s a structured, strategic game of cat-and-mouse with real stakes and real rewards.

In this post, I’ve compiled a **simple but powerful checklist** for aspiring and intermediate bug bounty hunters. It guides you through essential attack vectors, reconnaissance strategies, and the art of crafting solid vulnerability reports.

Let’s jump into the mindset, methods, and madness of bug bounty hunting.

## 🌐 What Happens When You Visit a Website?

Understanding how the web works gives you an edge in spotting weaknesses. Here’s what’s going on under the hood:

1. **Domain Extraction** — Pull the domain from the URL.
2. **DNS Resolution** — Domain is resolved to an IP address.
3. **TCP Handshake** — A connection is made to port 80/443.
4. **HTTP Request Sent** — Browser sends a GET/POST request.
5. **Server Responds** — Often with HTML, JSON, etc.
6. **Browser Renders Content** — JavaScript, DOM, APIs are loaded.

This flow helps identify potential breakpoints — ideal for injecting malicious requests.

## 🎯 Vulnerabilities to Hunt For (And How to Find Them)

## 🧭 Open Redirect

- Watch for GET requests with `redirect=` or similar.
- Test by injecting `@`, `.` or full URLs like [https://evil.com](https://evil.com.)
[.](https://evil.com.)
- Pay attention to 3rd-party services — each one adds potential attack surface

## 💉 HTTP Parameter Pollution

- Look for URLs with query strings like `id=123`.
- Inject multiple parameters (`id=123&id=456`) or test altered values.
- Common in services that call external APIs.

## 🔁 Cross-Site Request Forgery (CSRF)

- Check for tokens: `X-CSRF-TOKEN`, `form-id`, etc.
- Look for unsafe GET requests that change data.
- Test APIs too — especially if the token appears in the URL.
- Inspect cookie attributes like `SameSite` and use Burp/ZAP to monitor.

## ✍️ HTML Injection & Content Spoofing

- Try injecting special characters or HTML like `<h1>Hello</h1>`.
- Look for inputs or URL parameters that are rendered back in the DOM.
- Test encoded input (`%2F`) and see how it's interpreted.

## ↩️ Carriage Return Line Feed (CRLF) Injection

- Inject `%0D%0A` in inputs reflected in headers (e.g. Set-Cookie).
- Try inserting new headers or entire HTTP responses.
- Bypass filters using double encoding or multibyte characters.

## 🧨 Cross-Site Scripting (XSS)

- Test reflected and stored inputs in HTML and JS contexts.
- Tailor payloads to where they’ll appear (DOM, script tags, attributes).
- Use developer tools and Burp to identify reflection points.
- Test URL parameters, form fields, and APIs.

## 🧩 Template Injection

- Try payloads like `{{7*7}}` to test for logic execution.
- Check for `dangerouslySetInnerHTML` (React) or sandbox bypasses (Angular).
- Determine the templating engine/version and try version-specific exploits.

## 🐘 SQL Injection

- Fuzz input fields, URLs, or headers for anomalies.
- Use `sleep(5)` or `' OR 1=1 --` to test behavior.
- Decode parameters before injecting, then re-encode to match the original format.
- Try array inputs like `name[]=admin`

## 🌍 Server-Side Request Forgery (SSRF)

- Look for inputs that accept URLs (e.g., image uploads, webhooks).
- Try pointing requests to `127.0.0.1` or internal services.
- Use your domain to receive DNS lookups (`sub.attacker.com`).
- Try blind SSRF via response timing or error-based detection.

## 📦 XML External Entity (XXE)

- Upload `.docx`, `.xml`, or `.pptx` files—these are often parsed as XML.
- Inject DTDs or external entities to access files or make HTTP requests.

## 💣 Remote Code Execution (RCE)

- Inject commands like`: ls`, `&& whoami`, or backticks.
- Often found in command-executing endpoints or file uploads.
- Search for known vulnerable software or exposed internal APIs.
- Use tools like Nmap and Sublist3r for deeper recon.

## 🧠 Advanced Logic & Misconfigurations

## 🔐 Insecure Direct Object References (IDOR)

- Look for ID-like parameters: `user_id=123`.
- Change values manually or automate with Burp Intruder.
- Register two accounts to test access between them.
- Use tools like **AuthMatrix**, **Autorize** for automation.

## 🔄 Race Conditions

- Identify endpoints where timing matters (redeem codes, balance transfer).
- Use Burp Intruder or parallel scripts to flood requests.
- Think about how developers may have written the logic — any assumptions?

## 🌐 Subdomain Takeover

- Use `KnockPy`, `Amass`, `crt.sh` to find subdomains.
- Check if DNS points to services like S3 or GitHub Pages but aren’t claimed.
- Register the service and confirm takeover via CNAME or content injection.

## 🔓 OAuth Misconfigurations

- Play with `redirect_uri` parameters—try `@attacker.com` or encoded URLs.
- Look for improperly validated custom flows.
- Explore forgotten or legacy assets that use OAuth.

## 🛠 App Logic & Config Bugs

- Explore non-UI API endpoints using proxy tools.
- Compare behavior across mobile/web apps.
- Use dev tools or grep JS files for hidden endpoints (`POST`, `fetch()`).
- Test disabled UI features or expired token reuse.
- Check for 2FA logic errors, token abuse, or permission bypass.

## 🧾 Vulnerability Reporting: Do It Right

Reporting a bug well can make the difference between a rejection and a reward:

- **Follow Program Rules** — Read their policy.
- **Detail Everything** — URLs, parameters, headers, payloads.
- **Include Env Info** — OS, browser, app version.
- **Proof of Concept** — Steps to reproduce the bug.
- **Impact Analysis** — Why this matters.
- **Proposed Fix** — Suggest a mitigation if you can.
- **Be Respectful** — No drama. Just facts.
- **Appeal Smartly** — If rejected, resubmit with clarification and evidence.

## 🔧 Must-Have Tools

## Web Proxies

`Burp Suite`, `ZAP`, `Charles`, `Wireshark`, `Fiddler`

## Recon

`Amass`, `crt.sh`, `KnockPy`, `SubFinder`, `Shodan`

## Discovery & Enumeration

`Gobuster`, `SecLists`, `Wfuzz`, `EyeWitness`, `WhatCMS`

## Scanning

`Nmap`, `Masscan`

## Exploitation

`sqlmap`, `XSSHunter`, `CyberChef`, `Gitrob`, `Ysoserial`

## Mobile

`dex2jar`, `JD-GUI`, `Hopper`

## Browser Add-ons

`FoxyProxy`, `Wappalyzer`, `User Agent Switcher`

## 🚀 Final Thoughts

Bug bounty hunting is part science, part art, and 100% patience. Learn how the web works, practice methodically, write professional reports, and be persistent. Even small bugs can lead to big bounties — and more importantly, safer systems.

Whether you’re chasing a $50 payout or uncovering a zero-day, stay curious, stay ethical, and stay learning.
