# I was able to find SQL injection in military website.

- **Source URL:** https://systemweakness.com/i-was-able-to-find-sql-injection-in-military-website-f342e929e3ef?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20231029101009/https://systemweakness.com/i-was-able-to-find-sql-injection-in-military-website-f342e929e3ef
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/4120 (id 4120)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# I was able to find SQL injection in military website.

--

HI I want hope your all are having wonderful day my name is Imran today I am going to tell you how i was above to find SQL injection Using SQLMap and Some Others Triks.

before that if you are not Familear with sq injection and techniques that I have been using since long time so I have mention few articles you can go and check it out and it will help you to understand things better in easily

All of these articles will help you a lot in finding out how to find the ApSqR injection. By the way, at very advanced level SQL injections become complex, you should also bypass them.

This is the technique used to detect SQLinjection using throw-up Python. Apart from this, there are three or four other tools on top of GitUp, one of which I am using is a modified version of SQL Map.

We came to know all these things when we were sitting on the internet and searching about something, we accidentally saw a parameter in our hands on the shop of the Army ’ website that published news. When we tried to exploit this parameter, we found that there was one replication of SQL injection.

What I found out about this thing is that the parameter is variable. I also “***installed Tor’s proxy chain*”** on my laptop at the same time because I knew. **If I were to exploit this thing without a proxy chain, my life would be in serious danger tomorrow.** After that we ran various commands.

This was *view\_product.php* **got by mistake** was actually what led us to **SQL injection**

*sqlmap -u “https://www.site.gov.tld/souvenir/view\_product.php" — dbs — batch*


When we used this customizable parameter, we didn’t get a good response, so we connected to Tor’s proxy change.using Tor on root Terminal we have already proxy on our System.

After That `python3 sqlmap.py -u` …[https://www..gov./press-release-detail?id=6622](https://www.ispr.gov.pk/press-release-detail?id=6622) — batch —
