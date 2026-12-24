# Bypass of Username Policy

- **Source URL:** https://medium.com/@mrcix/bypass-of-username-policy-breaking-the-rules-with-a-simple-trick-fcf7ce97925c?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20241117080553/https://medium.com/@mrcix/bypass-of-username-policy-breaking-the-rules-with-a-simple-trick-fcf7ce97925c
- **Fetched:** 2026-12-24
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/7885 (id 7885)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
link of my personal gitbook : https://mrci0x1.gitbook.io/home

# Story:

Late one evening, I decided to dive into some bug hunting for a quick session. I noticed the application had strict username rules during registration—special characters like `@@` or `...` or numeric-only usernames like `123` were not allowed. Also, I can't change my username after signing up. It seemed solid.

# Process:

I registered normally and went to my profile settings. However, the option to change my username was disabled.

I didn’t stop there. I decided to change my bio and intercepted the request using Burp Suite.

While reviewing the request, I spotted that I could add a parameter that doesn’t exist that allowed me to modify my username.

After I added the parameter, I sent the request again, and it just worked!!

My profile was updated successfully.

**ME:** Sending the bug. 

**Triage Team:** Waiting for duplicate me.
