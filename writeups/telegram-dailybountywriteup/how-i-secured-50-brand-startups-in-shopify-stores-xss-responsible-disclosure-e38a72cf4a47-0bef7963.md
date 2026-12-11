# How I Secured 50+ Brand & Startups in Shopify Stores | XSS | Responsible Disclosure

- **Source URL:** https://prathapilango.medium.com/how-i-secured-50-brand-startups-in-shopify-stores-xss-responsible-disclosure-e38a72cf4a47?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240603152140/https://prathapilango.medium.com/how-i-secured-50-brand-startups-in-shopify-stores-xss-responsible-disclosure-e38a72cf4a47
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/5742 (id 5742)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How I Secured 50+ Brands & Startups in Shopify Stores | XSS | Responsible Disclosure

Hello hamckers! In this blog post, I’ll share my recent finding of a Cross-Site Scripting (XSS) vulnerability affecting Shopify stores. This vulnerability occurs because of a third-party app used on Shopify, and I hope this blog will help you.

**It is just Normal XSS blog.**


## **What is XSS?**

Cross-site scripting (XSS) is a security vulnerability that allows attackers to inject malicious scripts into web pages viewed by other users. In the context of this discovery, the XSS vulnerability was found in the SaaS Product app used by several Shopify stores.


## The Beginning of the Story:

It all started when I reported another vulnerability in a different scope. While ready the Proof of Concept (PoC) and report, I just zoned out

from it and began exploring the started to find an XSS vulnerability in the search bar of a popular brand’s endpoint.

The first payload I tried was:

`"><img src=x onerror=confirm(document.domain)>`
nothing happened on this. After doing some research, I decided to use a UNICODE-encoded payload:

`\u003cimg\u0020src\u003dx\u0020onerror\u003d\u0022confirm(document.domain)\u0022\u003e`
## Vulnerable URL:

Here’s the vulnerable URL where the payload worked:

[https://](https://example.com/pages/redacted-search?q=%5Cu003cimg%5Cu0020src%5Cu003dx%5Cu0020onerror%5Cu003d%5Cu0022confirm%28document.domain%29%5Cu0022%5Cu003e)[redacted](https://example.com/pages/redacted-search?q=%5Cu003cimg%5Cu0020src%5Cu003dx%5Cu0020onerror%5Cu003d%5Cu0022confirm%28document.domain%29%5Cu0022%5Cu003e)[.com/redacted-search?q=\u003cimg\u0020src\u003dx\u0020onerror\u003d\u0022confirm(document.domain)\u0022\u003e](https://example.com/pages/redacted-search?q=%5Cu003cimg%5Cu0020src%5Cu003dx%5Cu0020onerror%5Cu003d%5Cu0022confirm%28document.domain%29%5Cu0022%5Cu003e)

And yes, the pop-up appeared!

I’m Not stopping at this point bcs, I Know that this is a Shopify store, and I had previously tested similar stores but didn’t find any XSS vulnerabilities. I just do some recon after that i get to know that the shopify stores have a third-party app store so they can use that, here the brand uses the Saas Product for an effective search experience on their websites.

Okay now i just need to confirm whether the all products are vulnerable for that i use the Google Dork and Some OSINT, visit the official web site of the third-party store and they mentioned there partners and customers. i gather all the information.

## Google Dork:

`inurl:/Redacted-search?q=`
To my confirmation, all my guesses were correct. All the products using the Saas app were vulnerable to XSS.

I compiled a list of all the affected domains and manually reviewed them. In total, It over 50+ brands and startups, including popular brands in India.

in some case WAF blocked me after returning to the home screen again on search bar ***the xss stored on the previous search function*** and i got xss trigger in all the sites.

## Reporting the Vulnerability:

The next big task was to report all these vulnerable sites, i just ready the proper report and send to the respected app team but there is no response, then i reported to shopify their response

**23/02/2024**

“Thank you for your report.Because this is a third party app, we encourage you to contact the app developers themselves to report this.”


Despite my efforts and attempts to contact the developer for a month, I received no response regarding the vulnerability. This raised a concern as to why Shopify is not directly responsible for the security of third-party apps available on its platform. However, given that these apps are utilized by brands within the Shopify ecosystem, ensuring their security is crucial to upholding Shopify’s reputation as a secure platform.

**Update From Shopify (04/04/24):**


I decided to send an email to the third-party app company as a customer to inquire about their SaaS product as i expect they call me directly :D..!

I explain about the vulnerability their reply

“thank you.. also we receive the same complaint from (kappal-lifestyle) brand with same report as you”


I was surprised because that particular brand has a bug bounty policy, yet they also did not respond to the report. After the conversation, I mentioned,

“Yes, I’m the one who reported to them as well.”


In the end, they patched the vulnerabilities. without even a single mail.

I'm really happy as a security researcher to report this, and help the SaaS product (startup) to secure and there are 50+ brands (startups) affected on this.

**Takeaway: It’s important to remember that as a security researcher, you don’t always have to report vulnerabilities for bounties or Hall of Fame recognition. The goal should always be to enhance cybersecurity and protect Users and internet.**
