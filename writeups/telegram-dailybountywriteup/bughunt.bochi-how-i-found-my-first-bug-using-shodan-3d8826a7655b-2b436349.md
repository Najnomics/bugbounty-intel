# How I Found My First Bug Using Shodan

- **Source URL:** https://medium.com/@bughunt.bochi/how-i-found-my-first-bug-using-shodan-3d8826a7655b?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20241222184924/https://medium.com/@bughunt.bochi/how-i-found-my-first-bug-using-shodan-3d8826a7655b
- **Fetched:** 2026-12-16
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8255 (id 8255)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
When I embarked on my pentesting journey, I never imagined my first bug would be hiding in plain sight — on an open port, no less. This is the story of how I hunted down my first vulnerability, reported it, and ultimately bagged my first bounty. Spoiler: It was a *staging area*, but it turned into a *real stage* for my pentesting debut.

Let’s get started, shall we…

# The Discovery: Hunting with Shodan

So I was testing this program let’s say `target.com` on YesWeHack and I started with the basic recon and stuff. 

As usual I opened up [Shodan](https://shodan.io), the search engine for internet-connected devices. Think of it as Google, but with a knack for finding services that shouldn’t be waving a big “open for business” sign to the world.

While tinkering with search queries, I stumbled upon an open port for `target.com`. Jackpot? Not quite. But curiosity killed the cat—and almost got into the emails!

The endpoint led me to **MailHog**, an email testing tool, accessible at [http://1.2.3.4:8025/](http://1.2.3.4:8025/.)

# What is MailHog?

[MailHog](https://github.com/mailhog/MailHog) is a great tool for developers testing email workflows. It acts like a playground for SMTP and displays emails sent during development. But leaving it publicly accessible? That’s like setting up a lemonade stand in the middle of a crime scene — it’s bound to attract the wrong crowd.

# Investigating the Vulnerability

As I clicked around the MailHog interface, I noticed a glaring issue:

- I could view all the emails in the staging environment.
- I could delete them too — oops, sorry, dev team!

These emails might not have been from production, but even staging environments can hold the keys to the kingdom. Ever heard the saying, “Loose staging environments sink ships?” No? Well, now you have.

With these findings in hand, I crafted a detailed vulnerability report, hoping to get some sweet validation — and maybe even sweeter cash.

# The Response: It’s Out of Scope?

Initially, the response from the target’s security team was a little… deflating.

*“This open access is a staging point with no production data. It’s out of scope for the bug bounty program.”*


It was like hearing, “Thanks, but no thanks.” While they appreciated my effort and praised the report, they didn’t offer a reward but they did award me points for my well written report.

But I wasn’t ready to throw in the towel — or the port scanner. I knew that even staging environments could be a goldmine for attackers. After some polite back-and-forth (with a dash of persistence), they agreed to secure the endpoint and awarded me **£300 in bounty**.

It turns out, when you’re on the right track, persistence can turn “out of scope” into “in your wallet.”

# Lessons Learned

1. **Persistence Pays Off**
Just because a bug is labeled “out of scope” doesn’t mean it’s out of value. Sometimes you just need to spell out the risk more clearly.
2. **Staging Isn’t a Safe Stage**
Treat staging like production — because attackers don’t care what you call it. If it’s open, it’s fair game.
3. **Quality Reports Win the Day**
A well-written report is like a great punchline — it leaves an impression. Always include details, evidence, and clear risk explanations.

# My First Bounty

That £300 reward wasn’t just about the money. It validated my skills and reinforced that I was on the right track. Plus, it’s not every day you can say you got paid for pointing out someone else’s email mess.

For anyone new to pentesting, tools like Shodan can be your best friend — or at least your *partner in crime-fighting*. Who knows? Your first bug might just be one open port away.

Good Luck! Happy Hunting!

Feel free to connect with me on [LinkedIn](https://www.linkedin.com/in/yash-nimbalkar/).
