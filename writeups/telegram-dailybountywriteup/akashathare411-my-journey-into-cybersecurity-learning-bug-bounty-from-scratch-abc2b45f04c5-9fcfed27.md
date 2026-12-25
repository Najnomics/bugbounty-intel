# My Journey into Cybersecurity

- **Source URL:** https://medium.com/@akashathare411/my-journey-into-cybersecurity-learning-bug-bounty-from-scratch-abc2b45f04c5?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240817130306/https://medium.com/@akashathare411/my-journey-into-cybersecurity-learning-bug-bounty-from-scratch-abc2b45f04c5
- **Fetched:** 2026-12-25
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/6848 (id 6848)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# My Journey into Cybersecurity: Learning Bug Bounty from Scratch

**Introduction**

Hello, everyone! My name is Akash Athare, and I’m excited to share my journey into the world of cybersecurity with you. I recently took admission for my master’s in Cybersecurity, and my college starts after August 15th. As a newbie hacker, I’m learning everything from scratch about hacking and bug bounties. I’m also documenting my journey on [GitHub](https://github.com/AkashA1511/100DaysOfCybersecurity). Today, I’d like to share what I learned about Bug Bounty and the basics of reconnaissance.

**What is Bug Bounty?**

Bug bounty programs are initiatives offered by organizations to reward individuals who identify and report vulnerabilities or bugs in their software, websites, or applications. These programs are an excellent way for ethical hackers to gain recognition and monetary rewards while helping organizations improve their security.

**Types of Bug Bounties:**

1. **Public Bug Bounty Programs:** These are open to anyone and typically listed on platforms like HackerOne or Bugcrowd.
2. **Private Bug Bounty Programs:** These are invitation-only programs where selected researchers are invited to test the security of an organization’s assets.

**Finding Bugs:**

To participate in bug bounty programs, hackers follow a structured approach to identify vulnerabilities. This often involves:

1. **Reconnaissance:** Gathering information about the target.
2. **Scanning:** Identifying potential points of entry.
3. **Exploitation:** Attempting to exploit vulnerabilities.
4. **Reporting:** Documenting and reporting the findings to the organization.

**Rewards:**

Rewards in bug bounty programs can vary widely based on the severity of the discovered vulnerability and the organization’s budget. They can range from a few hundred dollars to tens of thousands of dollars for critical findings.

**My Learning Journey:**

# Reconnaissance

Reconnaissance is the initial phase of a bug bounty hunt where you gather as much information as possible about the target. It helps in understanding the target’s structure and identifying potential vulnerabilities. Here are some basics I noted down:

## Types of Reconnaissance:

1. **Passive Reconnaissance:** This method involves gathering information about the target without their knowledge. It includes techniques like searching public records, using search engines, and analyzing social media profiles.

**2. Active Reconnaissance:** In this approach, the target is aware of your activities. It involves direct interaction with the target, such as scanning their network and systems.

**Subdomain Enumeration:**

Subdomain enumeration is the process of finding associated subdomains of a target domain. This helps in expanding the attack surface and discovering additional entry points. Here are the steps and tools for subdomain enumeration:

# Steps to Find Subdomains:

1. **Gather All Information:**

Collect initial data about the target domain.

**Online Tools:**

- **CRT.SH:** [crt.sh](https://crt.sh/)
- **CENSYS:** [censys.io](https://censys.io)
- **CertSpotter:** [sslmate.com/certspotter](https://sslmate.com/certspotter)

**Public Data Repositories:**

- **VirusTotal:** [Virustotal.com](http://virustotal.com)
- **ThreatCrowd:** [www.threatcrowd.org](http://www.threatcrowd.org)
- **SecurityTrails:** [securitytrail.com](https://securitytrail.com)

**Use Subdomain Enumeration Tools:**

**Sublist3r:**

`sublist3r -d example.com`
**Amass:**

`amass enum -d example.com`
**Subfinder:**

`subfinder -d example.com`        **Google Dorking:**

Google Dorking is a technique that uses specific search queries to find information that is not readily available through normal searches. It helps in uncovering hidden data and vulnerabilities.

Example Query:

`site:Paytm.com`
**Brute Force Subdomains:**

Brute-forcing involves using tools to guess subdomains by generating numerous requests.

**Tools for Brute Forcing Subdomains:**

- **Wfuzz**
- **Ffuf**
- **Dnsrecon**

As a newbie hacker, I’m excited to learn and grow in the field of cybersecurity. Bug bounty hunting is a thrilling and rewarding endeavor that not only helps improve security but also hones my skills. I hope this blog provides you with some insights into bug bounty hunting and reconnaissance. Follow my journey as I continue to explore and document my learning experiences on GitHub. Happy hacking!
