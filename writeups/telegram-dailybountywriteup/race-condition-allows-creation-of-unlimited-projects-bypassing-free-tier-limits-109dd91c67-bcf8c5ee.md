# Race Condition , Allows creation of unlimited projects, bypassing free-tier limits.

- **Source URL:** https://dark0x.medium.com/race-condition-allows-creation-of-unlimited-projects-bypassing-free-tier-limits-109dd91c6783?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250802225321/https://dark0x.medium.com/race-condition-allows-creation-of-unlimited-projects-bypassing-free-tier-limits-109dd91c6783
- **Fetched:** 2026-12-12
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7480 (id 7480)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# My First P2 : Race Condition , Allows creation of unlimited projects, bypassing free-tier limits.

بِسْمِ اللَّـهِ الرَّحْمَـٰنِ الرَّحِيمِ

# - introduction

A race condition happens when a system tries to handle many requests at the same time without controlling them properly. This can cause problems. In this writeup, I will show how I found and used a race condition on a website. The website allows users to create projects, but I was able to create more than the limit allowed for free users.

# - Vulnerability Description

The website allows free users to create only two projects. But I found that if I sent many requests at the same time, I could create more than two projects. The website didn’t check the limit properly between the requests.

# - Scenario :

- Let me explain how I found this vulnerability step by step. I was testing the project creation feature on the website. First, I signed up for a free account, which allowed me to create two projects. I tried creating two projects, and it worked as expected.

After that, I wanted to test if there was a way to bypass this limit. I opened Burp Suite to capture the requests sent to the server when I created a project.

then create group to be able to send the many requests in the same time

Now click the down arrow and choose *send group in parallel*

And boom :

the website created more than two projects, even though it should not have allowed it.

# - Discovery Process

During my testing, I noticed that the server was not checking the project limit fast enough between each request. This was a sign of a race condition. Normally, the server should block any new project creation requests once the limit is reached. However, because I sent the requests so fast, the server didn’t have time to stop them all. Each request was processed as if it was independent. By using Burp Suite to automate the sending of these requests in quick succession, I was able to bypass the limit.

# **- Conclusion** :

This scenario shows how even small timing issues in a system can lead to significant vulnerabilities. By sending requests quickly, I was able to exploit a race condition and create more projects than allowed. This kind of vulnerability could be exploited by malicious users to gain an unfair advantage or abuse the system’s resources.

After reporting the vulnerability, I found out that it had already been reported by another researcher. Although the issue was valid, it was marked as a duplicate in the bug bounty platform. This shows how common race condition vulnerabilities can be, and why it’s important to address them early in the development process.

Happy Hacking!!

follow me :

→ [linkedin](https://www.linkedin.com/in/mahmoud-hatem-1026b22b5/)

→ [Facebook](https://www.facebook.com/profile.php?id=100080109703872)
