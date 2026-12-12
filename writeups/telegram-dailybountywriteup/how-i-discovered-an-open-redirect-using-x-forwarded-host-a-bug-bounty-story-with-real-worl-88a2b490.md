# How I Discovered an Open Redirect Using X-Forwarded-Host – A Bug Bounty Story with Real-World…

- **Source URL:** https://levi4.medium.com/how-i-discovered-an-open-redirect-using-x-forwarded-host-a-bug-bounty-story-with-real-world-792d66eaffff?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250821174339/https://levi4.medium.com/how-i-discovered-an-open-redirect-using-x-forwarded-host-a-bug-bounty-story-with-real-world-792d66eaffff
- **Fetched:** 2026-12-12
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10210 (id 10210)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# 🔓 How I Discovered an Open Redirect Using `X-Forwarded-Host` – A Bug Bounty Story with Real-World Impact

# 🕵️♂️ Introduction

During one of my routine bug hunting, I came across a redirect behavior on a `/logout` endpoint of a target application. What seemed like a minor redirection at first turned out to be an **open redirect vulnerability influenced by the X-Forwarded-Host header**.

Not only was I able to redirect users to an arbitrary domain, but I also confirmed that the server followed the crafted redirection by triggering an actual **HTTP request to my Burp Collaborator domain**.

In this write-up, I’ll walk you through the discovery, exploitation, confirmation, and potential impact of this vulnerability.

🧪 Step-by-Step Discovery

I was looking out of a website and I saw a subdomain of 404. I wanted to test it because every 404 has goldmines.

I thought of starting with the directory search at that 404 subdomain. In just 30 minutes I found some directories where it leads to 302 and 200.

## **ffuf -w wordlist.txt -u https://sub.target.com -mc 302,200,403,401**

I checked one by one and observed how the website is behaving.
