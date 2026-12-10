# From Recon to RCE

- **Source URL:** https://medium.com/@0xEsso/from-recon-to-rce-how-i-scored-my-first-critical-bugintroduction-a740ff8b2d6b?source=rss------bug_bounty-5
- **Fetched from:** https://medium.com/feed/@0xEsso
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:**  (id 11347)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
### From Recon to RCE: How I Scored My First Critical Bug

### Introduction

My name is Eslam, known as 0xEsso, and I work as an ethical hacker specializing in penetration testing. In this write-up, I’ll share the journey of how I discovered my first P1 (Critical) Remote Code Execution (RCE) bug through an OS command injection vulnerability in a public bug bounty program. This write-up is intended to provide a clear and engaging explanation for the community

### What is OS Command Injection?

OS Command Injection is a critical security vulnerability that allows an attacker to execute arbitrary operating system commands on a target server. This occurs when an application improperly handles user input, passing it directly to system commands without proper sanitization. For example, if a web application takes user input and uses it in a command like ping \[user\_input\], an attacker could manipulate the input to execute malicious commands, such as listing sensitive files or gaining unauthorized access to the server.

This vulnerability is particularly dangerous because it can lead to full system compromise, making it a prime target for attackers and a high-priority issue for bug bounty hunters.

### The Scenario: How I Found the Bug

After a brief hiatus from bug hunting, I returned to the scene with renewed enthusiasm and joined a public bug bounty program on Bugcrowd. I selected a target with a broad scope that included reconnaissance (recon) as part of the process. Among the assets was a domain: example.com. After exhausting other assets, I focused on this domain as my final target.

### Step 1: Reconnaissance with FOFA

To start, I used FOFA, a powerful search engine for cybersecurity reconnaissance, with the following dork to identify valid subdomains:

domain="example.com" && "200"

This query returned several subdomains with HTTP 200 status codes, indicating active pages. One subdomain caught my attention: sub.example.com. Visiting it redirected me to a login page at /login/. This was my first clue that the target might have something interesting to explore.

### Step 2: Fuzzing and Discovering the CMS

I began fuzzing the subdomain to uncover hidden directories and files. During this process, I discovered a directory called /CmsPages/, which also contained a login page at /CmsPages/logon.aspx. The .aspx extension immediately suggested that the application was built on the .NET framework, a common platform for web applications.

### Step 3: Targeted Fuzzing for .aspx Files

Knowing the application was likely running on .NET, I narrowed my fuzzing to focus exclusively on .aspx files. This approach yielded several results, including:

- logon.aspx
- blank.aspx
- …and others

I manually inspected each file, but none initially showed promise. However, one file stood out: test.aspx. When I accessed it, I was shocked to find a page that hinted at the possibility of command execution.

### **Step 4: Confirming the Vulnerability**

The test.aspx page appeared to allow direct input for executing commands. Recognizing that the server was running Windows, I tested a simple command: dir. To my astonishment, the response displayed a directory listing, revealing sensitive server information right before my eyes.

This was a clear case of OS command injection, enabling Remote Code Execution (RCE). I had stumbled upon a critical vulnerability that could potentially allow an attacker to take full control of the server.

### Step 5: Reporting and the Outcome

I promptly reported the vulnerability to the Bugcrowd program. Initially, the report was rejected without a clear reason, which was frustrating. However, after submitting a request for review, Bugcrowd reopened the case. The client responded, stating they were already aware of the issue internally — a common response in bug bounty programs. Despite this, they accepted the report as a P2 (High) vulnerability, even though I believed it qualified as a P1 (Critical) due to its RCE impact. Nevertheless, I was thrilled to have my first critical bug validated!

### Lessons Learned

This experience taught me several valuable lessons:

1. **Recon is Key**: Using tools like FOFA for reconnaissance helped uncover hidden subdomains that were critical to finding the vulnerability.
2. **Targeted Fuzzing**: Narrowing my fuzzing to specific file types (like .aspx) based on the technology stack saved time and led me to the vulnerable endpoint.
3. **Advocacy Matters**: Requesting a review for a rejected report can make a difference, as it did in this case.

### Conclusion

Finding my first P1 RCE bug was an exhilarating milestone in my bug bounty journey. It reinforced the importance of combining thorough reconnaissance, targeted testing, and persistence. I hope this write-up inspires other bug hunters to keep exploring, experimenting, and reporting responsibly.

If you’d like to connect or follow my bug bounty adventures, you can find me on LinkedIn: [(0xEsso)](https://www.linkedin.com/in/0xEsso).

Happy hunting, and may you find your own critical bugs!
