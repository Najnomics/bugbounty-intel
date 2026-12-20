# hackerone 19b7aeaf7c6a

- **Source URL:** https://medium.com/@umeryousuf26/hackerone-19b7aeaf7c6a?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905120009/https://medium.com/@umeryousuf26/hackerone-19b7aeaf7c6a
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10341 (id 10341)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 🚀 𝗣𝗿𝗼𝘂𝗱 𝗠𝗼𝗺𝗲𝗻𝘁: 𝗦𝗲𝗰𝘂𝗿𝗶𝗻𝗴 𝟯𝗿𝗱 𝗣𝗼𝘀𝗶𝘁𝗶𝗼𝗻 𝗼𝗻 HackerOne! 🚀

I’m thrilled to share that I’ve secured the 3rd position in one of HackerOne’s programs! What makes this achievement even more special is that I’ve been competing alongside some of the most influential hackers on the platform. To climb to the top in such a short amount of time has been an incredibly fun and rewarding journey.

For me, hacking isn’t just a job — it’s a passion. I approach it the same way I play video games: with curiosity, creativity, and a love for the challenge. Alhamdulillah, this mindset has helped me turn what could have been a daunting task into an enjoyable adventure.

𝗤𝘂𝗶𝗰𝗸 𝗧𝗶𝗽: 𝗦𝗦𝗢 𝗮𝗻𝗱 𝗦𝘂𝗯𝗱𝗼𝗺𝗮𝗶𝗻 𝗥𝗲𝗰𝗼𝗻

As promised, here’s a quick tip from my recent findings:

1\. While hunting on a public program, I noticed the company allowed employees to log in using SSO (Single Sign-On).

2. I conducted my deep recon methodology and discovered some interesting subdomains.

3. One subdomain stood out: [register.redacted.com](http://register.redacted.com/) (redacted being the company name). Normally, organizations don’t allow employees to register, and their login pages are usually on a path, not a subdomain.

4. I used [Hunter.io](http://hunter.io/) and found out the CTO’s email: [johndoe@redacted.com](mailto:johndoe@redacted.com). I then crafted a new email using Unicode characters: jⓞ[hndoe@redacted.com](mailto:hndoe@redacted.com).

5. I registered an account using the crafted email.

6. Surprisingly, no verification was required, and I was redirected to the CTO’s already-running account.

This exploit was a perfect example of how thinking outside the box can lead to significant findings.

𝗤𝘂𝗶𝗰𝗸 𝗦𝘂𝗴𝗴𝗲𝘀𝘁𝗶𝗼𝗻𝘀:

1. Go Deep and Deeper: Don’t stop at the surface. Dig deeper into every corner of the target.

2. Think Like a Black Hat: Always put yourself in the shoes of an attacker. What would they do? How would they exploit the system?

3. Drink Black Coffee Without Sugar: Because, let’s be honest, hacking requires focus, and nothing beats the sharpness of unsweetened black coffee! ☕

If you’re a fellow hacker, cybersecurity enthusiast, or just curious about the world of bug bounty hunting, let’s connect! I’d love to hear your thoughts and experiences in the comments.
