# A01

- **Source URL:** https://medium.com/@enigma_/a01-broken-access-control-and-a05-security-misconfiguration-leads-to-unauthenticated-access-to-0897e3bec491?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20241207093813/https://medium.com/@enigma_/a01-broken-access-control-and-a05-security-misconfiguration-leads-to-unauthenticated-access-to-0897e3bec491
- **Fetched:** 2026-12-24
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8083 (id 8083)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# A01: Broken Access Control and A05: Security Misconfiguration Leads to Unauthenticated Access to Paid Content

While using a service that I recently paid for, there was a slight hiccup in the service which was preventing me from using it. This service is primarily a video and audio streaming service which provides professional, recorded content on a paid subscription basis.

I decided to take a look under the hood to see if it was something on my end, or an issue on the server side. The first thing I usually do, is just inspect the source code to see if I can find anything unusual, and like similar services I’ve used in the past, I located what appeared to be the direct link to the content itself:

Another thing you can try, is to CTRL-F to “find” content and search for things like “storage”, “container”, “firebase”, “APIkey” etc.. You can also analyze the Network tab to see where data is coming from and going to.


So I decided to see if I can open this link in a separate browser, or incognito tab, and found that I could, and it listed all the contents inside of this cloud container:
