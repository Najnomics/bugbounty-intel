# CORS Misconfig that ended in 120$ bounty

- **Source URL:** https://aravind07.medium.com/cors-misconfig-that-ended-in-120-bounty-130b88174760?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251126142035/https://aravind07.medium.com/cors-misconfig-that-ended-in-120-bounty-130b88174760
- **Fetched:** 2026-12-18
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/1920 (id 1920)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# CORS Misconfig that ended in 120$ bounty

Hi ppl, This is Aravind ([aravind0x7](https://aravind0x7.in)) here with another awesome write-up about a CORS bug that ended up in getting a 120$ bounty. I took a break from bug hunting for the past two months and so I was not able to share any write-ups and blogs. Fine ! Let’s start. Hope this blog will help you guys in learning something about the Cross Origin Resource Sharing vulnerability.

Shoutout: I invite all bug bounty hunters, hackers and cyber security enthusiasts to check-out our open source XSS payload management tool [XSSIFY 💉](https://xssify.thethreatcops.com). Kindly have a look at it, use, contribute and share it with your audience.🙌

### Back Story

I got this private program from one of my friend and started to test on that. As usual, I stared to enumerate the domain and fuzz the urls. After some time I started to test the main domain for basic bugs like, XSS, HTML Injection and other low hanging fruits. But I ended up in a down time as there were nothing found. A recent blog that I read from medium helped me in searching for CORS related bugs. For that I used the the URL fetching tools, [GAU](https://github.com/lc/gau) & [Wayback](https://github.com/tomnomnom/waybackurls) Urls and then greped all the api end-points. On taking a look at those, this endpoint, ‘**https://target.com/api/v5/user/sync/’.** And the story begins here…

### Exploiting CORS

Before getting into this, if you have no idea about CORS, kindly refer this [article](https://www.acunetix.com/vulnerabilities/web/cors-cross-origin-resource-sharing-origin-validation-failure/) as I don't want to copy paste the same content. You can verify a site is vulnerable to CORS by giving the request and seeking for a response like this, **Origin:** [**https://attacker\_site.com**](https://attacker_site.cm) , **Access-Control-Allow-Credentials: true** respectively. So after verifying this, I started to attack the specific end point with some payloads, and for the exact exploit scenario I request you to go through the below two hackerone reports and I just reproduced the same steps from the reports. Get the reports here, [Report 1](https://hackerone.com/reports/235200) & [Report 2](https://hackerone.com/reports/426165).

On a successful exploitation, you will get a alert box as like XSS, refer the below image.

A perfect impact: You can create a fake HTML page as shown in the hackerone report that holds the exploit commands and if the victim is logged in, the sensitive data stored in the browser can be stolen by the attacker with this vulnerability. On further exploitations attackers may be able to bypass any IP-based access controls by proxying through users’ browsers.

So that's all about a short write-up on the CORS, hope you guys enjoyed it and thanks for reading. I was awarded with 120$ as this is a medium severity bug. If possible you can increase the severity by increasing the impact. Finally never loose hope in your hunting process…

Ok lets, get connected !

Portfolio: www.[aravind0x7](https://www.aravind0x7.in/).in

Instagram: [aravind\_0x7](https://instagram.com/aravind_0x7)

Twitter: [gnana\_aravind07](http://twitter.com/gnana_aravind07)
