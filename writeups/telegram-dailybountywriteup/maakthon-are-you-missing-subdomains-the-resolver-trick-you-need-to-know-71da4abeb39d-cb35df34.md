# Are You Missing Subdomains? The Resolver Trick You Need to Know!

- **Source URL:** https://medium.com/@maakthon/are-you-missing-subdomains-the-resolver-trick-you-need-to-know-71da4abeb39d?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250216214620/https://medium.com/@maakthon/are-you-missing-subdomains-the-resolver-trick-you-need-to-know-71da4abeb39d
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8784 (id 8784)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# **Are You Missing Subdomains? The Resolver Trick You Need to Know!**

When performing **subdomain enumeration**, the choice of **DNS resolver** can significantly impact the results. In this article, we will explore how different resolvers return varying numbers of subdomains and why using an **authoritative DNS server** (Second-Level Domain - **SLD**) provides better results.

*The DNS Resolver Comparison Experiment*


For this demonstration, we will use the [**dnscan**](https://github.com/rbsec/dnscan) tool to perform subdomain enumeration on the domain *sn.swisscom.com*. We’ll run the enumeration using the same [**wordlist**](https://wordlists-cdn.assetnote.io/data/manual/2m-subdomains.txt), but we’ll compare the results obtained from two different DNS resolvers:

1. Default Router Resolver (ISP-provided DNS)
2. Company’s Authoritative DNS Server (SLD DNS)

*How to Reach the Authoritative (SLD) DNS Server*


You can find the authoritative DNS server for a domain by looking up its NS (Name Server) records:

`nslookup -type=ns swisscom.com`
This will return the authoritative nameservers (e.g., dns1.swisscom.com, dns2.swisscom.com, dns3.swisscom.com), which you can use in your queries.

*How to Identify Your System or ISP DNS Resolver*


Your system typically uses your router’s DNS for queries, which then forwards them to your ISP or a configured public resolver. You can check your router’s DNS settings using:

- Linux:

`cat /etc/resolv.conf`
- Windows:

`ipconfig /all | findstr "DNS Servers"`
This will display the IP address of the DNS server your system is using.

*Using dnscan Tool*


1. Using the router’s default DNS resolver:

`python dnscan.py -d sn.swisscom.com -w wordlist.txt`
2\. Using the authoritative DNS servers for swisscom.com after converting them to IP Addresses.

`python dnscan.py -d sn.swisscom.com -R 193.222.76.54,138.190.34.204,138.190.34.196 -w wordlist.txt`
**Results:**

- **Router’s Resolver (ISP DNS): 6** subdomains found after filtering the duplicates.
- **Authoritative DNS (SLD Server): 18** subdomains found after filtering the duplicates.

## **Pro Tips:**

```
1. The bigger the wordlist, the more subdomains you will discover.
2. Recursive scans can sometimes reveal unique subdomains that are not picked up in initial scans, like (sub.sub.example.com).
3. Not all web apps work on the default ports (80 and 443). To maximize your results and uncover new discoveries, scan all ports to find hidden services.
```
*Why Does This Happen*


**+ Router DNS Resolver (ISP Resolver)**

- Uses caching for speed but may return outdated results.
- Might filter or block some subdomains.
- Relies on third-party DNS servers that may not provide full records.

**+ Authoritative DNS (SLD Name Server)**

- Directly manages all official subdomains.
- Provides more accurate and complete responses.
- No caching issues - queries return real-time results.

*Final Thoughts*


Selecting the right DNS resolver is key to accurate subdomain enumeration. Whether you’re working in **penetration testing** or pursuing **bug bounty hunting**, this simple adjustment can help you uncover hidden vulnerabilities and attack surfaces that others might overlook.

LinkedIn : [https://www.linkedin.com/in/abdalkarim](https://www.linkedin.com/in/abdalkarim/)
