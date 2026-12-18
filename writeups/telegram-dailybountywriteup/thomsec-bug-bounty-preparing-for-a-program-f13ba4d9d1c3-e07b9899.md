# Bug Bounty — Preparing for a Program

- **Source URL:** https://medium.com/@thomsec/bug-bounty-preparing-for-a-program-f13ba4d9d1c3?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251126143834/https://medium.com/@thomsec/bug-bounty-preparing-for-a-program-f13ba4d9d1c3
- **Fetched:** 2026-12-18
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/3532 (id 3532)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Bug Bounty — Preparing for a Program

This is a short post to sum up the information I have to get started on my first Bug Bounty program, How I prepare to not get in jail and why I chose this program. I spare you the “What is Bug Bounty?” as many blog posts cover that already.

There is a chance I am forgetting something or doing it in an non-optimal way. Please contact me, both for my personal knowledge and the quality of the post.

## Setup

I’m hacking on a VM running Kali Linux. The main tools I use are Firefox and its developer mode, the FoxyProxy setup to redirect my traffic through Burp Suite, the containers activated and Burp Suite among others \[1\].

## Choosing a program

As I am based in Europe and for tax reasons, I chose Intigriti as my first platform, choice that might change or expand in the future, or not.

For the program, my requirements are:

\- Safe harbour, a condition which makes sure I will not be sued me for the work associated with my report, in the case where I find and exploit a vulnerability.

\- A clear payout policy, as many programs display “a maximum bounty of”, I personally prefer a program that displays minimum payouts for findings of different severity.

The program offered by Visma filled both requirements, hence I chose it. May you make me rich, Visma!

## Program details

I will not rewrite the rules of engagements here but here are some interesting requirements:

\- The account used to hack to be the intigriti provided one.

\- They require a custom user agent and header. It guarantees their defense team that the abnormal behaviour is part of a bug bounty program and thus they should not block it.

\- They accept the use of automatic scanning tools only up to 20 request per second, to make sure their network can handle the traffic.

## Creating a custom Header/User Agent

Intigriti provides a guide for it and as said above, this is a requirement for the Blue Team to not block the suspicious request, or for the researcher to not get in legal troubles \[2\].

In Burp Suite, under the Proxy tab, open the settings

Make sure you are in the Tools > Proxy page and scroll down to “Match and Replace rules”, the click on add.

## The scope

You probably know it already, but staying in scope is what keeps the police from knocking at your door for the range of addresses, and what gets you paid and gets you a good reputation in case of non duplicate for the type of vulnerability. So read the rules of engagement for your program, twice if needed!

That said, I am ready to get started on the program and hopefully for me, maybe find non duplicates. Wish me luck!

## References

\[1\] Support Mozilla, “Multi-Account Containers”, [https://support.mozilla.org/en-US/kb/containers#](https://support.mozilla.org/en-US/kb/containers#)

\[2\] Inti, “Understanding testing requirements”, [https://kb.intigriti.com/en/articles/5412984-understanding-testing-requirements](https://kb.intigriti.com/en/articles/5412984-understanding-testing-requirements)
