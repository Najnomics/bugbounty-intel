# From Curiosity to Shell phpinfo()

- **Source URL:** https://medium.com/@dhirenkumar/from-curiosity-to-shell-phpinfo-fa7a7b7e5d22?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250420195615/https://medium.com/@dhirenkumar/from-curiosity-to-shell-phpinfo-fa7a7b7e5d22
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9405 (id 9405)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

It was 2 a.m., and I was on my third cup of coffee, eyes straining in the glow of my monitor, watching the response from a server I’d poked just a little too gently over the past two hours. I wasn’t even sure what I was looking for anymore - just that itch, that gut feeling every ethical hacker knows. Something didn’t feel right. The login form was too basic, the JavaScript too messy. And then it hit me.

I had been casually exploring a fairly unknown bug bounty program hosted on a private platform. The scope was narrow: a login page, a dashboard, and a few API endpoints. Nothing flashy. But as someone knee-deep in bug bounty hunting, I’ve learned that gold often hides in plain sight. This one wasn’t about fancy zero-days or flashy remote code execution. It was about paying attention.

What caught my eye first wasn’t a vulnerability, it was a behavior. Every failed login attempt returned a slightly different response time. Just a hair longer if the username was correct but the password was wrong. It wasn’t enough for your average user to notice, but enough for a penetration tester , or an insomniac with too much caffeine , to get curious. I wrote a quick Python script to automate login attempts with a fixed password and a list of usernames. Sure enough, the delay grew consistent for valid usernames. I had a username enumeration bug.
