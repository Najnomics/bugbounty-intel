# Path Confusion

- **Source URL:** https://medium.com/@Xt3sY/path-confusion-the-subtle-trick-that-fooled-the-cache-ebcfd1826923?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905081949/https://medium.com/@Xt3sY/path-confusion-the-subtle-trick-that-fooled-the-cache-ebcfd1826923?source=rss------bug_bounty-5
- **Fetched:** 2026-12-15
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10516 (id 10516)
- **Method:** trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Path Confusion: The Subtle Trick That Fooled the Cache

**What is Web Cache Deception?**

Web Cache Deception happens when an attacker tricks a website into caching private content — like a user’s personal data — and then serving it to anyone. This usually works by adding something like `.css`, `.js`, or `.jpg` to the end of a URL that normally shows sensitive information. If the site’s caching rules are poorly configured, it may treat the page as a harmless static file and store it, making private data accessible to the public.

**Web Cache Deception in Depth**

Web Cache Deception (WCD) often results from **path confusion** between the origin server and the web cache. The goal is to trick the cache into storing and serving pages containing sensitive information.

To exploit WCD, the attacker must craft a URL that satisfies two conditions:

- **Origin server view:** The URL should be interpreted as a request for a **non-cacheable** page (e.g., a profile or account page) and trigger a normal authenticated response.
- **Cache view:** The same URL should look like a request for a **static file** (e.g., CSS, JS, image) so it matches the caching rules and gets stored.

**Four Common Path Confusion Techniques**

1. Path Parameter

`GET /account.php/style.css`
2\. Encoded New Line (`\n`)

`GET /account.php%0Astyle.css`
3\. Encoded Semicolon (`;`)

`GET /account.php%3Bstyle.css`
4\. Encoded Pound (`#`)

`GET /account.php%23style.css`
5\. Encoded Question Mark (`?`)

`GET /account.php%3Fvar=style.css`
This trick made the cache think it was storing a harmless blog page, while the origin server actually served sensitive account data.

Late at night, lofi music playing in the background, and a target in my browser. I wasn’t specifically looking for Web Cache Deception, but a strange response from the server caught my attention. A static-looking page was loading unusually fast compared to others. Out of curiosity, I decided to test if it was being cached. What happened next turned into a textbook example of Web Cache Deception.

I was exploring the contact page when I noticed a single CSS request being made — and it was publicly cached. That got me thinking: *if static resources like CSS can be cached, could I trick the cache into storing something sensitive?* I began looking for an endpoint that wasn’t blocked by the WAF. On one parameter, I appended a `/` followed by `/dfgdf.css`. After hitting it four or five times, the page finally got cached — although at first it was just a blank page. I still needed a way to show real impact.

Next, I moved to the profile section, where I could view personally identifiable information (PII) from my account — data that should never be public or cached. I found one parameter and tried appending `/fsdf.css`, but got blocked. After some trial and error, I discovered another parameter: `dfds=43534y534;exploit.css`. And guess what — it got cached.

When I visited the cached URL, it revealed PII from the user profile page, clearly showing that sensitive data had been stored and served publicly by the cache.
