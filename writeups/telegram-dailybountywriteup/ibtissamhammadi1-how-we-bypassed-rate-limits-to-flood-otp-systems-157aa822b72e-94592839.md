# How We Bypassed Rate Limits To Flood OTP Systems

- **Source URL:** https://medium.com/@ibtissamhammadi1/how-we-bypassed-rate-limits-to-flood-otp-systems-157aa822b72e?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905075059/https://medium.com/@ibtissamhammadi1/how-we-bypassed-rate-limits-to-flood-otp-systems-157aa822b72e?source=rss------bug_bounty-5
- **Fetched:** 2026-12-15
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10628 (id 10628)
- **Method:** trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# How We Bypassed Rate Limits To Flood OTP Systems

## Here’s how

Hiyya! I’m Ibtissam Hammadi, a **Security Researcher** who lives for the thrill of the hunt.

There’s nothing quite like the feeling of uncovering a hidden **logic flaw** that everyone else has missed.

It’s not just about finding bugs; it’s about thinking differently, about connecting dots that aren’t obviously connected. This passion for solving complex puzzles is what drives me every day.

In this write-up, I’ll guide you through one of my favorite discoveries: a critical, **unauthenticated vulnerability** that enabled me to disrupt a core **authentication system** by understanding how the system was designed.

All sensitive information has been anonymized for the purposes of privacy and security.

### Understanding The Target’s Authentication Landscape

The target was a large tech company with a suite of different products. What immediately stood out was their unique account structure: each product required a separate account, even if you used the exact same email address or phone number.

This fragmented architecture was the first clue. In complex systems, security weaknesses often hide in the seams — the places where one service talks to another.
