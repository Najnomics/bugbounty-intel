# How I found Phone OTP bypass by verification token confusion

- **Source URL:** https://medium.com/@ammarharris/how-i-found-phone-otp-bypass-by-verification-token-confusion-23528a72ed07
- **Fetched from:** https://medium.com/feed/@ammarharris
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15001 (id 15001)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Hi Hackers, my name is Ammar Momen known as Ammar Harris, I’m a CS student and building my career on cybersecurity and penetration testing, I have some security contribution on the field and one of the most valuable to me is the vulnerability I found on ProtonVPN, let’s begin the story.

### Story of the bypass…

Like any bug hunter, I picked up a new target on HackerOne and started recon. Almost immediately, I hit a wall: I couldn’t access most of platform functionalities because I didn’t have an account, and creating one required a phone number from the target country. I tried everything fake numbers, my own number nothing worked.

That roadblock became the real target.

I spent about two weeks focused entirely on the OTP verification step. Using a disposable phone number, I pulled apart the JavaScript to understand exactly how the OTP request was built, what the server expected in response, and what happened after a successful verification.

I used Claude to help me map out the API calls involved in this flow, which made it easier to trace the request/response structure. That’s when I spotted something interesting: the OTP verification request included a field called requestToken, and a successful response flipped a flag from false to true.

My first instinct is to manually forcing that flag to true but didn't work. So I kept looking, and found another field in the response: verificationToken.

That raised an obvious question: what if requestToken and verificationToken were meant to be the same value?

I tested it and it worked. The verificationToken was later replayed in the signup request to prove the phone number had been verified. But the backend only checked that the token matched the phone number on record. It never confirmed that the token had actually come from a *successful* verification. The client was trusted to report its own verification state, and that trust was the vulnerability.

This was a good reminder that verification state should never be inferred from a token the client can simply echo back — the server needs to independently confirm that the verification step actually succeeded before accepting it as proof.

I hope this writeup is useful to other researchers working through OTP and identity-verification flows. Happy to connect and discuss on LinkedIn: [Ammar Harris](https://www.linkedin.com/in/ammar-harris/)

#bugbounty #hacking #pentesting #HackerOne
