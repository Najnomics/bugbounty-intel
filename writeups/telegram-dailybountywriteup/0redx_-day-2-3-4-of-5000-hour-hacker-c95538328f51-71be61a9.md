# ‘Day 2&3&4 Of 5000 Hour Hacker’

- **Source URL:** https://medium.com/@0RedX_/day-2-3-4-of-5000-hour-hacker-c95538328f51?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250822064827/https://medium.com/@0RedX_/day-2-3-4-of-5000-hour-hacker-c95538328f51
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10443 (id 10443)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# ‘Day 2&3&4 Of 5000 Hour Hacker’

**Yo, It’s Been a While!**

I’ve been grinding hard over the past few days, diving deep into my studies. I hit a snag in the middle with a lost day, and the past two days left me pretty burned out. Writing a detailed write-up felt like climbing a mountain, so I decided to jot down my thoughts and insights during these burnout days without over-summarizing. Here’s how it went, with a focus on moving forward each day.

**Day 2 & 3: Diving into IDOR**

I can’t recall every single detail of what I studied (brain fog, anyone? 😂), but I was all-in on learning about Insecure Direct Object References (IDOR).

**What is IDOR?**

IDOR happens when an application exposes internal references — like database keys, file names, or user IDs — in a way that lets attackers manipulate them to access resources they shouldn’t. Think unauthorized peeks or changes to someone else’s data.

*Simple Example:*

Normal request: `https://banking-app.com/account/12345`

Malicious request: [https://banking-app.com/account/12346](https://banking-app.com/account/12346)

If the app doesn’t verify that the logged-in user owns account `12346`, an attacker could sneak into someone else’s banking info. Scary, right?

**Day 2: Getting the Hang of IDOR**

I kicked things off by watching videos to understand what IDOR is all about. The flow of the vulnerability started to click, and I read 3–6 write-ups to see how others tackled it. My total study time for IDOR was 2 hours 40 minutes.

I also tried to do some recon, but oof, that was a mistake — 1 hour 44 minutes of regret! 😅 It wasn’t the right time to pivot, but live and learn.

*Total Time: 4 hours 35 minutes*

**Day 3: Chasing the IDOR Hunt**

I was hyped to start hunting IDORs, but I told myself to slow down and learn more first. I watched an awesome YouTube video by @rs0n\_live ([link here](https://youtu.be/BfbS8uRjeAg?si=9cIcGU7Ag3d72iJn)). It was super informative and gave me a solid mindset for approaching this bug.

Next, I tackled 13 PortSwigger labs on IDOR. In hindsight, I wish I’d taken notes on them — some felt too easy, but they still helped cement the concepts. Then I went down a rabbit hole trying to hunt. I spent time picking a target and gathering subdomains with tools like Subfinder, Assetfinder, and SecurityTrails. Ended up with 14k subdomains — way too many! 😅 My day ended there, and I realized I spent too much time on recon instead of actual hunting.

- *IDOR Study Time: 3 hours 45 minutes*
- *Hunting (mostly recon): 1 hour*
*Total Time: 4 hours 45 minutes*

**Day 4: Finding My Flow**

Day 4 felt like a breakthrough. I finally grasped the flow of IDOR and how to hunt for it effectively. I watched another great video ([link here](https://www.youtube.com/watch?v=jTdqM2aO4Ys&t=5346s)), which was part two of a series focusing on access control. It was packed with insights. I also studied 10 write-ups and noted down their key ideas — they were gold!

On top of that, I spent 30 minutes skimming *The Web Application Hacker’s Handbook* and 41 minutes listening to a podcast for extra perspective. Oh, and I reported a Reflected XSS in an admin panel check out the response😞:

*IDOR Study Time: 5 hours 30 minutes*

- *Web App Hacker’s Handbook: 30 minutes*
- *Podcast: 41 minutes*
*Total Time: \~7 hours*
 *About 30 minutes of this was spent writing this write-up.*

**Total Over Three Days**

Adding it up: 4:35 + 4:45 + 7:00 = 16 hours 20 minutes

The numbers might not be exact, but I’m committed to tracking better moving forward.

**The Big Picture**

Across these four days (including the lost day), my total journey clocks in at 23 hours 20 minutes. My ultimate goal? 5,000 hours of mastering this craft. I’m just getting started, and I’m pumped to keep pushing forward! 💪
