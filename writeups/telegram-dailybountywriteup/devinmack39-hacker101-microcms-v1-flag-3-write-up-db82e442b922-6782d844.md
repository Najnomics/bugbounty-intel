# Day 2 — Hacker101 MicroCMS v1 Flag 3 Write-Up

- **Source URL:** https://medium.com/@devinmack39/hacker101-microcms-v1-flag-3-write-up-db82e442b922?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250119090947/https://medium.com/@devinmack39/hacker101-microcms-v1-flag-3-write-up-db82e442b922
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8508 (id 8508)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# **Day 2 — Hacker101 MicroCMS v1 Flag 2 Write-Up**

Day 2 of my one-CTF-a-day journey, and I’m back with MicroCMS v1, tackling Flag 2. This one is still on the easier side, but I’ll break down the steps I took to capture the flag and share what I learned from the process. Let’s dive in!

While creating a page, I noticed that each page is assigned an ID. The first two pages were assigned IDs 1 and 2, which got me thinking — what might be hidden in the IDs between 2 and 13?

Using Burp Suite Repeater, I sent a series of GET requests to `/page/{ID}` to explore further. Most of the responses returned a "404 Not Found," but when I sent a GET request to `/page/5`, I got a "403 Forbidden." This immediately caught my attention—why would one ID return a different response?

Curious, I went back to Burp to see if any other endpoints used these IDs. That’s when I noticed IDs were also present in `/edit`. This was my next lead, so I tried sending a GET request to `/page/edit/5`. And boom—there it was, the flag!

It’s always fascinating to see how small details, like the way IDs are handled, can lead to uncovering sensitive information.
