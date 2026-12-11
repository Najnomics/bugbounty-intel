# XSS Stored on JD.id

- **Source URL:** https://kuhuk.medium.com/xss-stored-on-jd-id-ee73d73285de?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251126142003/https://kuhuk.medium.com/xss-stored-on-jd-id-ee73d73285de
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/1118 (id 1118)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# XSS Stored on JD.id

Dec 16, 2022

Hi Everyone,

this time I’ll show you my finding, the name is XSS Stored on JD.id

I found this bug at the Alamat Pengiriman page

Affected Point : **https://c.jd.id/order/confirm\_order.html**

Payload :

\<img src=x onerror=alert(document.cookie)>


After I Input the payload and Boom :D

The Payload has been Executed

I try to contact of JDID team but no one give me response

and after a month I try to check again on that endpoint, I see the bug has been fixed :(

**TIMELINE** :

Report : 9/9/2021

Fixed : 9/10/2021

Reward : -
