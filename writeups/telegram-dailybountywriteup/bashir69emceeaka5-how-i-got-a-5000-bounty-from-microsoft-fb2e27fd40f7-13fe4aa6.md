# How I got a 5000 $ Bounty from Microsoft

- **Source URL:** https://medium.com/@bashir69emceeaka5/how-i-got-a-5000-bounty-from-microsoft-fb2e27fd40f7?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251010001654/https://medium.com/@bashir69emceeaka5/how-i-got-a-5000-bounty-from-microsoft-fb2e27fd40f7
- **Fetched:** 2026-12-24
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7504 (id 7504)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How I got a 5000 $ Bounty from Microsoft

Hi there, my Name is Bashir aka BlackPanther87 and this is my second Writeup on Medium where I will share how I got a 5000 $ Bounty from Microsoft so without further wait let’s dive into the details.

You might know from my previous Writeup [https://medium.com/@bashir69emceeaka5/401-unauthorized-access-is-denied-due-to-invalid-credentials-53b086379a08](/@bashir69emceeaka5/401-unauthorized-access-is-denied-due-to-invalid-credentials-53b086379a08) that I mostly hunt on the public Microsoft bug bounty program →

[https://www.microsoft.com/en-us/msrc/bounty](https://www.microsoft.com/en-us/msrc/bounty)

After reporting my previous Bug, I was excited and motivated to find more Bugs, so I repeated the same recon process… again

The results weren’t satisfying at all

To be honest I use only findomain and subfinder sometimes so there’s no wonder why I didn’t find potentials subdomains to hunt on.

Tip: don’t skip Recon otherwise you’ll be out of the competition.

So what should I do now?

I pulled out my last but not least bullet →

Shodan.

But what is Shodan?

**Shodan** is a [search engine](https://en.wikipedia.org/wiki/Search_engine) that lets users search for various types of servers ([webcams](https://en.wikipedia.org/wiki/Webcam), [routers](<https://en.wikipedia.org/wiki/Router_(computing)>), [servers](<https://en.wikipedia.org/wiki/Server_(computing)>), etc.) connected to the [internet](https://en.wikipedia.org/wiki/Internet) using a variety of filters.[\[1\]](<https://en.wikipedia.org/wiki/Shodan_(website)#cite_note-1>) Some have also described it as a search engine of [service banners](https://en.wikipedia.org/wiki/Banner_grabbing), which is [metadata](https://en.wikipedia.org/wiki/Metadata) that the [server](<https://en.wikipedia.org/wiki/Server_(computing)>) sends back to the client.[\[2\]](<https://en.wikipedia.org/wiki/Shodan_(website)#cite_note-shodanabout-2>) This can be information about the server software, what options the service supports, a welcome message or anything else that the client can find out before interacting with the server.

Next step was to run some Shodan queries →

ssl:\*.target.com 200

I was searching for any subdomains related to Bing.

But why Bing?

I was inspired by the research done by one of the Wiz security researchers called [Hillai Ben-Sasson](https://www.wiz.io/authors/hillai-ben-sasson).

According to his research he found one of the craziest Bugs which he named the BingBang!

You can read more about this Story here →

[BingBang: How a simple developer mistake could have led to Bing.com takeover | Wiz Blog](https://www.wiz.io/blog/bingbang)

So lets back to my story.

While searching for any subdomains related to Bing on Shodan, I found an insane subdomain!

I couldn’t believe my eyes for seconds; I was like seriously! please not yet another interior panel.

Luckily for me it was!

I started navigating the platform and for my surprise it didn’t require any authentication!

I clicked the dropdown list under Dynamic Drawl and navigated to MC Dashboard.

Holy Grail!

Apparently, Microsoft was using this feature to crawl its Domains/Subdomains to run some operational tasks.

To my surprise I found this unrestricted unauthenticated file upload bug under the Dynamic Drawler Cache Management which could allowed me to upload any payload such as XSS or a Reverse Shell or any malicious Malware!

But hold on for a second! this was not everything, I went back to MC Dashboard and scrolled down until the end of the page.

Literally I was able to cause a massive XSS attacks against any Microsoft’s Subdomain stealing the credentials of any User logged in to that Service!

I quickly summarized my findings and submitted the report to MSRC.

Shortly after I got notified that they are investigating the issue internally.

The impact of this Bug is beyond the scope of this Writeup so bear with me since this is my second Writeup and that I’m not allowed to share any sensitive details.

You can find more details here [https://www.microsoft.com/en-us/msrc/cvd](https://www.microsoft.com/en-us/msrc/cvd)

Well, next I had to wait for a while.

Timeline:

31 Jul 2024 report submitted to MSRC and was followed by confirmation of receive.

1 Aug 2024 MSRC had accelerated response and disabled the site within 24 hours of receiving the case.

22 Aug 2024 got a notification from MSRC confirming the reported behaviour.

16 Sept 2024 A fix was reported for the reported issue and Microsoft would like to recognize my efforts on their public security researcher acknowledgement page.

18 Sept 2024 MSRC asked to review this Writeup before it goes public.

18 Sept 2024 I replied that the Writeup is not finish yet and it would take 2 days to be finished.

19 Sept 2024 MSRC engineering team has determined that my case is eligible for a $5000 US bounty award under the M365 Bounty Program.

25 Sept 2024 Writeup was sent to MSRC to be reviewed.

3 Oct 2024 Writeup was approved by MSRC.

That’s it Volks :)

Tools used to discover this Bug:

1- Subfinder by project discovery [GitHub — projectdiscovery/subfinder: Fast passive subdomain enumeration tool.](https://github.com/projectdiscovery/subfinder)

3- Shodan [https://www.shodan.io/](https://www.shodan.io/)

Special thanks to the MSRC Team, Project Discovery, [Eduard Tolosa](https://github.com/Edu4rdSHL) the author of findomain, the Shodan Team, [Hillai Ben-Sasson](https://www.wiz.io/authors/hillai-ben-sasson) for the awesome BingBang research, and thanks to all BugBounty Hunters and the BugBounty hunting community.

You can find me here →

Twitter: [BlackPanther86 (@panther86\_black) / X](https://x.com/panther86_black)

Linkedin: [www.linkedin.com/in/mohamed-abdalah-bashir-322b941b2](http://www.linkedin.com/in/mohamed-abdalah-bashir-322b941b2)

Thank you and Happy Hacking :)
