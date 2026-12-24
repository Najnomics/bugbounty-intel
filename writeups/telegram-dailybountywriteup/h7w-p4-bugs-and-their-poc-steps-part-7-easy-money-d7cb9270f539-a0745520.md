# P4 bug’s and their POC steps | Part 7 | $Easy Money$

- **Source URL:** https://medium.com/h7w/p4-bugs-and-their-poc-steps-part-7-easy-money-d7cb9270f539?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250406094132/https://medium.com/h7w/p4-bugs-and-their-poc-steps-part-7-easy-money-d7cb9270f539
- **Fetched:** 2026-12-24
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7836 (id 7836)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# P4 bug’s and their POC steps | Part 7

Read For Free- [https://nexguardians.com/p4-bugs-and-their-poc-steps-part-7/](https://nexguardians.com/p4-bugs-and-their-poc-steps-part-7/)

This is part 7 of P4 bug’s if you haven’t check previous part then check it out. [Part 1](https://nexguardians.com/p4-bugs-and-their-poc-steps-part-1/) , [Part 2](https://nexguardians.com/p4-bug-and-their-poc-steps-part-2/), [Part 3](https://nexguardians.com/p4-bugs-and-their-poc-steps-part-3/), [Part 4](https://nexguardians.com/p4-bugs-and-their-poc-steps-part-4/), [Part 5](https://nexguardians.com/p4-bugs-and-their-poc-steps-part-5/), [Part 6](https://nexguardians.com/p4-bugs-and-their-poc-steps-part-6/)

Hi everyone, I am socalledhacker, i am a security researcher , penetration tester, certified ethical hacker and a web3 noob. In past months, I have discover lot’s of bugs but in today’s article we are going to discuss about low hanging fruits or P4 vuln’s as they are very easy to find and also present in almost every website. So let’s start with our first vulnerability.

# 1. No rate limit on report for other user comment

This bug is also consider as P4 bug. This bug is simple as you can understand this by it’s name. Like lot’s of website have comment section and they have a specific feature of report other user comment if you found that sensitive.

In order to exploit this feature let’s say there is no rate limit on that and the comment got deleted after a specific number of reports to that comments, now you can capture the report comment request to Burpsuite and send it to intruder and start attack and after a number of request you will se that the comment got deleted.

POC Time… :)

**Description:-** The “report comment” functionality on the platform allows users to report comments that may be offensive or inappropriate. However, there is no rate limiting on the report request, which enables an attacker to automate the reporting process and reach the threshold number of reports required for comment removal.

**Steps to reproduce:-**

1. Visit page [https://example.com/blog/page4/report-comment?comment\_id=33](https://example.com/blog/page4/report-comment?comment_id=33)
2. Report this comment and capture request in Burpsuite
3. Send this request in burpsuite intruder and start attack
4. After few minutes the user comment got deleted

**Impact:-** The absence of rate limiting on the “report comment” feature allows attackers to automate reporting and remove legitimate comments without genuine user input. This can lead to unauthorized censorship, negatively affect user experience, and erode trust in the platform’s…
