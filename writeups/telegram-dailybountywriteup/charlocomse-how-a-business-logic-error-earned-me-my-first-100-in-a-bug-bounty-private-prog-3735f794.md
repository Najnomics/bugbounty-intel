# How a Business Logic Error Earned me my First 100$ in a Bug Bounty Private Program

- **Source URL:** https://medium.com/@charlocomse/how-a-business-logic-error-earned-me-my-first-100-in-a-bug-bounty-private-program-7a13af06f7d1?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905093934/https://medium.com/@charlocomse/how-a-business-logic-error-earned-me-my-first-100-in-a-bug-bounty-private-program-7a13af06f7d1
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9730 (id 9730)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How a B**usiness Logic Error Earned me my First 100$ in a Bug Bounty Private Program**

**First things first**, I’m not a full time Bug Bounty hunter — I’m doing this as a hobby, trying to understand how things work and hoping to make a little money along the way.

In this post, I’ll try to explain how it works and why Bug Bounty programs can be a huge opportunity for those interested in cybersecurity. But first, let me explain what a Bug Bounty is for anyone discovering it for the first time.

**What is a BB ?**

**Bug bounty** is like getting paid to hack — but in a good way.

Companies invite ethical hackers to find bugs or security holes in their websites, apps, or systems.

If you find something serious and report it nicely, you can earn cash (called a bounty).

It’s all about helping companies stay safe while making money doing what you love.

Think of it as treasure hunting for tech geeks.

**The Vulnerability That Earned me those $$**

When I hunt for bugs, I usually work with **two different accounts** — it helps me test scenarios like cookie sharing, self-XSS vs. stored XSS, broken access controls, and more.

One day, while testing a web application for a private program, I decided to **change the email address** on one of my accounts. After the update, I logged out and moved on.

A few minutes later, I tried logging back in — just to check if everything was working properly. Out of habit, I typed in the **old email address**, and to my surprise…

**BOOM! It worked.**

So now I had:

- One password
- Two email addresses
- And both could log into the *same* account

That’s when I realized: this was more than just a UX issue — this was a **business logic flaw**.

We can identify multiple risks :

- **Risk of account compromise:**
If the old email address has been compromised or is controlled by an unauthorized party, it may allow continued access to the user account, even after an update.
- **Privacy violation:**
An attacker could access personal or sensitive information by exploiting the old email address. This could expose the company to compliance risks with regulations such as the**GDPR (General Data Protection Regulation)** or the **CCPA (California Consumer Privacy Act)**.

**Resume :**

- **CVSS Score** : **3.7 (**Low)
- **Bug Type** : Business Logic Errors (CWE-840)

## Final Thoughts

This wasn’t a high-impact vulnerability. But for me, it was a huge milestone.

It proved that even **low-severity bugs** matter — and they can still earn you bounties and respect from security teams.

More importantly, it reminded me that **understanding how a system works — not just breaking it — is often the key** to finding great bugs.

If you’re just getting started, don’t worry about not being an expert.

**Start small, stay curious, and don’t give up.**

The bug bounty world is full of learning opportunities — and your first reward might be closer than you think.

## Bonus: Tips & Resources for Beginner Bug Bounty Hunters

If you’re just getting started in bug bounty hunting, here are some **tools, platforms, and tips** that helped me (and many others) along the way:

## Read Bug Bounty Reports

Reading past write-ups is one of the **fastest ways to learn**:

- **HackerOne Hacktivity**: Public disclosure of real bug reports.
- **Bugcrowd Disclosures**: Another great place to see valid submissions.
- **Pentester.land**: Curated list of top-quality write-ups.
- [**Twitter/X**](https://x.com): Follow hunters like @arkadiyt, @haqpl, @nahamsec, @edoverflow — many share discoveries and insights.

## Platforms to Join Bug Bounty Programs

- [**HackerOne**](https://hackerone.com)
- [**Bugcrowd**](https://bugcrowd.com)
- [**YesWeHack**](https://yeswehack.com)
- [**Intigriti**](https://intigriti.com)
- [**OpenBugBounty**](https://openbugbounty.org) *(low barrier to entry)*
- [**Zerocopter**](https://zerocopter.com) *(EU-based platform)*

*Some programs are private — stay active, and you’ll get invites as you build a reputation.*


## Learn & Practice

- **PortSwigger Web Security Academy** (free and interactive): [https://portswigger.net/web-security](https://portswigger.net/web-security)
- **HackTheBox / TryHackMe**: Great for sharpening your hacking skills.
- **OWASP Top 10**: Know it by heart — it’s the foundation.

## Personal Tips

- Always take **detailed notes** — it helps you track what you’ve tested and why.
- **Report clearly**: Even a great bug can get ignored if your report is messy or confusing.
- **Stay patient**: You’ll get dry runs, but each one teaches you something.
- **Try weird stuff**: Logic bugs, race conditions, forgotten flows — they’re often gold mines.

If you wanna support my work, or if my articled learned you something don’t hesitate to follow me !

Bonus Tool :

If you’re a beginner in Bug Bounty i made a flask application at [https://github.com/Charlocomse/Fowl](https://github.com/Charlocomse/Fowl) wich will scan with multiple tool the website you’re hunting on.

#CyberSecurity #BugBounty #EthicalHacking #BugBountyHunting #CareerGrowth
