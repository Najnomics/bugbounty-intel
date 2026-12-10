# OS Command Injection — When User Input Hijacks the Terminal

- **Source URL:** https://medium.com/@sachinpv2004/os-command-injection-when-user-input-hijacks-the-terminal-340a8a5315a8?source=rss------bug_bounty-5
- **Fetched from:** https://medium.com/feed/@sachinpv2004
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:**  (id 10010)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
### 💣 OS Command Injection — When User Input Hijacks the Terminal

OS Command Injection might seem like a dusty old vulnerability, but it still *wrecks servers, earns bounties, and exposes sensitive data* in 2025. In this write-up, we’ll break it down simply with real POCs, testing tips, and defense strategies.

### 🧠 What is OS Command Injection?

OS Command Injection is a vulnerability where an attacker can **inject and execute system-level commands** on the server — because user input was trusted *way too much*.

*If your server runs ping \<user\_input>, and the user controls that input... you're already in danger.*

**For example**

`os.system("ping " + user_input)`
If the input is:

127.0.0.1; whoami

Then this gets executed:

ping 127.0.0.1; whoami

💥 Boom! The attacker just ran a command on your server.

### 🛠️ Where Does It Happen?

Command Injection usually occurs when:

- User input is passed to shell commands like ping, cat, ls, curl, tar, etc.
- Developers use system(), exec(), popen(), Runtime.exec(), etc. without sanitizing input.

🧩 **Common vulnerable features:**

- IP ping tools
- Log viewers
- File readers/converters
- PDF/image processors
- Backup or cron systems

### ⚠️ Consequences of OS Command Injection

- Remote Code Execution (RCE)
- Sensitive data theft
- Shell access (reverse shells)
- Full server compromise
- Privilege escalation (if app runs as root)

### 🔗 Chaining OS Command Injection with Other Vulnerabilities

OS Command Injection rarely lives in isolation. It’s often **combined with other vulnerabilities** to achieve even greater impact and higher criticality.

Here’s how chaining works and why it matters:

**Authentication Bypass + Command Injection:**

- If you find OS command injection behind an auth wall, but also discover an auth bypass, suddenly **anyone** can exploit it. This jumps severity from *High* to *Critical*.

**File Upload Vulnerability + Command Injection:**

- An insecure file upload lets an attacker upload a malicious script or crafted image, triggering command injection via processing tools (e.g., image or PDF converters). This can lead to **complete server takeover**.

**SQL Injection + Command Injection:**

- Sometimes SQLi lets you write to files or execute OS commands indirectly. Combined, this can escalate from a data leak to full RCE.

**SSRF + Command Injection:**

- Server-Side Request Forgery can allow attackers to reach internal services where command injection exists but is not externally accessible.

**Insecure Deserialization + Command Injection:**

- Unsafe deserialization may lead to arbitrary code execution, which can be combined with command injection payloads to bypass security controls or sandboxing.

### 🔥 Why Does Chaining Increase Criticality?

Because each vulnerability on its own might have limited scope or require authentication, but chaining removes those limitations:

- It widens the attack surface
- It bypasses protections like authentication, IP restrictions, or input filters
- It elevates attacker privileges from user to admin or root
- It can lead to full infrastructure compromise

As a result, your severity rating must reflect the entire attack chain, not just the individual vulnerability.

### 🔎 Real-World Examples

📸 **CVE-2021–22205 — GitLab RCE**

GitLab used ExifTool to process images. An attacker uploaded a malicious image triggering command execution.

🚘 **Tesla Bug Bounty Payout — Command Injection**

Researchers found command injection in internal APIs. Reverse shells, data access, full system pwnage.

🧑🌾 **Smart Farming API**

An unauthenticated user could supply a custom hostname that was directly passed to os.system(). From there? Reverse shell, internal network scans, and pivoting.

### 🧩 Types of Command Injection

There are mainly two types:

1️⃣ **Blind Command Injection**

You don’t see the output directly, but commands still execute. Useful for reverse shells or out-of-band callbacks.

2️⃣ **Classic Command Injection**

You directly see command output in the response (e.g., on a web page or terminal output).

### 🧪 How to Test for It?

#### 1️⃣ Using Burp Suite

Steps:

- Intercept a request (e.g., ping form)
- Send to Repeater
- Modify input like any of :

127.0.0.1 && whoami

127.0.0.1 | id

127.0.0.1; uname -a

#### 2️⃣ Python Script (Injection Testing)

import requests

url = "http://target.com/ping"

payload = "127.0.0.1; whoami"

res = requests.get(url, params={"ip": payload})

print(res.text)

➡️ Look for signs of command execution in the output (uid=, root, etc.)

### 🕵️♂️ Real Attack Scenario

**Web App Ping Tool**

URL :

[http://example.com/ping?ip=127.0.0.1](http://example.com/ping?ip=127.0.0.1)

Injection :

[http://example.com/ping?ip=127.0.0.1;cat](http://example.com/ping?ip=127.0.0.1;cat) /etc/passwd

Output :

root:x:0:0:root:/root:/bin/bash

### Mitigation

✅ **Avoid using system calls with user input**

Prefer safe libraries (e.g., use Python’s subprocess.run(\["ping", ip\]) instead of system())

✅ **Input Validation**

Use allow-lists. Only allow formats like IPs, domain names, etc.

✅ **Run apps with least privilege**

The app should not run as root/system.

✅ **Use containers or sandboxes**

Limit the damage if an injection does occur.

#OSCommandInjection #BugBounty #CyberSecurity #WebAppSecurity #BurpSuite #RCE #SecurityTesting
