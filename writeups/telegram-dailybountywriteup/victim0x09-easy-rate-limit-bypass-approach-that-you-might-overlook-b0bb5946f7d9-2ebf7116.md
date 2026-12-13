# Easy Rate Limit Bypass approach that you might overlook

- **Source URL:** https://medium.com/@victim0x09/easy-rate-limit-bypass-approach-that-you-might-overlook-b0bb5946f7d9
- **Fetched from:** https://medium.com/feed/@victim0x09
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15047 (id 15047)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Hello again, folks!🥂

Hope y’all are doing well! *as usual..*

I’m really glad to see that a lot of you liked the previous writeup🥂…

Note: First few writeups will cover beginner friendly bugs and methodologies only; will also drop some more technical findings in future writeups.

So, Let’s get started…

### what exactly is rate limiting?

Have you ever noticed why you can only try OTPs 3 times? to prevent attackers from performing brute-force attacks, right? Yehh.

So, Rate Limits are generally implemented on the services/resources that are most likely to be abused by malicious attacker. It can be performed with multiple malicious intents. Be it brute force attacks, Denial of service or resource quota exhaustion, attackers can take advance of lacking rate limits in these very scenarios.

But configuring rate limiting properly is also as important as implementing it.

Let’s see an example of one of these rate limiting loopholes that attackers find to bypass these security configurations:

In this writeup we will cover one of the techniques followed by hackers to bypass rate limiting i.e. Rate limit bypass due to lack of case normalization on email.

### What is case normalization in emails?

Email case normalization means converting an email address to a consistent letter case so that comparisons, storage, and searching work reliably.

For example:

- John.Doe@GMAIL.COM
- john.doe@gmail.com
- JOHN.DOE@gmail.com

A common normalized format is:

john.doe@gmail.com

Okay… let’s see some real-world examples where this can be utilized to bypass rate limit👇

#### Notice this field in response body:

"attempt\_left":4

So, this value gets reduced each time your request hits the server and once this value becomes 0, you can’t send/generate any OTP anymore…

But…

The endpoint POST /pages/SendGuestUserOtp does not perform case normalization on email addresses before processing them. As a result, email addresses differing only in letter casing (e.g., user@example.com and User@example.com) may be treated as separate identities by the application, despite generally resolving to the same mailbox.

so, after you’re rate limited with "attempt\_left”:0 you can just manipulate the case of characters in email addresses and the application treats them as distinct addresses but keeps generating OTPs/sending mails to the same mailbox.

and thus, the RATE LIMIT IS BYPASSED!!!💀

So, Impact is as same as “lack of Rate Limit”, so make sure that you need to mention in the report that, existing security controls were bypassed, so this will be considered as a valid issue. Severity can be based on the endpoint or service that is impacted.

So, I had reported a similar issue to a self-hosted program and got rewarded for the same:

So, this is all for today’s writeup… see y’all in next one.🫡

Until then, 

KEEP LEARNING AND KEEP HACKING!!!🧗

Wishing you all the very best!!🥂
