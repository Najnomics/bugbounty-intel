# How I found the “No Rate Limit” on multiple websites

- **Source URL:** https://medium.com/@nitishkumar3ar/how-i-found-the-no-rate-limit-on-multiple-websites-a8e170fc6064?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20220930171310/https://medium.com/@nitishkumar3ar/how-i-found-the-no-rate-limit-on-multiple-websites-a8e170fc6064
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/376 (id 376)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How I found the “No Rate Limit” on multiple websites

Hello everyone! I’m Nitish, hope you all are doing great. In this, I will share how I found “No Rate Limit” on many public websites and a government website in just under 2 mins. I tried many vulnerabilities such as CSRF, IDOR, and Business Logic Bugs, etc. Where “No Rate Limit” is just a part of my findings.

# What is no rate Limit?

No Rate Limit is a type of computer security vulnerability typically found in web applications. No Rate Limit enables attackers to perform actions on the web application where the attacker can do signup creation, password reset, or 2FA of other users. No Rate Limit vulnerability may be used by attackers to bypass access controls such & as Bruteforce tokens and passwords without any limiting of any requests. There should be protection of the web application for sensitive actions. Attackers send a high number of requests to perform desirable actions to get access to the application or accounts.

# Where we can find it?

we can easily find the scope of this vulnerability is not limited only to forget password page you can also use it in comments, adding users (where you need to send an invite email), sending GIFs or messages, sending OTPs, etc.

For the testing rate limit, we don’t need any high tool. we can find it by using the Burp suite

Let’s consider my target is redacted.com we test the No Rate Limit on forgot password page. For that first, we have to need to create an account in redacted.com and then send a request to reset my password.

STEP 1 — Capture the request in Burp Suite.

STEP 2 — Intercept the request in Burp and forward till you found your number in the request like {“email”:” your email here”}

STEP 3 — Now send this request to the intruder and repeat it 100 to 200 times by fixing any arbitrary payload that doesn’t no affect request I choose User-Agent: Mozilla/$5$.0 or Accept-Language: en-US, en;q=0.$5$

STEP 4 — You will get 200 ok status code & 100 + emails in your INBOX

# Impact

An Adversary can carry out a No Rate-Limit attack and also can take over the victim’s Account. Also, an adversary can manage to log in through any other user’s account.

# **Recommendations**

There should be proper protection on the web application for limiting the user’s simultaneous requests. Any user should be Rate limited if He/She sends or races a high amount of requests in a significant amount of time.

That’s all, thank you very much for reading it till the last. Hope you would have enjoyed it.
