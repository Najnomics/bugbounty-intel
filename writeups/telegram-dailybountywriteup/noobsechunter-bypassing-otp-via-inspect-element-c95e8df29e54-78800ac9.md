# Bypassing OTP via Inspect Element

- **Source URL:** https://medium.com/@noobsechunter/bypassing-otp-via-inspect-element-c95e8df29e54?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250217050620/https://medium.com/@noobsechunter/bypassing-otp-via-inspect-element-c95e8df29e54?source=rss------bug_bounty-5
- **Fetched:** 2026-12-15
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8803 (id 8803)
- **Method:** trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Whoami

I’m an intermediate-level bug hunter. I enjoy exploring websites, finding security loopholes, and learning more about ethical hacking. I like testing different security tricks and breaking things in a good way. My curiosity provokes me to explore loopholes and bugs within the security networks and nothing feels better than outsmarting a system — well, maybe a good snack! 😆💻

It all began when I visited my college’s third-party training website, which offers courses on logical reasoning, verbal skills, and other training materials. Initially, I registered on the platform, logged in, and explored the available courses. However, after a while, I found the content a bit monotonous and decided to log out.

Feeling a bit bored, I wanted to explore something different — something more fun. Out of curiosity, I decided to check if the OTP mechanism on the website had any vulnerabilities. I entered a different phone number during the login process, and when the OTP input page appeared, I opened the Inspect Element tool in my browser.

While inspecting the page elements, I searched for the term **OTP** and, to my surprise, found the OTP displayed within the response or hidden in the code itself. This meant that the OTP verification mechanism was not secure, and instead of being validated server-side, it was being exposed in the front-end code.

Using the OTP I found in the **Inspect Element**, I was able to complete the verification process successfully without actually receiving an OTP on the entered number. This confirmed a critical security flaw in the website’s authentication process

This was an eye-opening moment that highlighted the importance of **proper OTP handling and security practices**. Websites should never expose sensitive authentication codes in the front-end, and OTPs should always be validated securely on the server side.

I hope you found this insight valuable. Perhaps you were already aware of this vulnerability, but I wanted to share my experience professionally. Thank you for reading!
