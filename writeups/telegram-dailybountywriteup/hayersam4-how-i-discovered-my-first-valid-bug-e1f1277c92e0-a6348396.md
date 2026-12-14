# How I discovered my first valid Bug

- **Source URL:** https://medium.com/@hayersam4/how-i-discovered-my-first-valid-bug-e1f1277c92e0?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260502000904/https://medium.com/@hayersam4/how-i-discovered-my-first-valid-bug-e1f1277c92e0
- **Fetched:** 2026-12-14
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/13446 (id 13446)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How I discovered my first valid Bug

This was the first bug I discovered in a employee managment web application. After discovering the bug, I responsibly reported it to the oraganization and it was validated. The full methodology I have discussed below, ignore any writing issues, as this is my first write-up I will try to improve in future write-ups.

During initial phase of studying the web application, I noticed that while registering a new account on the web application, it sent a verification email, to the email address that contained an OTP, which was used to verify the email address. After entering the OTP for verification, I analyzed both responses, one in which I entered the correct OTP and the other in which I entered any random OTP, I discovered that response of both requests was very similar. When I interchange the wrong OTP response with the correct response, I discovered that it successfully verified the email without checking the OTP from the server side. The verification mechanisms relied on client side verification rather than on server side, which is a common and critical security issues. This vulnerbility allowed the attacker to register and verify any user’s email address without verifying it, which can result an

After further testing the application I also discovered that phone number verification and 2FA setup mechanism were also vulnerable to the same client side validation issues.

I reported the issue to their self-hosted vulnerability disclosure program and the bugs were validated.
