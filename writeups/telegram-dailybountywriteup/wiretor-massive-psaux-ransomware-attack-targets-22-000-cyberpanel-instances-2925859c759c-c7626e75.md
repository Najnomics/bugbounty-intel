# Massive PSAUX Ransomware Attack Targets 22,000 CyberPanel Instances!

- **Source URL:** https://medium.com/@wiretor/massive-psaux-ransomware-attack-targets-22-000-cyberpanel-instances-2925859c759c?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20241106211038/https://medium.com/@wiretor/massive-psaux-ransomware-attack-targets-22-000-cyberpanel-instances-2925859c759c
- **Fetched:** 2026-12-24
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7706 (id 7706)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 🚨 Massive PSAUX Ransomware Attack Targets 22,000 CyberPanel Instances! 🚨

# [WIRE TOR — The Ethical Hacking Services](https://www.linkedin.com/company/wiretor/)

In a significant cybersecurity breach, over 22,000 CyberPanel instances have been targeted in a widespread PSAUX ransomware attack, exploiting critical vulnerabilities that have left countless servers offline. This alarming incident underscores the urgent need for enhanced cybersecurity measures.

# What Happened? 🛑

On October 29, 2024, security researcher DreyAnd revealed that CyberPanel versions 2.3.6 and potentially 2.3.7 suffer from multiple security flaws that allow unauthenticated remote root access. The vulnerabilities include:

- Defective Authentication: User authentication checks are performed separately for each page, leaving certain routes vulnerable.
- Command Injection: Poor input sanitization on unprotected pages enables arbitrary command execution.
- Security Filter Bypass: The security middleware inadequately filters HTTP methods, allowing attackers to bypass protections.

# The Impact 💥

The ramifications of these vulnerabilities are severe, with 21,761 instances initially exposed online. Nearly half of these vulnerable servers were located in the United States. Cybersecurity researcher Gi7w0rm reported that these instances managed over 152,000 domains and databases, making the attack particularly impactful.

After the attack, the number of exposed instances dwindled to just about 400, indicating that threat actors swiftly exploited these vulnerabilities to deploy the PSAUX ransomware. This malware encrypts files on compromised servers, demanding ransom through a ransom note left in multiple locations.

# What Can You Do? 🔒

Given the ongoing exploitation of CyberPanel flaws, [users are strongly advised](https://www.linkedin.com/company/wiretor) to upgrade to the latest version immediately. The CyberPanel developers have already addressed some of the security issues, but no official [CVE](https://www.linkedin.com/company/wiretor) has been released yet.

For businesses and organizations, this incident highlights the critical need for [penetration testing](https://www.linkedin.com/company/wiretor) and robust security measures to defend against such ransomware threats. At [Wire Tor](https://www.linkedin.com/company/wiretor), we offer specialized [pentest services](https://www.linkedin.com/company/wiretor) to help you identify and mitigate vulnerabilities before they can be exploited by malicious actors.

# Stay Secure! 🔐

As the cyber threat landscape evolves, it’s crucial to stay informed and proactive. Regular updates and security assessments can make a significant difference in protecting your digital assets. For more information on our [pentest services](https://www.linkedin.com/company/wiretor) and how we can help secure your infrastructure, visit [Wire Tor](https://www.wiretor.com/).
