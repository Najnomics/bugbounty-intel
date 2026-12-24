# How Hidden 3xXSS got revealed

- **Source URL:** https://medium.com/@0xbugatti/how-hidden-3xxss-got-revealed-b42f041d36f6?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20241121143745/https://medium.com/@0xbugatti/how-hidden-3xxss-got-revealed-b42f041d36f6
- **Fetched:** 2026-12-24
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7921 (id 7921)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
During VAPT sprint I started Exploring the Application as normal

I decided to start parameter fuzzing parameters as a part of my Reconnaissance and Application Mapping Methodology

- **I started with** **login.php**

- using **Param Miner with** **Guess Every thing**

- Got `msg` param on the login page

- Explored the parameter and How it works

- much closer

- So I Decided to start with Injecting uncommon XSS payload

`` <details open id=ds\\ ontoggle=alert(1)>` `` - And Bingooooooo XSS works after Clicking

For the Rest 2 XSS 

they are found with the same parameter in

`home.php dashboard.php`
