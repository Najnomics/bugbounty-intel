# How I Bagged $300 for a Sneaky yet Simple Bug

- **Source URL:** https://medium.com/@thedevtaskofficial/how-i-bagged-300-for-a-sneaky-yet-simple-bug-f21a8a02b6e1?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250204045451/https://medium.com/@thedevtaskofficial/how-i-bagged-300-for-a-sneaky-yet-simple-bug-f21a8a02b6e1
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8635 (id 8635)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# **How I Bagged $300 for a Sneaky yet Simple Bug**

**Bug Bounty Hunting: The Art of Finding Hidden Vulnerabilities**

Bug bounty hunting is an exciting blend of patience, curiosity, and yes, a bit of luck. It’s about thinking outside the box and always wondering, *“What if?”* One evening, while casually poking around a contact form on a popular platform, I stumbled upon something that instantly caught my attention. It was a simple form, the kind you’d expect on any website — but something about it felt off.

**The Discovery: A Little Tweak, Big Consequences**

I was going through the usual motions of testing web forms, entering random data, and trying to break things in a controlled way. But then, I had a hunch — *What happens if I manipulate the URL in some way?* In the world of bug bounty hunting, a simple idea can sometimes lead to unexpected discoveries. So, I added `?email=attacker@example.com` to the end of the form’s URL.

At first, I thought it might trigger some kind of error, or perhaps a validation message would pop up, telling me my input wasn’t valid. But instead, the form silently accepted the change — no warning, no indication that anything was wrong. That’s when I knew I had found something interesting.

**A Silent Vulnerability: Email Injection Exposed**

When I checked the results, my injected email address didn’t show up in the form’s visible fields, nor did any error messages appear. But here’s the kicker: all the messages sent through the form — whether they…
