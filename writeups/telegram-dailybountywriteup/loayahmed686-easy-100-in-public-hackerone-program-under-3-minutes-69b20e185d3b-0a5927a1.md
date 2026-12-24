# Easy 100$ in public Hackerone program under 3 minutes

- **Source URL:** https://medium.com/@loayahmed686/easy-100-in-public-hackerone-program-under-3-minutes-69b20e185d3b?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20241223095211/https://medium.com/@loayahmed686/easy-100-in-public-hackerone-program-under-3-minutes-69b20e185d3b
- **Fetched:** 2026-12-24
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8205 (id 8205)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
بسم الله الرحمن الرحيم

It has been a long time since I last wrote a write up here. Today, I’m sharing a simple vulnerability that allowed me to earn $100 in just 3 minutes. The vulnerability was **Self Web Cache Poisoning** leading to DOS , but it only impacted myself .

Initially, I randomly selected a target from the HackerOne platform and began testing. As usual, I visited all possible pages and tested specific vulnerabilities based on the context, but I didn’t find anything. So, I moved on to the next phase of testing: **server-side testing**

I used the **ParamMiner** extension in Burp Suite, which is an excellent tool for revealing all headers used in requests. I noticed that the site was using the **X-Forwarded-Host** header. However, it didn’t accept any other domain, subdomain, or similar values .

What caught my attention was that I could change the **port**, and this turned out to be the vulnerability. With caching enabled on the website, I was able to poison the entire scope and change the site to `example.com:123`. This resulted in a **DOS**, but its impact was limited to a small scope. Had it been more widespread, the consequences would have been much more severe

and the DOS impact :

Don’t rely on just one testing method. You can learn various techniques and master one over the others, but it’s essential to have at least a basic understanding of all methods.

Also, make sure to utilize **ParamMiner**. It’s an excellent tool with many use cases, and you can learn more about it on the **PortSwigger** website.

See you later, goodbye
