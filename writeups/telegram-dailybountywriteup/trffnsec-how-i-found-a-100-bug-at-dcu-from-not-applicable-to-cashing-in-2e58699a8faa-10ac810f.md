# How I Found a €100 Bug at DCU

- **Source URL:** https://medium.com/@trffnsec/how-i-found-a-100-bug-at-dcu-from-not-applicable-to-cashing-in-2e58699a8faa?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20241104121851/https://medium.com/@trffnsec/how-i-found-a-100-bug-at-dcu-from-not-applicable-to-cashing-in-2e58699a8faa
- **Fetched:** 2026-12-16
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7762 (id 7762)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
🔍 *Once upon a time in the world of bug hunting…* I received an invite from Dublin City University to test their digital realms. Armed with my trusty automation tools, [Nuclei](https://github.com/projectdiscovery/nuclei) and [Afrog](https://github.com/zan8in/afrog), I went full throttle but hit a wall. 🤔 *Not even a breadcrumb of vulnerability showed up!*

# The Manual Hunting Quest 🕵️♂️

With automation failing me, I went old school — *manual mode activated.* I zoomed in on **example.com**, a neat IDE-like platform for DCU students. *Cue hacker instincts*: time to dig deep.

👣 Crawling the site, I sniffed out some interesting directories:

- `/home`
- `/features`
- `/s/auth` (*Hello, potential jackpot!*)

# The `/s/auth` Goldmine 💰

This endpoint was wide open for *anyone* to add content and even host web pages. Imagine the possibilities! I prepped a suave HTML POC that screamed, *“Hey, I’m pro-level, look at this hack!”* and reported it via YesWeHack.

💬 **Status:** Under Review.

⏳ **Me:** Refresh. Refresh. Refresh. (Oh, we all know the feeling!)

# Plot Twist 🤯

Next day, DCU’s security team responds *on the very same endpoint*. 📝 They said it was intended for public use — mind blown. *Cue deflation.* 😩 I almost conceded, accepting it as an “expected vulnerability.”

# The “Wait, What?” Moment 💡

Days later, inspiration struck after seeing a video of HedgeDoc on YouTube (the tech powering this platform). The video showcased signup features and a page host button, which the DCU version *lacked*. It was clear: **Only authenticated users should use this, and they hadn’t said a peep about it on the site**.

🚨 *Time for a rebuttal!* I pushed back for a re-evaluation, argued my case, and… radio silence.

⏳ Two weeks passed until… 📨 “Report accepted. Issue fixed. €100 reward.” 💥 *Bingo!* They restricted the endpoint to **403 Forbidden**.

# Lessons Learned 💡

1. Even if a report is initially dismissed, **push for clarity**.
2. Demonstrate the *real-world impact* and be persistent. Respect and rewards will follow. 💪

# Bonus Tease 🐱💻

Oh, and stay tuned for my next story about finding a Host Header Injection (out-of-scope by policy but under review now). *RTFS* moments, am I right? 😅
