# Threat Hunting for Network Based Attacks - LetsDefend [Part 2]

- **Source URL:** https://medium.com/@firdansp/threat-hunting-for-network-based-attacks-letsdefend-part-2-3817c9927dfc?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260518181725/https://medium.com/@firdansp/threat-hunting-for-network-based-attacks-letsdefend-part-2-3817c9927dfc
- **Fetched:** 2026-12-14
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/13451 (id 13451)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Threat Hunting for Network Based Attacks - LetsDefend \[Part 2\]🔥

This write-up is based on a training scenario from LetsDefend and is shared for educational purposes only.


Hello everyone,

I’m **Fir** (find me on [LinkedIn](https://www.linkedin.com/in/firdansp/)). In this article, I’ll continue my threat hunting investigation focusing on a DNS Server exploitation scenario.

In this lab, I analyzed **IPS/IDS alerts, DNS logs,** and **threat intelligence** to identify exploitation attempts and suspicious DNS record manipulation.

### 🧠 Hypothesis

Attackers could exploit vulnerabilities in DNS servers to gain control over DNS records, potentially redirecting traffic or establishing malicious infrastructure.

### Step 1 : Identifying Critical Vulnerability

I started by analyzing IPS/IDS alerts related to DNS server activity. This indicates an attempt to exploit a **critical RCE vulnerability (SigRed)** on the DNS server.

```
CVE : CVE-2020-1350
Detection time : Aug 19, 2024 @ 17:28:39.956
Signature : ET EXPLOIT Microsoft Windows DNS Server SIG Record Parsing RCE Attempt
```
### Step 2 : Attacker Identification

Confirms the activity is linked to a **known threat actor group.**

```
Source IP: 92.8.100.23
Threat actor : APT-M070
```
### Step 3 : DNS Record Manipulation

Next, I investigated DNS server logs for suspicious changes. This suggests **DNS hijacking / record poisoning activity**

```
Record deleted: ghsprofessional.company.local
Record added: ghsprofessional.company.local
Record type: A
New IP: 147.23.7.30
```
### Step 4 : Network Correlation

I then analyzed communication to the suspicious IP. Indicates multiple systems attempted communication, but access was **blocked by firewall.**

```
Number of communicating IPs: 4
Firewall action : deny
```
### Conclusion

This investigation highlights a critical DNS-based attack scenario where attackers attempted to exploit the **CVE-2020–1350 (SigRed)** vulnerability. The activity was linked to the **APT group APT-M070**, indicating a targeted and potentially advanced attack. DNS logs revealed suspicious record manipulation, where a legitimate domain entry was replaced with a malicious IP address, suggesting possible DNS hijacking. Multiple internal systems attempted to communicate with this IP, but the firewall successfully blocked the connections. This case shows how compromising DNS infrastructure can enable attackers to redirect traffic and expand their access within the network.

Thanks for reading! If you’re learning **threat hunting** or **SOC analysis,** feel free to share your thoughts in the comments 👋

What kind of attack scenario are you exploring next? 🔥
