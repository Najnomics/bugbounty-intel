# Subdomain Takeover in Azure Trafficmanager for Fun & Profit

- **Source URL:** https://padsalatushal.medium.com/subdomain-takeover-in-azure-trafficmanager-for-fun-profit-09c858ca3d0e?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250512230547/https://padsalatushal.medium.com/subdomain-takeover-in-azure-trafficmanager-for-fun-profit-09c858ca3d0e
- **Fetched:** 2026-12-12
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/4730 (id 4730)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Subdomain Takeover in Azure Trafficmanager for Fun & Profit

# Introduction:

In the dynamic world of cybersecurity, where vulnerabilities lurk in unexpected corners, the concept of subdomain takeovers has become a compelling arena for exploration. This article delves into a real-world scenario involving the Company’s infrastructure, unraveling the intricacies of subdomain takeovers within Azure Traffic Manager.

**The fundamentals seemed clear:** identify a dangling domain and claim it, then showcase a Proof of Concept (PoC). Yet, the execution proved more intricate than anticipated. I invested significant time in understanding the process of uploading a PoC across various Microsoft Azure Trafficmanager services. Given the scarcity of comprehensive resources available online and the inherent confusion in navigating this terrain, I felt compelled to document my journey to aid others facing similar challenges.

# So How did I find subdomain takeovers?

I was doing recon on a private target with a huge scope and assets on Bugcrowd. I fired up my VPS. collected the domains in scope and added them to a file and started my recon.

First I did Subdomain Enumeration with subfinder and assetfinder.

```
subfinder -dL domains.txt -all -recursive -o subs.txt
cat domains.txt | assetfinder --subs-only | tee -a subs2.txt
```
Then, I started combining and filtering them. Then I did an HTTP Probing with httpx.

```
cat subs.txt subs2.txt | sort -u | tee -a all-subs.txt
cat all-subs.txt | httpx | tee -a live-subs.txt
```
after checking live subdomains manually I found 3 subdomains that were giving 404. I ran the dig command on them.

- securemftpptemp.target.com -> azsu-tm-core-ngfw-emftpreprod-002.trafficmanager.net
- securemfttemp.target.com -> azsu-tm-core-ngfw-emft-002.trafficmanager.net
- ukras1.target.com -> azsu-tm-c-eucprod-infra-pulse-test.trafficmanager.net

i checked [https://github.com/EdOverflow/can-i-take-over-xyz](https://github.com/EdOverflow/can-i-take-over-xyz) for checking that those subdomains are vulnerable or not. but that doesn’t have docs about taking over the Azure trafficmanager.net service. then after a quick Google search, I found an amazing article about taking over Azure services. [https://godiego.co/posts/STO-Azure/](https://godiego.co/posts/STO-Azure/)

the domain points to a trafficmanager `CNAME` that doesn’t seem to be registered. To check it, I went to the Azure portal and tried registering it.

after successfully registering the Azure trafficmanager profile I set its outgoing endpoint to my VPS IP which is running an HTTP server with my POC code.

after a few minutes, I ran the dig command again to check.

then I quickly checked the subdomain and it worked.

I did the same process for the other two subdomains.

I quickly reported to a private program on Bugcrowd.

# **Timeline:**

01/12/2023 : Discover and takeover the subdomains

02/12/2023: Reported to bugcrowd

05/12/2023: Changed the state to **Triaged**

08/12/2023: Changed the state to **Resolved**
