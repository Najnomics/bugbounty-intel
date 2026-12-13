# How Subdomain Fuzzing Earned Me a $35,000 Bug Bounty!

- **Source URL:** https://medium.com/@ibtissamhammadi1/how-subdomain-fuzzing-earned-me-a-35-000-bug-bounty-994b39763451?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250615230758/https://medium.com/@ibtissamhammadi1/how-subdomain-fuzzing-earned-me-a-35-000-bug-bounty-994b39763451
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8727 (id 8727)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# **How Subdomain Fuzzing Earned Me a $35,000 Bug Bounty!**

In the vast cybersecurity landscape, sometimes the most remarkable discoveries come from revisiting old territory with fresh eyes.

As a security researcher, I’m thrilled to share my recent collaboration with the talented **Orwa Atyat** which led to an incredible **$35,000 bug bounty**.

Our journey began with a simple *subdomain fuzzing* technique and evolved into chaining multiple critical vulnerabilities.

*“The best bugs are often hiding in plain sight, waiting for someone patient enough to look.”*


# The Hunt Begins: Setting Our Sights

Early in 2024, I challenged conventional wisdom by re-testing previously discovered vulnerabilities.

My target? The robust **admin.Target.com domain**.

While others might have overlooked this seemingly well-tested surface, I believed there was more to uncover through methodical *subdomain fuzzing*.

# Unleashing the Power of Subdomain Fuzzing

The heart of our discovery lay in a carefully crafted fuzzing command:

`ffuf -w /subdomain_megalist.txt -u 'https://adminFUZZ.Target.com' -c -t 350 -mc all -fs 0`
This seemingly simple command revealed a golden nugget: **admintest.Target.com**.

What made this discovery particularly interesting was how the subdomain had been overlooked by others.

*“Success in bug bounty hunting isn’t just about running tools — it’s about understanding what the results are telling you.”*


# Breaking Through: Authentication Bypass & Broken Access Control

The initial redirect to the login page might have discouraged less persistent hunters.

However, careful analysis of the response headers in **Burp Suite** revealed an intriguing possibility for authentication bypass.

The breakthrough came through a methodical process:

1. Removing specific response headers
2. Implementing Burp’s Match and Replace rules
3. Successfully accessing the restricted adduser.aspx endpoint

*“Sometimes, the most effective vulnerabilities aren’t in the code itself, but in how the application handles our responses.”*


# Diving Deeper: SQL Injection Discovery

After gaining administrative access, a particularly interesting endpoint caught our attention: **SQLQuery.aspx**. A simple query:

`Select * from users`
This basic command unveiled a treasure trove of sensitive user data, demonstrating the severe impact of this vulnerability chain.

# Escalating to Remote Code Execution

The discovery of SQL injection opened doors to an even more critical vulnerability.

Through **MSSQL**’s xp\_cmdshell functionality, we achieved remote code execution using the following sequence:

```
SP_CONFIGURE "show advanced options", 1
RECONFIGURE
SP_CONFIGURE "xp_cmdshell", 1
RECONFIGURE
```
The moment of truth came with a simple command:

`xp_cmdshell 'whoami'`
*“The real art of bug bounty hunting lies not in finding individual vulnerabilities, but in understanding how they can be chained together for maximum impact.”*


# The Reward: More Than Just Money

Our careful documentation and demonstration of the vulnerability chain led to a **$35,000 bounty** reward.

This success reinforces an important lesson: in bug bounty hunting, quality truly trumps quantity.

# Lessons for Future Hunters

Throughout this journey, several key insights emerged:

- Always analyze redirect responses thoroughly in Burp Suite
- Never underestimate the power of *subdomain fuzzing* for discovering new attack surfaces
- Focus on escalating vulnerabilities before reporting
- Build comprehensive chains to demonstrate maximum impact

*“The most valuable bug bounties come from thinking like both an attacker and a defender.”*


# Looking Forward

As someone who started from scratch in bug bounty hunting, this journey means more to me than just the monetary reward.

Every sleepless night spent learning, every failed attempt, and every small victory has led to this moment.

I still remember when subdomain fuzzing seemed like advanced technology to me, and now I’m here sharing my success story with you.

**Remember: every target has potential vulnerabilities waiting to be discovered.**

**It’s not about having the most sophisticated tools — it’s about having the patience to look where others haven’t.**
