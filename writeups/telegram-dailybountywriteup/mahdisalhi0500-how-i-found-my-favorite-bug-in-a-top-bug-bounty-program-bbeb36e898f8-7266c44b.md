# How I Found My Favorite Bug in a Top Bug Bounty Program

- **Source URL:** https://medium.com/@mahdisalhi0500/how-i-found-my-favorite-bug-in-a-top-bug-bounty-program-bbeb36e898f8?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250822183240/https://medium.com/@mahdisalhi0500/how-i-found-my-favorite-bug-in-a-top-bug-bounty-program-bbeb36e898f8
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9543 (id 9543)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How I Found My Favorite Bug in a Top Bug Bounty Program

## إِنَّ اللَّهَ وَمَلَائِكَتَهُ يُصَلُّونَ عَلَى النَّبِيِّ ۚ يَا أَيُّهَا الَّذِينَ آمَنُوا صَلُّوا عَلَيْهِ وَسَلِّمُوا تَسْلِيمًا

## **Salam Alaikum, guys!** Hope you’re all doing well

First, I want to thank everyone who shared my last write-ups and watched [my videos on YouTube](https://www.youtube.com/@CaptinSharky01). I really appreciate the support and motivation from you all — it means a lot! 💖

Today, I have a cool bug to share with you. I hope it helps someone find the same issue on their target.

## Let’s dive in! 💦💦

## I opened the target and started using it like a normal user, just like I always do.

**But This time, I added one extra step — I watched a short course on YouTube to improve my understanding.**

After taking some notes, I realized the target is large and has many services. So, I decided to focus on just one service.

**What was the service?**

It’s an AI tool that helps you create a good website.

(To be honest, it’s very powerful!)

## now the part of catcing nos start :

The service offers a **7-day trial**. (Insha’Allah, I’ll try to bypass that after it expires 😂💖)

The second thing I noticed is that you can only send **5 messages per day** to the AI bot — there’s a daily limit of 5 messages.

Every time I see a limit, I immediately think about **race conditions**.

They’re one of those bugs that are easy to exploit but hard for developers to secure 100%…

# Steps to Reproduce:

- I sent 4 messages and captured the request in Burp Repeater.

```
POST /api/websites/e13c4199-71c9-4008-9cf9-55faa633c739/messages HTTP/2
Host: Captinsharky 
Cookie: 
{"message":{"role":"user","content":[{"type":"text","text":"bug bounty coures simple "}]},"modelExperimentActive":false}
```
- duplicate it 10 times, and modify each one slightly (e.g., change `"text"` to `"text": "change text to read and make good bot image"` or other content).
- Use Burp Suite’s Send group in parallel feature to send all requests at once.

## After sending the requests, you’ll notice that all of them are handled without any errors…🐱👤

## The result?

Now I can build a full website using this trick — no upgrade needed! 😎

If you pay, you get unlimited messages… but with this method, I got that for free. 💸✨

## **Lesson We Learned:**

- Every time you see a **limit** in a plan, try testing for a **race condition**.
- Take notes about the **trial period**.
- Save important **requests**, and after the trial **expires**, try sending them again — you might get lucky.

## **Insha’Allah, I will challenge myself for the next 30 days.**

Every day, I will spend 2 hours working only on open targets. I won’t switch between targets — just focus on one at a time.

My plan is to start with easy features and slowly move to more complex ones.

I will focus more on **race conditions** and **feature-based access control** bugs, because I’m good at finding them and they are very valuable!
