# The Art of Note-Taking in Bug Bounty Hunting

- **Source URL:** https://medium.com/@mahdisalhi0500/the-art-of-note-taking-in-bug-bounty-hunting-9b28876316e3?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250501140725/https://medium.com/@mahdisalhi0500/the-art-of-note-taking-in-bug-bounty-hunting-9b28876316e3
- **Fetched:** 2026-12-14
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8466 (id 8466)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# The Art of Note-Taking in Bug Bounty Hunting

إِنَّ اللَّهَ وَمَلائِكَتَهُ يُصَلُّونَ عَلَى النَّبِيِّ يَا أَيُّهَا الَّذِينَ آمَنُوا صَلُّوا عَلَيْهِ وَسَلِّمُوا تَسْلِيمًا

Salam alaykum, everyone! I hope you’re all Doing well. Today, I’m excited to share how I take notes while bug hunting. Trust me, this method is incredibly valuable and will make you feel fully in control of your work!

Allah created your mind to think with, not to memorize a lot of information. It is powerful, believe me, but not in our time, so create your second mind


**Let’s Start!**

My methodology is very simple. When I start hunting on a target for the first time with zero prior knowledge of it, the first thing I do is create tasks. For example…

1. understanding the application (use like a normal user and **catching NOS**)…

## What Are “Nos”?

In the world of logic bugs, there’s someone named [**Arch**](https://www.youtube.com/watch?v=G1RHa7l1Ys4) who talked about the concept of “nos.” I love this idea, so I created some keywords for my work based on it.

- **Nos** means “no” — it’s when the application tells you something is not allowed.
- This is often related to **access control vulnerabilities**.

## Examples of “Nos”:

1. **In a free plan:** You can create only one project.*#nos*
2. **For specific roles:** A “member” role can edit the project but cannot delete users.*#nos*
3. **Paid features:** Function Z is available only in the paid plan.*#nos*

## What to Do When You See “Nos”:

When the application tells you “no,” you should think:

- *“Okay, I will break this!”*

This mindset helps you explore and find **access control vulnerabilities**.

And ever time when i see nos i write in my note app ( obsidan)

**EX :In a free plan:** You can create only one project. (than I make some scenarios to try it later. )

# another things I write in my nots :

## **1. Write Tips for Your Favorite Bug**

- Whenever you read a write-up or see tips on how to bypass something, **write it down**.
- If your target has a structure similar to what you read, even with different API calls, make notes about it. ( read writeups is very good resources)

## **2. Track Your Progress and Tasks**

**Understand the Requests and Logic:**

- Look at how the system works. For example:
- If you find user levels like admin = level 1, moderator = level 2, etc., think:
- “Can I, as a normal user, become admin?”
- Is there an API call for this? Or is it only the frontend showing these roles?
- Imagine small scenarios:

“If I change this request, can I bypass something?”

“Can I unlock admin features as a normal user?”

## **3. Write What You Do Daily**

- Keep a daily record of your progress.

**EX :Day 1: 2024–12–13**

- I started testing the comments section.
- Found an interesting parameter called `?reply_to`.

**You can also record a short video of what you do if you don’t want to write everything down.**

## **4. Save What You Learn**

- When you read a book, blog, or write-up, **save the important info** in one place.
- Use tools like GPT to summarize it into something easy to read later.

## **Make Blogs From Your Notes:**

If you want to share your knowledge and grow in the bug bounty community, start blogging. It will help others and improve your skills too.

## Good refrance :

if you notion fin and you want to make your workspaces very unique watch this video is very helpful [📿](https://www.youtube.com/watch?v=wVKeamYAmUk) ← Click here

if like my hunt way this video can help you [📿](https://www.youtube.com/watch?v=IaUl6g82C1Q&t=380s) ← Click here
