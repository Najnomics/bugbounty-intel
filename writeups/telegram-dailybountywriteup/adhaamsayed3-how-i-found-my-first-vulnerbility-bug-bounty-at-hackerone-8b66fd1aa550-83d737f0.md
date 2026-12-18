# How I Found My First Vulnerbility/Bug Bounty at Hackerone.

- **Source URL:** https://medium.com/@adhaamsayed3/how-i-found-my-first-vulnerbility-bug-bounty-at-hackerone-8b66fd1aa550?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250704080425/https://medium.com/@adhaamsayed3/how-i-found-my-first-vulnerbility-bug-bounty-at-hackerone-8b66fd1aa550
- **Fetched:** 2026-12-18
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/1300 (id 1300)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How I Found My First Vulnerbility/Bug Bounty at Hackerone.

Hi guys! In this article i will talk about How i was able to find my first Vulnerbility/Bug Bounty at Hackerone, And I hope you will like it! I’m a bug hunter at [**hackerone**](https://hackerone.com/doosec101) and I think it’s cool to share what I have found on a big company.

## **First of all let’s talk about Google Dork:-**

Google dorking is a hacking technique that makes use of Google’s advanced search services to locate valuable data or hard-to-find content, Google dorking is also known as “**Google hacking**”.

You can google it with **Google dorking** list, And you will find awesome queries to use in your hunt, But the query that i used to find that bug was

**inurl:”https://domain" intitle:domain** > To find company’s owned domains

## **Recon Process :-**

Let’s call the program **REDECTED.COM** it was private program.

So i started to collect as much i can of subdomains with some tools like subfinder,amass and i used the above google dork, After filtering the result I came across this subdomain [http://**REDECTED**](https://REDECTED)**.**odotservice.com , It was redirect to [http://REDECTED.odotservice.com/admin/login.php](http://dyson.odotservice.com/admin/login.php) , There was admin panel login page of the company.

If you know me, Then you will get what i will do at that moment, I like to brute force the login pages :D , So started to use default creds like admin:admin , admin:pass , admin:admin123 , But none of them worked.

So came to my mind to use the Company Name **REDECTED as username and password and BOOOOM!!! It worked.**

Feb 9th 2021 >>> Reported

Feb 11th 2021 >>> Triaged

Feb 12th 2021 >>> Rewarded Bounty of $$$

May 24th 2021 >>> Resolved.


**Notes:-**

- Keep going with the program and discover their stuff & Never give up.
- Always think as developers/Hackers
- Use google dorks to find interesting subdomains.

Hope you learned something new, And here’s my profile at hackerone:- [https://hackerone.com/doosec101](https://hackerone.com/doosec101)
