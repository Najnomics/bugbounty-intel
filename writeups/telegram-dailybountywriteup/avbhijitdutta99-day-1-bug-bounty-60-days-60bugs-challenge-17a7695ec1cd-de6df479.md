# Day 1 Bug Bounty — 60 days 60bugs challenge

- **Source URL:** https://medium.com/@avbhijitdutta99/day-1-bug-bounty-60-days-60bugs-challenge-17a7695ec1cd?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251126142011/https://medium.com/@avbhijitdutta99/day-1-bug-bounty-60-days-60bugs-challenge-17a7695ec1cd
- **Fetched:** 2026-12-18
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/4144 (id 4144)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# Day 1 Bug Bounty — 60 days 60bugs challenge

Oct 14th 2023

Hi there, its cyberbeat again, So I woke up at 5 energetically and by 5.30 I was down with my laptop to hack. I decided what program to hack and was searching for the programs to hack. I discovered Mastercard and T-Mobile has its program on Bugcrowd but later on decided to hack on Mastercard.

Something that I noticed is that there are some programs that explicitly says to register using the @bugcrowdninja domain. Something you should never forget to do. Till now, I was not using the bugcrowdninja email. You can get its documentation \[[HERE](https://docs.bugcrowd.com/researchers/participating-in-program/your-bugcrowdninja-email-address/)\]. I was kinda skeptical where to access it from so I sent a sample email from my email and saw that it was coming to to the email where the account was registered from.

I started exploring the in-scope domains and all its environment. They have rate limiting functions and will block you if you try to do active reconnaissance. I got kicked out from one of the domains but was able to got access to it again after some time. I was trying from CSRF to XSS to every possible ways that I had skills on. But without a luck.

In the afternoon, I was logged into a domain and when i changed the url to admin, it gave me an unauthorized error revealing all the internal server paths! I tried escalating it but couldn't find a way to do it. So I tried reporting it…
