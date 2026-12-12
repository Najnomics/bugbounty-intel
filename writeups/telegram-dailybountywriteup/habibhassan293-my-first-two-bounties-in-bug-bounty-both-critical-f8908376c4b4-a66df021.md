# My First Two Bounties in Bug Bounty — Both Critical

- **Source URL:** https://medium.com/@habibhassan293/my-first-two-bounties-in-bug-bounty-both-critical-f8908376c4b4?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251126143322/https://medium.com/@habibhassan293/my-first-two-bounties-in-bug-bounty-both-critical-f8908376c4b4
- **Fetched:** 2026-12-12
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11685 (id 11685)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# My First Two Bounties in Bug Bounty — Both Critical

After two months of grinding with absolutely nothing to show for it, I finally caught my first break on self hosted BBP.

I’d been looking around the site for about 2 days, just noticing every request in BURP. That’s when I noticed the ***conversation\_id*** in the chat functionality — the value of this parameter looked like `12142523_70231303`. At first, I honestly thought thats some random numbers for the chat and since its 16 digits i thought its impossible to iterate through.

So as always i created multiple accounts and created multiple chats and noticed that first number never changed `12142523_70231421`,`12142523_70231480` etc so i deducted that the first was my id , hence the second number is the one im messaging.

Out of curiosity (and hope), I tried modifying it. And Alhamdullilah — I could access the chat conversation between the 2 users i instert their ids `first-user-id_sec-user-id.`. I could access any chat in the entire platform with a simple script and the ids were incremental, and My first critical IDOR.

**The Second One Was Pure luck By the grace of Allah** ❤

After that first bug, I kept digging through the site looking for more issues. Found some stuff, but nothing major — just your typical low-hanging fruit. Three days later, they patched the IDOR.

I went back to test it again, even though I knew it was fixed. Honestly just wanted to see it one more time for nostalgia’s sake.

Started testing random stuff — XSS, tried to bypass the fix, whatever. Obviously the chat thing was patched properly. Then as testing, I threw a single quote (`'`) into a parameter and got an SQL error message staring back at me.

Added another quote and the error disappeared.

I have studied SQLI but i wasn’t 100% sure that it’s that, so I pinged my friend who’d been teaching me bug bounty stuff. He took one look and said “yes, thats SQLI , Congrats.”

We spent some time dumping tables as proof of concept and sent in the report. Second critical, just like that.

BTW , after some recon we found the original site, kept testing every single param for SQLI :), found another SQLI , sadly its was dupe

Bounty $$$$
