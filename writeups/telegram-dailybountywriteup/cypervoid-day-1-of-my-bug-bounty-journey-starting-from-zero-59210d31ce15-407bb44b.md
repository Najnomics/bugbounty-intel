# Day 1 of My Bug Bounty Journey — Starting from Zero

- **Source URL:** https://medium.com/@cypervoid/day-1-of-my-bug-bounty-journey-starting-from-zero-59210d31ce15?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905094159/https://medium.com/@cypervoid/day-1-of-my-bug-bounty-journey-starting-from-zero-59210d31ce15
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10223 (id 10223)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# ***Day 1 of My Bug Bounty Journey — Starting from Zero***

### Why I’m Starting:

I’ve decided to start my bug bounty journey — not because I know a lot, but because I want to learn **the right way**, from the beginning.

This blog will be my daily log: what I learn, struggle with, and figure out.

Even if no one reads it, I’ll keep writing — because that’s how I grow.

### What I Learned Today — Day 1

✅ **What bug bounty is**

I understood that bug bounty is all about finding security flaws in real websites and reporting them responsibly. It’s not just hacking — it’s ethical hacking.

✅ **How websites work**

I studied how HTTP requests and responses work. I explored:

- **HTTP methods** (GET, POST, PUT, DELETE)
- **Headers** (like Cookie and Authorization)
- **Login behavior** through status codes like `200 OK`, `302 Found`

✅ **Tools used**

- Chrome DevTools (Network tab)
- Mozilla HTTP guide
- YouTube for basic HTTP tutorial

✅ **Hacker mindset**

Don’t chase tools. First understand **how the app behaves**, then use tools as helpers. I practiced this today by analyzing how login pages respond to correct and incorrect inputs.

### One Concept I Found Interesting

*IDOR (Insecure Direct Object Reference)*

This is a vulnerability where a website exposes sensitive data by trusting user input blindly. For example, changing a URL from *profile?id=101 to profile?id=102 might show another user’s info — which is not supposed to happen.*


### Reflection

Today was exciting — I didn’t run any tools, but I learned the fundamentals that many hackers skip.

I want to keep this momentum going, even if progress feels slow.

Tomorrow, I’ll dive deeper into IDOR with hands-on labs.

“If anyone’s reading, feel free to drop suggestions — I’m still new to this journey.

Thank you for reading!”
