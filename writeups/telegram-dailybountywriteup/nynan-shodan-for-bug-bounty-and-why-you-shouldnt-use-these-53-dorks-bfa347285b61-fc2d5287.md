# Shodan for Bug Bounty — and Why You Shouldn’t Use these 53 Dorks.

- **Source URL:** https://medium.com/@nynan/shodan-for-bug-bounty-and-why-you-shouldnt-use-these-53-dorks-bfa347285b61?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20230801182133/https://medium.com/@nynan/shodan-for-bug-bounty-and-why-you-shouldnt-use-these-53-dorks-bfa347285b61
- **Fetched:** 2026-12-18
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/2080 (id 2080)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Shodan is a much-loved and widely adopted attack surface management tool. But what **actually** is it? How do we use it **beyond** basic usage? and lastly, **should** you be using it at all? Since this is such a popular tool, *and also an under-taught* tool, I thought it would be useful to aggregate as much useful information as I could find into this one blog; so that’s what I did, I dorked for blogs, tweets, and any source I could to find out about Shodan.

Today We’re going to be talking about:

- What **actually** is it?
- Shodan *basics*
- The **different ways** to use shodan.
- Misc bounty tips.
- 53 Shodan dorks — and the **limitations**

# What actually is it?

Shodan may be sold on Twitter as the hidden secret you need to be successful in bug bounty by entering 3 words into a search bar and magically getting P1s, but at the end of the day, *Shodan is fundamentally a large dataset, and an API to access that dataset* — a **search engine**. Nonetheless, it is still an **incredibly** useful tool, which rewards a hacker for their **skill**, **knowledge** and **patience** as opposed to the failure of the target company — as I hope to prove by the end of this blog.

**Shodan is also not special!** There are lots of alternatives which may provide *more up-to-date* or *different data* compared to shodan. Check out Censys, Zoomeye, Netlas, hunter.how and many more! For example, the recent TSA nofly list leak was found using Zoomeye, as opposed to Shodan ([Source](https://maia.crimew.gay/posts/how-to-hack-an-airline/)). Although this blog is oriented toward bounty hunters, these datasets can be used by a variety of people and for **various causes**, *from attack surface management to threat intelligence.*

# Shodan basics

There’s *no need to reinvent the wheel* so I won’t waste your time explaining every filter shodan has to offer, **especially** since they are well-detailed on the official page ([https://www.shodan.io/search/filters](https://www.shodan.io/search/filters)). However, bug bounty hunters only need to know 4 basic filters by heart.

1. `asn:{ASNnumber}` Large organisations may need lots of IPs, and thus they may own their own “section of the internet”, a collection of IPs, which then get…
