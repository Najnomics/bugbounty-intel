# Dependency Confusion

- **Source URL:** https://medium.com/@sakshirathore3478/dependency-confusion-a-namespace-takeover-story-fa334533bd50?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240907043551/https://medium.com/@sakshirathore3478/dependency-confusion-a-namespace-takeover-story-fa334533bd50
- **Fetched:** 2026-12-25
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7180 (id 7180)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Dependency Confusion: A Namespace Takeover Story

Hello. I am Sakshi Rathore, a Cyber Security Student and Bug Bounty Hunter.

In the world of software development, we often focus on securing our code, but sometimes the risks lie in the dependencies we rely on. I recently stumbled upon a bug that perfectly illustrates this, which I like to call “Dependency Confusion: Namespace Takeover.” Here’s how it all went down.

## The Discovery

While I was assessing a target for vulnerabilities, I found a file that caught my eye. This file, which I discovered using the JS Miner Extension, listed several package names associated with the organization. My curiosity was piqued, so I decided to check out these packages on npmjs.com to see if they were properly secured.

But instead of finding what I expected, I ran into a 404 error. The organization’s namespace didn’t exist on npmjs! This meant that anyone, including a potential attacker, could claim the namespace and publish packages under the organization’s name. The thought of what could go wrong if someone with bad intentions got hold of it made me realize the seriousness of the situation.

## The Exploit

To see if this was really as big a deal as I thought, I decided to try and claim the namespace myself. I wasn’t expecting it to work, but to my surprise, it was incredibly easy. Within minutes, I had control over the organization’s namespace. If I wanted, I could’ve published packages under their name, potentially leading to severe security issues for them. But of course, that’s not what I was there to do.

## Reporting and Reward

I knew I had to let the organization know about this vulnerability before it became a real problem. So, I reported the issue to them, explaining how I was able to take over their namespace and what they needed to do to fix it. They were quick to respond, and they appreciated the heads-up. As a thank you, they even rewarded me with 100 Euros, which was a nice bonus and a little warning!

## Conclusion

Dependency Confusion is a real threat, and Namespace Takeover is just one way it can manifest. This little adventure reminded me of how important it is to stay vigilant and proactive in securing not just your code, but everything around it. In this case, a simple oversight could have led to major security risks, but fortunately, we caught it in time. And hey, a little extra cash in the pocket doesn’t hurt either!
