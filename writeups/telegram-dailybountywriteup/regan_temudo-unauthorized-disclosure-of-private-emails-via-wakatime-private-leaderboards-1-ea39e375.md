# Unauthorized Disclosure of Private Emails via WakaTime Private Leaderboards

- **Source URL:** https://medium.com/@regan_temudo/unauthorized-disclosure-of-private-emails-via-wakatime-private-leaderboards-197361b80476?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250807182350/https://medium.com/@regan_temudo/unauthorized-disclosure-of-private-emails-via-wakatime-private-leaderboards-197361b80476?source=rss------bug_bounty-5
- **Fetched:** 2026-12-15
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10452 (id 10452)
- **Method:** trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Unauthorized Disclosure of Private Emails via WakaTime Private Leaderboards

Sometimes privacy issues don’t come from zero-days or fancy payloads they come from **features doing more than they should**. This time, the spotlight is on **WakaTime**, a productivity tool many devs use to track their coding hours.

And yes, this one involved **email addresses leaking quietly** no XSS, no auth bypass just… misused logic.

# The Report in Question

**Reporter**: [ctrl\_cipher](https://web.archive.org/web/20250807182350/https://hackerone.com/ctrl_cipher)

**Target**: [WakaTime](https://web.archive.org/web/20250807182350/https://wakatime.com/) (Private Leaderboards feature)

Here’s the situation: WakaTime allows users to create **private leaderboards** and invite others to join using usernames or profile URLs.

But once someone joins?

Boom their **private email** is revealed to the leaderboard creator (and possibly other members), even if their profile is set to hide it.

# How It Works

Steps to reproduce were dead simple:

1. Log into [wakatime.com](https://web.archive.org/web/20250807182350/https://wakatime.com/)

2\. Create a private leaderboard

3\. Invite another user via username or profile link

4\. Have them accept the invite

5\. Look at the leaderboard page → **email visible**

No user consent. No warning. Just exposure.

# So… Is It a Bug?

Technically? Yes.

**This violates user privacy expectations.**

Even if emails are stored internally, showing them on a leaderboard without **explicit opt-in** breaks the trust model.

And from a compliance standpoint (think: **GDPR**, **CCPA**) this is not something a SaaS platform wants lingering in production.

# The Risks

- **Email harvesting**: Just script invites and log accepted ones.
- **Targeted phishing**: Easy targets, now with developer context.
- **Privacy bypass**: Users explicitly set their emails as private.
- **Low barrier**: Anyone with an account can exploit it.

# What We Can Learn

This isn’t the first time a “feature” becomes a vulnerability. It’s a good reminder for builders, testers, and bug hunters alike:

# Lessons:

- Just because data is in your DB doesn’t mean it’s safe to show
- Privacy settings must cascade to **every feature**
- Recon isn’t just for endpoints inspect **user flows** too
- Think like a user, not just like a dev

# Final Thoughts

You don’t need a critical CVSS 10.0 exploit to cause damage. Sometimes, exposing an email is enough to tip the scale.

This report may seem minor to some but to the user who never consented to expose their identity? It’s a real-world issue.

So shoutout to [**ctrl\_cipher**](https://web.archive.org/web/20250807182350/https://hackerone.com/ctrl_cipher) for spotting the flaw.

And to everyone else keep your recon sharp and your privacy filters tighter.

Until next time, watch what your features are *really* exposing.

*Enjoyed this?*

*Subscribe to me on Medium and turn on email notifications so you never miss a walkthrough, bug bounty write-up, or practical hacking guide.*


# Stay Connected

**Follow me on social media and hacking platforms** to stay in the loop and level up together:

- **LinkedIn**: [*Regan Temudo*](https://web.archive.org/web/20250807182350/https://www.linkedin.com/in/regan-temudo/)
- **Respect me on Hack The Box**: *Hack The Box ::* [*ReganTemudo*](https://web.archive.org/web/20250807182350/https://app.hackthebox.com/profile/464793)
- **Check my TryHackMe profile**: [*T.Regan*](https://web.archive.org/web/20250807182350/https://tryhackme.com/p/T.Regan)

*Got questions? Stuck somewhere?* 

***Feel free to message me****. Just hackers helping hackers.*
