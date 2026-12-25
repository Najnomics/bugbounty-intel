# How a 403 bypass got me a bounty

- **Source URL:** https://medium.com/@ehsameer/how-a-403-bypass-got-me-a-bounty-7b2d58c0fd88?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20241119114452/https://medium.com/@ehsameer/how-a-403-bypass-got-me-a-bounty-7b2d58c0fd88
- **Fetched:** 2026-12-25
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7315 (id 7315)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Hi folks,

This is my first writeup so if you found any mistakes please adjust.

So after picking up a program, I enumerate the subdomains and save in a file. To check the alive domains, tech and response code I run httpx. It gave me a lot of results. I choose one subdomain randomly and do the directory enumeration.

One directory was nginx\_status which isn’t sensitive at all but it gave me a 403 response. So I try to bypass this with different techniques. You can automate this task also with this tool [bypass-403](https://github.com/iamj0ker/bypass-403).

So, one method worked: “X-Forwarded-For: 127.0.0.1:80.” After that, I tried brute-forcing more directories with this custom header, but that didn’t work. Then, I reported this as it is.

“When you found a bypass with the custom header try to dig more, it can reveal more sensitive info”

Timeline:

2024–09–12: Reported

2024–09–17: Triager mark this informative

2024–09–18: The program reopened my report after implementing a fix and rewarded me

2024–09–18: Mark as resolved.
