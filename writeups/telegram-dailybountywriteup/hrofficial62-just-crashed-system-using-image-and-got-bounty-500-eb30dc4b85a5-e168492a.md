# JUST CRASHED SYSTEM USING IMAGE AND GOT BOUNTY $ 500

- **Source URL:** https://medium.com/@hrofficial62/just-crashed-system-using-image-and-got-bounty-500-eb30dc4b85a5?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250226184244/https://medium.com/@hrofficial62/just-crashed-system-using-image-and-got-bounty-500-eb30dc4b85a5
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8901 (id 8901)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

This is easy and impactful vulnerability that might be a cause of DOS attack. Crash target system and lot of things basically its working as ZIP Bombing.

Hi Hackers welcome back to my another article. This article helps you to get bounty by finding this vulnerability. I am serious about it because its simple and you will $500 as a reward.

I saw hactivity on hackerone that was about hacking with image flooding. Let’s see how to perform it.

Before starting this article read my previous articles and **Follow** for more hacking tips and tricks , and this Plateform is a database of knowledge.

How Hacker perform IMAGE FLOOding attack?

This is a well-known image parsing vulnerability that can lead to denial-of-service (DoS) attacks due to excessive memory allocation. Many image processing libraries, including those used in web services, do not properly validate image dimensions before attempting to allocate memory.

## Breakdown of the Exploit:

- The image file itself is small (\~5 KB), but its metadata is tampered with.
- The dimensions are spoofed to **64250x64250 pixels**, leading to a huge memory allocation.
- When the service tries to process this image, it…
