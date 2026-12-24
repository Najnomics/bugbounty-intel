# Code Flaws and Consequences

- **Source URL:** https://medium.com/@CANITEY/code-flaws-and-consequences-the-bug-that-exposed-pii-3de5251e1484?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250122124301/https://medium.com/@CANITEY/code-flaws-and-consequences-the-bug-that-exposed-pii-3de5251e1484
- **Fetched:** 2026-12-24
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8085 (id 8085)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
**السلام عليكم ورحمة الله وبركاته**

# Introduction;

Hello there, My name is Mohammed AKA [*CANITEY*](https://x.com/CANITEYv01), I’m a cyber security enthusiast, and a newbie bug hunter. I’ll share the story of the first bug I reported. it’s my first write-up so it won’t be a perfect one but I’m still learning.

## What is PII?

PII is an abbreviation for Personal Identifiable Information, which is considered any information that permits the identity of an individual to whom the information applies to be reasonably inferred by either direct or indirect means. Now we know what is PII let’s dive into the actual vulnerability.

## What is PII disclosure?

PII disclosure may occur as a result due to a security misconfiguration, unsecured endpoint, some debugging functionalities that were forgotten in production. This vulnerability goes under weakness id of [CWE-359](https://cwe.mitre.org/data/definitions/359.html) in OWASP-top 10.

# The Story;

It’s a short story, so let’s dive in. I was testing a target, which I’ll refer to as `target.com` for confidentiality. I started normally by gathering some info about the target itself, what services does the target provide, etc. Then I started to gather subdomains, I chose a subdomain that lets assume is *transportation.target.com*, after that I started moving through the subdomain understanding the services available that I can test, the authentication mechanism and all other types of information I can get.

I noticed a functionality that allows me to create transportation orders, So I created one, and every thing went good

then I was redirected to a page with my order info and offers presented to my order, the page made an API call to `GET /v2/orders/<orderId>/offers` so I did as anyone in my position would do, and tried to change the order id to another, but that was in vain, it responded with 403 forbidden :’(.

So I started truncating the path, I tried `GET /v2/orders/<orderId>` which responded to me with info about my order including:

- addresses I provided
- my phone number
- my user id
- how much I offered for the transportation
- and attached images

In this path I tried to change the order id but again it responded with 403 forbidden.

So I tried to get to a lower level and requested `GET /v2/orders/` this time the response was different it responded with 308 Permanent Redirect

following the redirection I found a gold mine, I found all orders that made in my city with the data I mentioned above included

I was extremely happy at this moment, I wrote a report to the company and after 24 hours, they replied to me that I was a *duplicate*. What I can say.

## الحمد لله

# Impact

- disclosure of clients info that should only be available for service providers. This affects the confidentiality of the system.
