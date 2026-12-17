# How I got my first bug bounty

- **Source URL:** https://medium.com/@b1ayn/how-i-got-my-first-bug-bounty-8772d41bccba?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240223134614/https://medium.com/@b1ayn/how-i-got-my-first-bug-bounty-8772d41bccba
- **Fetched:** 2026-12-17
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/4976 (id 4976)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Hi all my name is B1ayn and i am a bug bounty hunter.Today I’m going to tell you how I found my first bug bounty find.

# What is no rate Limit ?

No rate limit is a flaw that doesn’t limit the no of attempts one makes on a website server to extract data. It is a vulnerability which can prove to be critical when misused by attackers. **Real Life Example**: When you try to login to your account, after 3–4 wrong attempts, your account gets suspended for some hours.

# Where we can find it ?

*We can esaily find Rate limit in forgot password link Registion page in otp sending .in these tupe of activity we can find rate limit.*


# **Time to Practice**

1. **We will use BurpSuite when doing this test.**
2. **We select the target site (example:B1ayn.com).**
3. **Register to the site.**
4. **Then send request to reset my password**
5. **Let’s capture the outgoing request with BurpSuite**

# Let’s move on to BurpSuite:

**1.capture the outgoing request with BurpSuite:**

**2.Send it to intruder :**

*clear all,then add only 0.3 Accept-Language: en-US,en;q=$0.3$ like this*

**3.Going to payload section select number as a payload:**

*Then send payload 1 from 100(links you want to send ) and in the gap from 1*

**Start Attack**

*Wow !! we reicived 100 mails in just 2 min.*

Follow me for more writeups!
