# My Bug Hunting Methodology Approach to Finding Bugs Easily

- **Source URL:** https://medium.com/@mahdisalhi0500/my-bug-hunting-methodology-approach-to-finding-bugs-easily-30082f35b455?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250226135402/https://medium.com/@mahdisalhi0500/my-bug-hunting-methodology-approach-to-finding-bugs-easily-30082f35b455
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8658 (id 8658)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# **My Bug Hunting Methodology Approach to Finding Bugs Easily** 🐞💡

## إِنَّ اللَّهَ وَمَلَائِكَتَهُ يُصَلُّونَ عَلَى النَّبِيِّ ۚ يَا أَيُّهَا الَّذِينَ آمَنُوا صَلُّوا عَلَيْهِ وَسَلِّمُوا تَسْلِيمًا

**Salam Alaikum, guys!** Hope you’re all doing well.

First, I want to thank everyone who shared my last write-ups. I really enjoyed seeing people support and motivate me!

Today, I decided to share my approach — from zero to finding valid bugs on any target.

**Note:** I’m not a big fan of tools or recon. My hunting is 100% manual — just me and Burp Suite.😊❤

# Let’s get started!

If you love **API testing** and **logic bugs**, you should look for **SaaS programs**. They’re everywhere! My favorite type of SaaS targets usually have:

- **Plans** (like Free, Pro, Enterprise)
- **Teams** (team management features)
- **A lot of features**
- **REST API**

When I open a target with these four things, I feel confident **Inshallah** I’ll find bugs there.

# How I approach bug hunting

For every target, I create tasks for myself.

## Task 1: Understand the app like a normal user

- This is the most important step. I spend **3–4 days** just testing and understanding every function.
- The best tool at this step is the program’s **documentation** — it helps me understand how the app works.
- Sometimes, I even find bugs just by **deep diving into the docs** — it’s one of my favorite tools!

But I’m not here just to **use** the app. Let’s move to the next step.

## Task 2: Catching “No” moments (NOS)

**What is NOS?**

- NOS = “No” or “You can’t do this.”
- Examples:
- You can’t do this on a free plan.
- You can’t perform this action as a normal user.
- You can’t create more than one project.

For me, **every NOS = a possible bug if I can bypass it!**

## How to bypass NOS?

- This depends on your knowledge. When you see a restriction (“NOS”), you should start thinking of different ways to **bypass** it.
- If you have **good API knowledge**, understand **logic bugs**, and have read **many write-ups**, you’ll be able to generate **many bypass scenarios** in your mind.
- Sometimes, I read a write-up where someone tested a function very similar to my target. If they explain why they couldn’t bypass it, I start thinking: **How can I make this work on my target?**

# The Last and Most Important Point: How to Stay in a Program for a Long Time

Let’s be clear — **working without results feels really bad**. This happens in bug bounty and any freelance work. It can even cause burnout.

So, how do I keep myself motivated to test the same program for a long time?

When I was a beginner, this was very hard for me. Even now, I struggle with it sometimes. But here’s what helps me:

- I **always remind myself** of this Quranic verse:
**“وَأَن لَّيْسَ لِلْإِنسَانِ إِلَّا مَا سَعَىٰ وَأَنَّ سَعْيَهُ سَوْفَ يُرَىٰ ثُمَّ يُجْزَاهُ الْجَزَاءَ الْأَوْفَىٰ”** *(سورة النجم: 39–41)*
- Please **don’t be someone who only wants fast money**, runs tools, and then says bug bounty is not worth it. **Good things take time.** You will feel tired sometimes. You will feel unsure. **But you have to keep going.**
- I **balance my life** and give myself **time to rest**.
- **Taking notes** helps me see my progress. Sometimes, just finishing **Task 1 (understanding the target)** makes me feel happy and motivated.

But what if I work on a target for a long time and **find nothing?**

👉 **الأرزاق بيد الله**. If I don’t find anything, I move to another target. **I’m a freelancer! 😁❤️**

**resources help you to learn good tips in this hacking style :**

@ArchAngelDDay in generic because this man he spend a lot of time in this hacking style [Unveiling Effective Strategies for Bug Bounty Programs | @ArchAngelDDay](https://www.youtube.com/watch?v=G1RHa7l1Ys4)

[Going full-time bug bounty, privilege escalation bugs and more with Douglas Da](https://www.youtube.com/watch?v=-YzAwKRMXK0)

[The key to succeed in bug bounty — @NahamSec](https://www.youtube.com/watch?v=kdCawzxWdDY) \<- if you think Recon is the key in bug bounty just watch this you change you values

[How I made 1k in a day with IDORs! (10 Tips!)](https://www.youtube.com/watch?v=hmlkUYJ9MFw) \<- [InsiderPhD](https://www.youtube.com/@InsiderPhD) the queen of API

hackingHacker101 — JavaScript for Hackers (Created by @STOKfredrik) [https://www.youtube.com/watch?v=FTeE3OrTNoA](https://www.youtube.com/watch?v=FTeE3OrTNoA)

## arbic resoures here :

Ahmed Najeh: [https://www.youtube.com/watch?v=Dwtg9LSmfIo&t=2089s](https://www.youtube.com/watch?v=Dwtg9LSmfIo&t=2089s)

Bugs Ar | بجز بالعربي [https://www.youtube.com/watch?v=iGReYyaFAIs](https://www.youtube.com/watch?v=iGReYyaFAIs)

CyberBugs [https://www.youtube.com/watch?v=AaV67gn4FmU](https://www.youtube.com/watch?v=AaV67gn4FmU)

Rood [https://www.youtube.com/watch?v=g-WP\_VpHQfo&t=621s](https://www.youtube.com/watch?v=g-WP_VpHQfo&t=621s)

0xM5awy

Moaz Adel [https://www.youtube.com/watch?v=PyFHUZV9RrM&t=64s](https://www.youtube.com/watch?v=PyFHUZV9RrM&t=64s)

SL4X0 [https://www.youtube.com/c/slaxboy](https://www.youtube.com/c/slaxboy)

AlBrmagawi [https://www.youtube.com/watch?v=CjpBJ9wwf3Y&t=2632s](https://www.youtube.com/watch?v=CjpBJ9wwf3Y&t=2632s)

## In the End…

This is my methodology. **I’m not saying you have to follow these steps exactly to get bounties** — but this approach has worked for me.

The most important thing is to **learn and build your own comfortable methodology**.

- Be **creative**.
- **Learn from top hunters** — take useful tips from them and try them yourself.
- Then, **adapt those tips to fit your own methodology**…

## **My Bug Hunting Methodology Approach to Finding Bugs Easily PART 2**

☞ [https://link.medium.com/KGtOxLSDLQb](https://t.co/eQOJPmK2s9)

https://t.me/CaptinSharky01 my telegram channel

والسلام عليكم ورحمة الله وبركاته
