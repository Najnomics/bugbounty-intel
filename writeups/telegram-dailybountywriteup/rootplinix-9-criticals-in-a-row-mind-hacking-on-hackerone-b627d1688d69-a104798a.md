# 9 Criticals in a Row — Mind Hacking on HackerOne

- **Source URL:** https://medium.com/@rootplinix/9-criticals-in-a-row-mind-hacking-on-hackerone-b627d1688d69?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250416220832/https://medium.com/@rootplinix/9-criticals-in-a-row-mind-hacking-on-hackerone-b627d1688d69
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9368 (id 9368)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 💣 9 Criticals in a Row — Mind Hacking on HackerOne

Hey world, this is **rootplinix**, aka Abu Hurayra — your friendly neighborhood hacker from Bangladesh. By day, I’m a bug bounty chaser; by night, I morph into a digital detective unraveling the secrets of the web. These days, life feels like an unscripted episode of **Mr. Robot**, only with fewer DDoS attacks and more mind games.

Why? Over the past few weeks, I’ve been cracking critical vulnerabilities left and right — not with fancy exploits or million-dollar tools, but straight-up **brainpower**. So yeah, buckle up. Let’s take a ride down this rabbit hole together. 🌀

# 🚨 Enter: The CVE That Changed the Game

It all started on a random night. I was in my usual mode: procrastination with a side of Reddit scrolling. My phone buzzed and lit up the room.

*“Bro, we found something critical. Get on the meet!”*


I didn’t need to be told twice. I jumped onto Google Meet like a hacker on a zero-day. The crew was already there, tossing tech jargon like it was a cyber rap battle. SQLi, RCE, SSRF — the full buffet.

I cut through the noise:

**“Just gimme the URL and the CVE number.”**

Turns out, it was **CVE-2025–29927**, the infamous **Next.js vulnerability** that had been the talk of the town. It was like the **Log4Shell** of frontend frameworks, sending shockwaves through the dev and hacker communities alike.

Now, here’s the thing: I’m more of a backend/API guy. React is my comfort zone. **Next.js**? Not so much. But hey, when the cyber gods throw a challenge your way, you rise to the occasion.

# 🧩 Middleware 101: Cracking the Basics

First things first: I needed to understand the terrain. So, what’s the easiest way to learn something new?

**Google it.** Yup, no shame in that.

*Middleware: Think of it as the bouncer of web requests — sitting between the client and server, deciding who gets in, who gets blocked, and who gets redirected.*


**Cool. Got it. Let’s move.**

I examined the request that triggered the bug:

```
GET / HTTP/1.1
Host: redacted.com
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64)
Connection: close
X-Nextjs-Data: 1
Accept-Encoding: gzip
```
The response? **307 Temporary Redirect**.

Now, I’ll be honest: I’d never given that status code much thought before. But in that moment, it felt… magical. Like a breadcrumb leading me to something bigger.

# 🔥 The Payload That Broke the Wall

After some deep-diving on GitHub and ExploitDB, I found a payload buried in someone’s proof of concept (PoC):

`X-Middleware-Subrequest: src/middleware:nowaf:src/middleware:src/middleware:middleware:middleware:nowaf:middleware:pages/_middleware`
I copied it, pasted it into the request, and fired it off.

**BOOM. Auth bypassed.** I was inside the protected zone.

But just as I was about to scream “**P1!**,” I realized someone had beaten me to it.

The first reporter had already claimed the bounty — a cool **$29,000**.

Respect to the OG. 🫡

# 🧠 Pattern Recognition: The Real Hacker Superpower

Even though I missed the bounty, my brain was buzzing. I noticed something subtle yet powerful:

**The 307 Redirect only appeared when X-Nextjs-Data: 1 was in the request.**

That was my golden clue.

So I went full Sherlock Holmes on my **private programs**. First, I downloaded every scope from my bug bounty targets. Then, I used **httpx** to filter the live ones:

`httpx -td -sc -d "X-Nextjs-Data: 1"`
- `-td` → Detect underlying technologies
- `-sc` → Fetch HTTP status codes
- `-d` → Inject headers

I ended up with 50–60 live subdomains. Tried the exploit. **Nothing worked.** Frustration started creeping in.

# 🕵️ Tracing Vulnerable Versions

Then it hit me. While re-reading the PoC, I noticed a critical detail:

*The vulnerability only affects Next.js versions between 11.1.4 and 14.2.2.*


The problem? `httpx` couldn’t detect exact versions, and manually checking each one? No way. I may be a hacker, but I’m also lazy. 😏

Enter **Webanalyze** — a tool I stumbled upon on GitHub. I ran it, filtered the results with `grep`, and *voilà* — **12 potential targets**.

# 🎯 Bullseye: The Kill Streak

Now, it was time for the real fun.

- Opened **Burp Suite Repeater**
- Injected the payload into each target
- Watched the responses like a sniper on a mission

**One by one… access granted.**

Reported the first one.

**Triaged instantly.**

Then the second.

And the third.

*9 reports. All critical.3 duplicates.*


One of the program heads even reached out to me directly:

“Please stop testing this endpoint. We’re patching it right now.”


That’s when it hit me:

*I wasn’t just hacking websites. I was walking through firewalls. 🔥*


# 🤦♂️ The Facepalm Moment

A few days later, I found out that **ProjectDiscovery** had already released a **Nuclei template** for this CVE.

*Facepalm so hard, I think the neighbors heard it. 🤦♂️*


# 🎓 Lessons from the Battlefield

If you’ve made it this far, here’s your reward:

1. **Think like a hacker.** Don’t rush to act; sit back, analyze, and strategize.
2. **Understand before automating.** Tools are great, but they’re only as good as your logic.
3. **Be curious.** Every status code, every header — they’re not just noise. They’re breadcrumbs.
4. **Learn hard things.** Once you master them, you’ll find ways to simplify and streamline the process.

# ✌️ Until Next Time

This isn’t just a story about 9 criticals. It’s a story about the power of persistence, creativity, and the thrill of the hunt.

Until next time,

**Stay lazy. Stay dangerous. Stay curious.**

*— rootplinix (Abu Hurayra)* ✌️
