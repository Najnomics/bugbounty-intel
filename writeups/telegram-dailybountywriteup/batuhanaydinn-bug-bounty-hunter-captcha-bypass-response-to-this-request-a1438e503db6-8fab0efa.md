# Bug Bounty Hunter — Captcha Bypass #Response-to-this-Request

- **Source URL:** https://medium.com/@batuhanaydinn/bug-bounty-hunter-captcha-bypass-response-to-this-request-a1438e503db6?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251126142740/https://medium.com/@batuhanaydinn/bug-bounty-hunter-captcha-bypass-response-to-this-request-a1438e503db6
- **Fetched:** 2026-12-18
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/4037 (id 4037)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Bug Bounty Hunter — Captcha Bypass #Response-to-this-Request

Hello folks, I’m back again after a long hiatus. I visited bug bounty masters in the deep valleys of India, I learned many subtleties of bug bounty from kung-fu masters in China for part of this long time. I’m back again to learn the techniques of the far east in a more reckless and more serene way and to explain them in my medium articles. If you don’t want to miss any of these techniques, don’t forget to follow me on [Medium](/@batuhanaydinn) and subscribe to my [newsletter](/@batuhanaydinn/subscribe) via newspaper if you want to be informed immediately.

I met a guru in India. At the beginning of a long conversation, he offered me Kahwa. As we drank kahwa together, he told me that “the response has no significance and that by changing the value of the response, the transaction can be approved in some cases”. These words of wisdom that penetrated deep into my heart caused me to encounter a security vulnerability recently.

### How It Happened (Let’s Revolt a Little)

I was doing bug bounty on a platform again in the middle of the night. More precisely, I’m now doing bug bounty for fun and learning, since I decided to spend time only to report p1 and p2 vulnerabilities and after hackerone and bugcrowd’s anti-hacker policy, I’m doing bug bounty more and more for fun and learning. Plus, I will share all the vulnerabilities I discover with you here. (don’t forget to follow me 😊)

Then I noticed a small bug in the e-commerce platform where I was doing bug bounty, so I immediately created a new account and started my test with the voice of the guru in my heart and the taste of Kahwa in my mouth.

I created a new account and then sent a password reset link to the account. Of course, as with any modern system, I had to face the Captcha.

Above you see the response value returned by recaptcha. Of course, if I used the same response for the second time, the system would naturally not accept the request I sent. The response value returned is given below.

After sending this valid response, I copied the request value. Then I sent an invalid response like below.

I wanted to edit the request value that will be returned when sending and I naturally pasted the valid request value above instead of the invalid request value.

Boom, the captcha has been bypassed. Verification Code has been sent to the email account and the captcha has been bypassed.

Now let’s listen to the guru’s teachings again and think about why this vulnerability occurs.

### Why did the Security Vulnerability occur?

The captcha generated was working completely correctly. Google actually said that the response value sent was incorrect. However, since the developers did not foresee that the returned status values could be changed and since the returned value was not saved as a unique cookie in the system at the same time (think CSRF), the system trusted the value returned in the body of the incoming request and sent the verification code to the mail address, so we bypassed the captcha.

We have come to the end of an article, if you want to read more and be informed about my future articles, you can subscribe to my email [newsletter](/@batuhanaydinn/subscribe), follow me on medium or follow me on [Twitter](https://twitter.com/telumak) and [LinkedIn](https://www.linkedin.com/in/batuhan-aydinn/). Take care, until the next article and goodbye.
