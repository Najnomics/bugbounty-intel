# Chain of Rate Limit Bypass and Weak Token Expiry Leads To Account Take Over

- **Source URL:** https://medium.com/@bilalresearcher/chain-of-rate-limit-bypass-and-weak-token-expiry-leads-to-account-take-over-0cf794fef31c?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240829112253/https://medium.com/@bilalresearcher/chain-of-rate-limit-bypass-and-weak-token-expiry-leads-to-account-take-over-0cf794fef31c
- **Fetched:** 2026-12-25
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7073 (id 7073)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 🔴Chain of Rate Limit Bypass and Weak Token Expiry Leads To Account Take Over

Hi everyone,

Back with a little chain.

Let me break it down for you So let’s begin!

*- First off, let’s understand the process of password reset on the website.*


*It’s a usual process: the user enters their email and receives a link like this on their email: TARGET.COM/redirect?action=reset\_password&lang=EN&code=CODEHERE*

*The key thing to notice is that the website relies entirely on one parameter value, “CODE”.*

*This parameter value is guessable but takes time.*


# Now onto the next step: does the token expire?

*Something important to know is that while the parameter value is guessable, it takes time.*

*I left the email unopened for a day and returned to it. Indeed, the token didn’t expire, and I was able to reset the password.*


- But now, the crucial point is to see if there’s a Rate Limit. This is where we attempt brute force for the token and instantly reset the password.
