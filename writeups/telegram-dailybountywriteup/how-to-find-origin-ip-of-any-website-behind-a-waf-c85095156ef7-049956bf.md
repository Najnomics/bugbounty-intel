# How to Find Origin IP of any Website Behind a WAF

- **Source URL:** https://infosecwriteups.com/how-to-find-origin-ip-of-any-website-behind-a-waf-c85095156ef7?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260901225310/https://infosecwriteups.com/how-to-find-origin-ip-of-any-website-behind-a-waf-c85095156ef7
- **Fetched:** 2026-12-16
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8330 (id 8330)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# **How to Find Origin IP of any Website Behind a WAF**

## **In today guide I’ll share some amazing methods to find the origin IP of any website protected by a Web Application Firewall (WAF).**

## **Introduction**

Web Application Firewalls are often used to improve security by hiding a website’s true IP address which adds a strong layer of protection but can make security assessments and bug bounty testing more difficult. By identifying the source IP address you can bypass these layers of protection and assess the server directly, This can uncover vulnerabilities that your WAF or CDN may have hidden.

### **Let’s explore advanced methods for uncovering source IP addresses and Performing detailed security checks**

## **WAF Reconnaissance**

The first thing you should always do is check if your target has a web application firewall. There are a few easy ways to do this but the first thing you should do is ping your target. It will show you all the information about the IP address, you can see in the screenshot the IP address is pointing to the CloudFront server which means its behind the WAF.
