# Understanding DNS for Bug Bounty Hunting

- **Source URL:** https://medium.com/@mastergojo122/understanding-dns-for-bug-bounty-hunting-428ec422aac6?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250103180022/https://medium.com/@mastergojo122/understanding-dns-for-bug-bounty-hunting-428ec422aac6
- **Fetched:** 2026-12-14
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8350 (id 8350)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Understanding DNS for Bug Bounty Hunting

Hi everyone, it’s Wahid Najim, and today we’re diving into an essential topic: **DNS (Domain Name System)**. If you’ve ever wondered how your browser finds a website or how DNS can expose vulnerabilities for bug bounty hunters, you’re in the right place!

In this guide, we’ll cover:

1. What DNS is and how it works.
2. DNS record types and their uses.
3. Tools for DNS reconnaissance.
4. Common DNS vulnerabilities and how to exploit them responsibly during bug bounty hunting.

Let’s break it down step by step and make it engaging with examples and scenarios!

# What is DNS?

DNS stands for **Domain Name System**. It acts like the internet’s phonebook. Instead of memorizing IP addresses like `192.0.2.1`, we use human-readable domain names like `www.example.com`. DNS is the system that translates these domain names into IP addresses so your browser can find the server hosting the website.

# Why DNS Matters for Bug Bounty Hunters

For bug hunters, DNS can reveal misconfigurations, hidden subdomains, and exploitable vulnerabilities. Understanding DNS is crucial for mapping out a target and finding entry points.

# How DNS Works (Simplified)

When you type a domain name into your browser, the DNS system works behind the scenes to find the correct IP address. Here’s the step-by-step process, explained with a relatable scenario:

1. **Your Computer Asks for Directions (DNS Query)**
Your computer first checks its cache for the IP address. If it’s not cached, it sends a query to a DNS resolver.
*Example*: You type `www.example.com`, but your computer doesn’t have the address saved. It asks your ISP’s DNS resolver for help.
2. **The Resolver Checks its Map (Recursive Lookup)**
The resolver doesn’t have the answer, so it begins a hierarchical lookup. It asks the root server for directions.
*Scenario*: This is like asking a travel agent for directions when you don’t have a map.
3. **Root Name Server Points the Way**
The root server doesn’t know the IP but guides the resolver to the TLD server (e.g.,`.com`).
*Example*: The root server tells the resolver, “Look at the `.com` servers for the next clue.”
4. **TLD Name Server Narrows It Down**
The TLD server directs the resolver to the authoritative name server for`example.com`.
*Scenario*: This is like being directed to a specific neighborhood where your friend’s house is located.
5. **Authoritative Name Server Delivers the Address**
The authoritative server knows the IP address for`www.example.com` and shares it with the resolver.
6. **Resolver Returns the Info**
The resolver gives your computer the IP address, which it caches for future use.
7. **Your Computer Connects**
Your browser uses the IP to connect to the website’s server and loads the page.

*Scenario*: Imagine hosting a party at `192.0.2.1`, but your friends only know your house as "Wahid’s Place." DNS ensures they can find the correct location using just the nickname.

# DNS Record Types

DNS uses records to store information. Here are some common types, with examples:

# Practical Scenario

You’re setting up a mail server for `example.com`. You’d use:

- **MX records** to point emails to your server.
- **TXT records** to verify domain ownership and configure SPF/DKIM for email authentication.

# DNS Tools

DNS reconnaissance involves utilizing specialized tools designed to query DNS servers and extract valuable information. Here are some of the most popular and versatile tools in the arsenal of web recon professionals:

# Common DNS Vulnerabilities

# 1. DNS Cache Poisoning

An attacker tricks a resolver into caching malicious DNS records, redirecting users to fake websites.

*Scenario*: A poisoned DNS entry for `www.example.com` could redirect users to a phishing page.

# 2. Zone Transfer Misconfiguration

A misconfigured server may allow unauthorized zone transfers, exposing the entire DNS zone file.

*How to Test*: Use the `dig` tool:

`dig @nameserver example.com axfr`
If the zone file is exposed, it’s a critical vulnerability.

# 3. DNS Rebinding

Attackers manipulate DNS responses to bypass security restrictions, enabling them to interact with private IPs.

*Scenario*: An attacker gains access to a company’s internal services via DNS rebinding.

# 4. Open DNS Resolvers

Open resolvers can be abused in amplification attacks, leading to massive DDoS traffic.

Here some Other tools that might help you on your recon journy:

- [https://bgp.he.net/](https://bgp.he.net/) : Hurricane Electric, an internet altyapısı monitoring and analysis service. It provides information about IP addresses, networks, and connections, and uses the BGP protocol. It is used for internet traffic routing and security analysis.
- [https://whois.arin.net](https://whois.arin.net) : Sometimes, you can use Hurricane Electric to confirm IP range intervals that you couldn’t find on your own. It’s a powerful tool on its own as well.
- [https://linux.die.net/man/1/nslookup:](https://linux.die.net/man/1/nslookup:) nslookup, a tool that provides you with IP addresses, DNS records, and other details and information about the target domain, helping you understand the target’s infrastructure.
- [www.yougetsignal.com](http://www.yougetsignal.com/) : It’s a service that allows you to conduct various network and IP address research over the internet. It assists you in areas such as Port Scanning, IP Address Detection, DNS Records Examination, Email Server Check, Website Location Detection, SSL Certificate Verification, and many more.
- [https://dnsdumpster.com/](https://dnsdumpster.com/) : It’s a web-based service that allows users to search and analyze historical DNS records, subdomains, DNS changes, and provides insights into potential security issues.
- [https://searchdns.netcraft.com/](https://searchdns.netcraft.com/) : This online tool allows users to query and obtain DNS information such as DNS records, IP addresses, and domain registration details for a specific domain name or hostname.

All set Now

Happy hacking

0x1di0t
