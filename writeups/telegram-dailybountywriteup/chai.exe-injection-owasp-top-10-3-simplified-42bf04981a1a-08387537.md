# Injection (OWASP Top 10 #3) — Simplified

- **Source URL:** https://medium.com/@chai.exe/injection-owasp-top-10-3-simplified-42bf04981a1a?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250828223756/https://medium.com/@chai.exe/injection-owasp-top-10-3-simplified-42bf04981a1a?source=rss------bug_bounty-5
- **Fetched:** 2026-12-15
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10923 (id 10923)
- **Method:** trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Injection (OWASP Top 10 #3) — Simplified

The OWASP Top 10 are the most researched and documented web application vulnerabilities. Injection is #3 on the list. This article simplifies the vulnerability for myself and others looking to commit it to memory.

Let’s dive right in.

## What is an injection?

An **injection** occurs when an adversary submits malicious input into a web application, causing it to interpret that input as part of a command or query and execute unintended actions.

**Examples:**

- **SQL Injections:** These occur when a web application allows user-controlled input to be included in a database query without proper validation. An adversary can inject malicious SQL code to view, modify, or delete data they shouldn’t have access to (e.g., account credentials or sensitive personal information).
- **Command Injections:** These happen when user input is interpreted as system commands without appropriate validation. An adversary can exploit this vulnerability to run arbitrary commands on the server, potentially gaining access to sensitive data or full system control.

**Remediations:**

- **Implementing whitelists** to only permit trusted and expected input.
- **Sanitize input** by stripping or escaping potentially dangerous characters before processing.

**Note:** *Escaping* means marking special characters in user input so they are treated as plain text, rather than being interpreted as part of a command or code.

### **Example of Exploiting Command Injections**

An adversary who exploits a Bash feature called **inline commands**, which lets one run a command inside another command using the format *$(command)*. In the **cowsay** app, this can be abused by injecting input like `$(whoami)`. Bash will execute the inner command first, then pass its result into the outer command. The trick allows adversaries to run arbitrary commands on the server by hiding them inside user input. The **cowsay** cow would say whatever the command returns. 🐮💬

### **Example Write-up**

I used TryHackMe’s OWASP Top 10 2021 room to create a full write-up example for this vulnerability. The challenge focuses on exploiting a Bash feature called inline commands through the cowsay application.

📝 Full write-up on my GitHub: [https://github.com/chaiexe/TryHackMe-Write-ups/tree/main/OWASP-Top-10-2021/03-Injection](https://web.archive.org/web/20250828223756/https://github.com/chaiexe/TryHackMe-Write-ups/tree/main/OWASP-Top-10-2021/03-Injection)

— — — — — — — — — — — — — — — — — — — — — — — — — — — — — — — —

I hope this article and my write-up gave you a clearer understanding of injections, and that you enjoyed learning about it as much as I did.

Until next time! ☕
