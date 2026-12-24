# task 1 http request sumgling basics types only for bigners 2157461dca3e

- **Source URL:** https://medium.com/@bugbounty_learners/task-1-http-request-sumgling-basics-types-only-for-bigners-2157461dca3e?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20241111112011/https://medium.com/@bugbounty_learners/task-1-http-request-sumgling-basics-types-only-for-bigners-2157461dca3e
- **Fetched:** 2026-12-24
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7830 (id 7830)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Task 10 - HTTP Request Sumgling Basics & Types -> Only for Bigners

🆓Free Article Link: [Click here](/@bugbounty_learners/task-1-http-request-sumgling-basics-types-only-for-bigners-2157461dca3e?sk=e5fcbad4c3127db1da6ed48cf0d3af03)

**Article alert** — *Bigners Only*

Hello friends in this blog I discussing about types and Basics of HTTP Request Sumgling vulnerability. You already know this vulnerability please skip this blog and waiting for my next blog **Task 2 - HTTP Request Sumgling — Real world attack’s**, **automations**, **all Hackerone reports**, **resrschers publiced articles**, **tips** & **tricks**.

## **Understanding Words**

# **Basic of Vulnerability**

Most HTTP request smuggling vulnerabilities arise because the **HTTP/1** specification provides two different ways to specify where a request ends: the **Content-Length header** and the **Transfer-Encoding** header.

You need this two thoughts only

- First change the **HTTP/2** to **HTTP/1.1**
- Modify or rearrangeing **Content-Length** & **Transfer-Encoding**

# Lets start the game

First I discuss mostly vulnerable **CL.TE** type.
