# From 401 — Unauthorized Access to 3000 $ Bounty from Microsoft.

- **Source URL:** https://medium.com/@bashir69emceeaka5/from-401-unauthorized-access-to-3000-bounty-from-microsoft-53b086379a08?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250714203851/https://medium.com/@bashir69emceeaka5/from-401-unauthorized-access-to-3000-bounty-from-microsoft-53b086379a08
- **Fetched:** 2026-12-24
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7503 (id 7503)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# From 401 — Unauthorized Access to 3000 $ Bounty from Microsoft.

# Hi everyone, this is my very first writeup on Medium.

First, I will introduce myself and then I will jump directly into my latest findings.

Whoami?

Well, my name is Bashir, and I go by the name Blackpanther87, I’m a Sysadmin/DevOps by day and a Bug Bounty hunter by night.

Few months ago, I found a cool Bug at one of Microsoft’s subdomains, but why exactly Microsoft?

The short answer is, because I work on a daily base as a Sysadmin with Microsoft products such as Office365, Exchange, Azure … etcetera.

The long answer is, I been hunting on Microsoft for almost three years now, and I like their Bug Bounty program.

Most of you Hunters are familiar with the following error →

# 401 — Unauthorized: Access is denied due to invalid credentials.

This error is common in web applications and APIs that require user authentication.

After running some Recon-Tools such as Subfinder, Findomain, etcetera.

I found a subdomain which was interesting, I will call it [https://targetbackend.com,](https://targetbackend.binginternal.com,) next I opened the previous URL in my Browser →

But nothing has been shown to me except the Server Error!!

So, I checked the Wappalyzer Browser-Extension to determine the Web server.

The Web server was IIS.

You can find more about the IIS server here [https://www.google.com/url?sa=t&source=web&rct=j&opi=89978449&url=https://learn.microsoft.com/de-de/iis/get-started/introduction-to-iis/iis-web-server-overview&ved=2ahUKEwipksKTu5eIAxUEB9sEHex0LWAQFnoECAkQAQ&usg=AOvVaw3npkS882xDb\_zPqlAemqlS](https://www.google.com/url?sa=t&rct=j&opi=89978449&url=https%3A%2F%2Flearn.microsoft.com%2Fde-de%2Fiis%2Fget-started%2Fintroduction-to-iis%2Fiis-web-server-overview&ved=2ahUKEwipksKTu5eIAxUEB9sEHex0LWAQFnoECAkQAQ&usg=AOvVaw3npkS882xDb_zPqlAemqlS)

Internet Information Services is according to Wikipedia an extensible [web server](https://en.wikipedia.org/wiki/Web_server) created by [Microsoft](https://en.wikipedia.org/wiki/Microsoft) for use with the [Windows NT](https://en.wikipedia.org/wiki/Windows_NT) family.

Usually, other hunters will try to run dirsearch or ffuf, but I have different Methodology when I’m challenged by similar situations, instead of flooding the target with hundreds of requests, I choose to append “Admin” to the end of the target server → [https://targetbackend.com](https://targetbackend.binginternal.com,)/Admin

Cool, now we are in the Admin Page lol

Based on previous experiences with the .Net Framework Applications specially and with other Applications generally, I’ve seen the /Admin path/directory very often and you might would like to add it to your favourite wordlist.

When I tried to click on any of the Admin Content, I get redirected to authenticate against the target server!!

That’s it, I ended with an unhappy end, what should I do next?

Should I give up after getting this far? I could’ve run dirsearch or ffuf flooding the target server with meaningless requests which will trigger the monitoring tools and get me banned.

After thinking a lot about how to overcome this obstacle, I remembered an Article about ASP.NET Tracing Overview!!

I googled the ASP.NET Tracing Overview and to my surprise here’s what I found →

Bingo! it might be possible to get something out of the ASP.NET Tracing Overview, let’s append “Trace.axd” to the end of the traget URL and see what would happen → [https://targetbackend.com](https://targetbackend.binginternal.com,)/Admin/Trace.axd

My reaction was:

Let’s explore the View Details →

Me:

Finally, I scrolled down a little bit →

and …. →

Yes, the target Server is leaking its Variables!!!

I hope that you find this Writeup helpful and that you get some useful insights from the mentioned Technics to expand your Bug Bounty Journey.

If you like Azure and Microsoft365 like me, I highly recommend you hunt on the Microsoft Bug Bounty Program, because they have a wide scope where you can sharpen your hacking skills and find some crazy Bugs :)

Here’s where to register and find more →

[https://www.microsoft.com/en-us/msrc/bounty](https://www.microsoft.com/en-us/msrc/bounty)

Read the program descriptions before you start to hunt.

Here are some inspiring Hackers to follow on twitter to help you understand how they hunt on Microsoft →

[https://x.com/DrAzureAD](https://x.com/DrAzureAD)

[https://x.com/hillai](https://x.com/hillai)

Where to find me →

Twitter: [BlackPanther86 (@panther86\_black) / X](https://x.com/panther86_black)

Linkedin: [www.linkedin.com/in/mohamed-abdalah-bashir-322b941b2](http://www.linkedin.com/in/mohamed-abdalah-bashir-322b941b2)

Thank you and Happy Hacking …

# Timeline:

30 Jul 2024, 17:00 reported to MSRC.

30 Jul 2024, 17:01 POC was uploaded.

30 Jul 2024, 17:01 **Status** changed to New.

30 Jul 2024, 18:48 **Status** changed from New to Review / Repro.

30 Jul 2024, 19:49 **Status** changed from Review / Repro to Planning.

22 Aug 2024, 23:25 Status changed to accepted and The Microsoft Bounty team is reviewing the case 89941 for a possible bounty award under the [Microsoft Bounty Programs](https://www.microsoft.com/en-us/msrc/bounty).

26 Aug 2024, 17:09 **Status** changed from Planning to Develop, and changed from Develop to Pre-Release.

26 Aug 2024, 17:11 **Status** changed from Pre-Release to Complete. and from Complete to Complete.

27 Aug 2024, 22:29 Email communication with MSRC.

16 Sept 2024, 20:12 I got notified that the reported issue was eligible for a bounty reward and the MSRC Team asked to provide a bounty award payment provider.

17 Sept 2024, bounty award payment provider has been provided to the MSRC Team.

18 Sept bounty reward has been issued to the award payment provider (intigriti)
