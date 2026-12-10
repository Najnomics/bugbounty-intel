# Unicode Normalization

- **Source URL:** https://medium.com/@psaibtech/unicode-normalization-the-bug-most-developers-still-dont-see-8d3458974e4f
- **Fetched from:** https://medium.com/feed/@psaibtech
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15043 (id 15043)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Most authentication systems treat usernames and emails like simple text.

They shouldn’t.

Hidden inside Unicode is a class of problems that doesn’t look like a vulnerability at first. No special characters that scream “injection.” No obvious payload. Just a single letter that behaves differently depending on how the system normalizes it.

That letter is the Turkish dotless **ı**.

On the surface it looks almost identical to a normal “i”. But when systems apply Unicode normalization inconsistently — during signup, login, password reset, or email handling — this tiny difference can create colliding accounts, bypass filters, and in some cases lead to full Account Takeover.

This isn’t a theoretical edge case.

It’s a real class of bugs that has appeared in production systems, and many developers still don’t test for it properly.

In my latest write-up on HackLogs, I break down exactly how this happens:

- Why the dotless “i” is dangerous
- How Unicode normalization creates account collisions
- Where authentication flows commonly fail
- And what actually needs to be checked

If you work on authentication, identity, or bug bounty, this is one of those issues that looks too small… until it isn’t.

You can read the full breakdown here:

→ [The Dotless i That Stole Accounts — Unicode Normalization ATO Explained](https://hacklogs.com/the-dotless-i-that-stole-accounts-unicode-normalization-ato-explained/)

Sometimes the most dangerous bugs don’t look dangerous at all.

They just look like a letter.

[Unicode Normalization: The Bug Most Developers Still Don’t See](https://blog.cubed.run/unicode-normalization-the-bug-most-developers-still-dont-see-8d3458974e4f) was originally published in [Cubed](https://blog.cubed.run) on Medium, where people are continuing the conversation by highlighting and responding to this story.
