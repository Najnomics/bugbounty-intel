# How to Automate Subdomain Takeover Finding

- **Source URL:** https://dkcyberz.medium.com/how-to-automate-subdomain-takeover-finding-low-hang-fruit-5733f2794df1?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250506161602/https://dkcyberz.medium.com/how-to-automate-subdomain-takeover-finding-low-hang-fruit-5733f2794df1
- **Fetched:** 2026-12-12
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7147 (id 7147)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# How to Automate Subdomain Takeover Finding: Low Hang Fruit…🥭

Hello Hunters,

When it comes to subdomain takeover hunting, there’s nothing quite like the sweet combination of manual analysis and automation. While manual techniques give you that granular control, automation simplifies and accelerates the process, making it more efficient and scalable. In this blog post, I’ll walk you through how I automate the process of finding subdomain takeovers, from start to finish. Let’s dive in!

# Why Subdomain Takeover?

Before we jump into the technical details, let’s talk about why subdomain takeover is a critical issue. A subdomain takeover occurs when a subdomain points to an external service (like GitHub Pages, Heroku, etc.) that has been deleted or is no longer in use. Attackers can register the service and hijack the subdomain, potentially leading to serious security breaches.

The first step in preventing this is to identify vulnerable subdomains, and that’s what this guide is all about.

# Step 1: Enumerating Subdomains

The first step in automating subdomain takeovers is to gather a list of subdomains for the target domain. There are many tools available, but I personally recommend bbot and most of the time i only run this tool it takes a lot of…
