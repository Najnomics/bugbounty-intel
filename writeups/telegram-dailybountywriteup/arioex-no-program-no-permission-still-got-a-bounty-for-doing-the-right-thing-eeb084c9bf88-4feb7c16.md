# No Program, No Permission — Still Got a Bounty for Doing the Right Thing

- **Source URL:** https://medium.com/@Arioex/no-program-no-permission-still-got-a-bounty-for-doing-the-right-thing-eeb084c9bf88?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250409112852/https://medium.com/@Arioex/no-program-no-permission-still-got-a-bounty-for-doing-the-right-thing-eeb084c9bf88
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9304 (id 9304)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# No Program, No Permission — Still Got a Bounty for Doing the Right Thing

**Hey guys,**

Hope all is well with you. It’s been a while since my last write-up — sorry for the silence! I’ve been caught up with some other things, but I’m excited to finally share this one with you.

**To preface, the vulnerability I found was actually pretty simple — no fancy tools, just pure manual work and focused, narrow recon. What makes this story worth telling isn’t the complexity of the bug, but the impact it had and the mindset behind finding it. It came down to really understanding the application and thinking just a little outside the box.**

## **Every Journey Starts Somewhere:**

I’ve always admired the way [**Sam Curry**](https://samcurry.net) approaches hacking — especially how he dives deep into targets, even when there’s no bounty or clear permission. His blogs inspired me to try the same: to pick an interesting target, understand how it works, and see if I could find something impactful — not for recognition or reward, but for the experience, the challenge, and the chance to do some good in the process.

## Choosing the Target:

I chose to look at a popular app with over 10 million active users. While I can’t give details, the app’s size and how it interacts with its users caught my attention. What made my vulnerability impactful was that it involved sending SMS messages to users when they had to take certain actions for security or other important reasons. With so many users, even a small issue could cause big problems.

## The Hunt Begins:

The target had both a web application and a mobile app, but I always start with the web application. My approach was inspired by **Zseano’s** [**methodology**](https://www.bugbountyhunter.com/methodology/zseanos-methodology.pdf), where I manually check every part of the app. As I explored the web app, I took detailed notes and used XMind to map out the app’s structure.

During my exploration, I kept asking myself questions like: What happens if we can send an SMS from the web application to users? And where in the app would be the most effective place to do that? I focused on understanding how different actions within the web app triggered processes, and I looked for opportunities where this kind of functionality could be exploited.

However, after spending a week diving deep into the web app, I found nothing. It was frustrating. Despite my effort, it felt like I was hitting dead ends. But I knew I couldn’t stop there.

## Where Things Got Interesting:

After a week of frustration with the web app, I decided to switch gears and try the **mobile app**. The first thing I did was create an account, which was a simple process — just enter your email, phone number, and other details, and then you’ll receive an OTP for verification.

To my surprise, when the OTP arrived on my phone, the message contained a 14-bit encoded character. This was used for the auto-fill process, which automatically fills in the OTP for the user, making the verification quicker and easier. It was an unexpected detail, and I quickly realized that **in the web application process, we didn’t have auto-fill!**

Curious about this process, I quickly searched online and learned that auto-fill is often implemented using hidden parameters. This was key, as it suggested the app was relying on something behind the scenes to make the process seamless for users.

Then, I remembered a note I’d made earlier during my web app recon. When attempting to cancel a news subscription, you had to enter an OTP sent to your email. On that request, I noticed a strange parameter called **OTP\_reader.** At the time, it seemed like a dead end, but now it felt like a potential clue. I thought, What if we could add this parameter to our OTP request and manipulate it?

```
POST /api/v1/account/phone/request HTTP/1.1
Host: example.com
Content-Type: application/json
User-Agent: Mozilla/5.0 (Windows NT 10.0; Win64; x64) AppleWebKit/537.36 (KHTML, like Gecko) Chrome/91.0.4472.124 Safari/537.36
{
  "email": "user@example.com",
  "phone": "1234567890",
  "OTP_reader": "test123"
}
```
I quickly added **OTP\_reader** with the value “test123”, and to my utter disbelief, the exact value “test123” appeared in my OTP message. I couldn’t believe it — Whatttttttttt?! It was like the app had just handed me the key to manipulate its process.


**The OTP\_reader parameter was responsible for handling the auto-fill functionality in the web application. By setting a custom value for this parameter in our request, we were able to control the content displayed in the SMS message sent to the user.**

## The Potential Fallout:

With control over the message content, I could send anything on behalf of the company — from phishing attacks and malware to fake alerts or malicious content. This could not only compromise user security but also severely tarnish the company’s reputation, causing irreparable damage to trust and brand integrity.

## Reporting the Vulnerability:

Realizing the severity of the issue, I immediately reported it to the company through their support channels. I provided a clear description of how I discovered the vulnerability, including steps to reproduce it and its potential impact. Despite the lack of a formal disclosure program, I ensured the report was professional and hoped the company would act swiftly to address the issue.

## Timeline:

- 02/27/2024 — Discovered vulnerability in OTP process.
- 02/28/2024 — Reported vulnerability to the company via support channels, detailing the steps to reproduce and potential impact.
- 03/02/2024 — Received acknowledgment from the company regarding the report.
- 03/03/2024 — The company fixed the vulnerability, securing the OTP process.
- 03/04/2024 — Confirmed the fix was successful and vulnerability was no longer reproducible.
- 05/04/2024 — Received a letter of recognition and bounty $$$$ for reporting the vulnerability.

## Reflection on the Experience:

They could have chosen not to pay a bounty, but they recognized and valued the work of ethical hackers. This experience was incredibly rewarding, underscoring the importance of ethical hacking in improving security. It also highlighted how companies that support this practice not only strengthen their own security but also contribute to a safer online ecosystem.

## Acknowledgments:

Thanks to [**Sam Curry**](https://x.com/samwcyo) for sharing his knowledge and experience — his blog posts continue to inspire.

Thanks to [**zseano**](https://x.com/zseano) for the methodology that shaped how I approach web apps manually.

Thanks to [**Yashar Shahinzadeh**](https://x.com/yshahinzadeh) for the practical tips and mindset he shares that helped me think deeper and smarter during the hunt.

**And thank you all for reading!**
