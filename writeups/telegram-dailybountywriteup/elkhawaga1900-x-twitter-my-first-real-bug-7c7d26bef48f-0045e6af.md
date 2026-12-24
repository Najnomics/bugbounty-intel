# X(twitter) & my first real bug

- **Source URL:** https://medium.com/@elkhawaga1900/x-twitter-my-first-real-bug-7c7d26bef48f?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250501132711/https://medium.com/@elkhawaga1900/x-twitter-my-first-real-bug-7c7d26bef48f
- **Fetched:** 2026-12-24
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8024 (id 8024)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Target & my first real bug

2 min readNov 30, 2024

# 1. Increasing Likes & Views on Tweets:

- **Vulnerability Type:** Race Condition
- **Impact:** Exploiting this race condition allows an attacker to inflate the number of likes on a tweet, potentially making the tweet go viral.
- **Exploit Method:**
- By intercepting and replaying “like” requests multiple times in parallel using tools like Burp Suite, an attacker can artificially inflate the like count on a tweet.
- The race condition occurs when multiple requests are sent before the server processes the previous ones, resulting in the tweet receiving more likes than intended.

- **Steps to Exploit:**

1. Go to X.com and select a tweet to “like”.
2. Intercept the request with Burp Suite and send it to the Repeater tool.
3. Repeat the request multiple times and add them to a group.
4. Send the requests in parallel to exploit the race condition, causing an inflated like count.
5. The attacker can also repeat this process on multiple tweets to make them viral.

- **Example of Affected Tweet:**
- [Tested Tweet](https://x.com/WeGo74/status/1608495156272971778)
- **Impact:** An attacker can manipulate the popularity of tweets by increasing the number of likes, potentially making them appear more viral or popular than they truly are.

# 2. Password Reset Exploit via Race Condition:

- **Vulnerability Type:** Race Condition in Password Reset Process
- **Impact:** This vulnerability allows an attacker to reset the password of a victim’s account by exploiting a race condition in the password reset process. The attacker must know the victim’s email address.
- **Exploit Method:**
- The attacker sends multiple password reset requests for a victim’s email address, trying to trigger multiple reset codes that can be reused to gain access to the account before the system processes them properly.
- The race condition can be triggered by sending duplicate requests or by using tools like Burp Suite to send requests in parallel, allowing the attacker to reuse the reset code before it expires or the server blocks multiple attempts.
- **Steps to Exploit:**

1. **Know the Target Email:** The attacker must know the victim’s email address.
2. **Initiate Password Reset:** The attacker triggers the password reset process, which sends a reset code to the victim’s email.
3. **Send Duplicate Requests:** Using Burp Suite or similar tools, the attacker sends multiple reset requests simultaneously.
4. **Access the Account:** By exploiting the race condition, the attacker can bypass restrictions (such as expiration of reset codes or limits on multiple attempts) and reset the victim’s password to gain access to their account.

- **Impact:** This could lead to account takeover, unauthorized access to personal data, and privacy breaches.

But resolved issue now & and got it duplicate bug
