# How I Found PII Disclosure of Users & PHPInfo() Page

- **Source URL:** https://medium.com/@p.ra.dee.p_0xx01/how-i-found-pii-disclosure-of-users-phpinfo-page-nciipc-rvdp-58bec4ba27da?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240524144824/https://medium.com/@p.ra.dee.p_0xx01/how-i-found-pii-disclosure-of-users-phpinfo-page-nciipc-rvdp-58bec4ba27da
- **Fetched:** 2026-12-17
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/6104 (id 6104)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How I Found PII Disclosure of Users & PHPInfo() Page :: #NCIIPC #RVDP

Hello Fellows !! Hope this article finds you well !!

*Intro: I am p\_ra\_dee\_p whom you all know as Professor0xx01. Today I am going to explain you my story about finding bugs in another govt reserved website. This story gonna be small one but also the usefull one as i am sharing this as bug bounty tips. So, let’s start it.*

**How I investigated these bugs……………………… >>**

Let’s say that the website called as target.com. Whenever I browsed to \<target.com> it’s showing that the site is under some maintenance at that moment. I didn’t get any information about that page from **Wappalyzer** also !!

But I didn’t move on instantly……….!!

Then I start a normal directory enumeration with **Dirsearh** to detect any endpoints exists there or not and got this 4 endpoints !!

```
/info.php --> PHPInfo()
/manual/index.html
/pi.php  --> PHPInfo()
/users.sql --> PII Disclosure
```
After getting this endpoints i manually browsed them & got these disclosures one by one !!

**First : PHPInfo() Disclosure :**

```
/info.php
/pi.php
```
**Second: Apache Server Documentation :**

`/manual/index.html`
**Third (Sensitive One) : PII (Personally Identifiable Information) Disclosure**

Here I got a copule of users PII data which disclosing **“user\_name”, “user\_district”, “user\_office\_code”, “user\_mobile\_number”, “user\_password”, “user\_email” etc.**

`/users.sql`
After Scrolling a bit ……. B00MMM!!! Got this PII Data of Users as well as Administrator…………..!!

Thereafter, I made a report about my findings & mailed it to the **NCIIPC Team !!**

**THANKS FOR READING !!**

HOPE YOU ALL ENJOYED IT !! **Don’t forget to clap & follow me for more insightful articles !!**

*See You in the next article …!!!*

**Happy Hunting \~\~**

**Keep Learning & Keep Securing \~\~**
