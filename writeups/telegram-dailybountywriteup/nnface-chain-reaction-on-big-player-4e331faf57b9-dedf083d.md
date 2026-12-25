# Chain Reaction On Big Player

- **Source URL:** https://medium.com/@nnface/chain-reaction-on-big-player-4e331faf57b9?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250519220216/https://medium.com/@nnface/chain-reaction-on-big-player-4e331faf57b9
- **Fetched:** 2026-12-25
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/6836 (id 6836)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Hi! Glad You’re Doing well, today i’m comming to you all with great energy and I am going to describe how i found 4 bugs on one big company (i can’t provide name here, because bug still not fixed, but trust me this ain’t small company)

#1 Subdomain Content Misconfiguration With Exposed API Schema

Subdomain Enumeration, Directory Fuzzing, boooring but my eye was happier when this eye saw this

Ahh… Seems pretty, i entered this subdomain and i saw something better

This is first Juice….

#2 Subdomain Content Misconfiguration Leads Me to 403 Bypass

What Hacker Can do with link with api schema? Ahh to be sure…. But i was not much happier, when i saw, that this api subdomain which that sub navigated me to, does not brings anything new to the game, it displays exactly same info like previous sub did, bating that, the previous directory (https://api.hackme.com/) is ‘403 Forbidden’ directory, and our directory (https://api.hackme.com/users/) is ‘200 OK’ directory so we have got our second shot…

#3 403 Bypass

What Hacker else can do? Brute force user id on this schema :) I was not so suprised that every single one is forbidden, so i hopped in game 7 different bypassers and I have recieved info that it can be bypassed by changing HTTP method “GET” to “OPTIONS”

THATS THIS SH\*T!!! (Nothing new happens but is this a bug? Absolutely Yes!)

#4 SQLI

As if I was sitting on my closet, Big, Nasty One Comes, SQL Injection. Let me explain if You do not understand how SQLI works, when SQLi can be fired the status code is 500 “Internal Server Error”, directory that operates on user’s id is strict connected to the Database so harvest can be harmfull to the company, I immediately, or even faster tried Sqli payload (First single quote)

(Second AND ‘1’ = ‘1’ — )

Ahhhh, Seems pretty, Do not beat me, please, if i provided wrong payload, I am not SQL coder, my two Sql friends, ghauri and sqlmap did not help me, so i had to report that site is just vulnerable :(

Outro:

Mr. Hackerone did not pay me a single dollar so i feel great, that any of these 4 bugs was f\*cking applicable even if i provided why there are and they did not even reagle to respond me, but Nevertheless I hope that i helped you, Guys ❤

Moral:

In this case, small misconfiguration has led me through Api syntax exposing, two 403 bypasses to providing Sqli vulnerability, this all bugs can cause ATO, IDOR, SQLI etc. (yeah i know i did not provided impact), but i serioulsy hope that i helped you with your artifice skills and your great knowledge, if i commited some mistake, feel free to write!

I’ll keep working for my another shot

May God Bless You All, Dear Hackers ❤️

-NnFace :\*
