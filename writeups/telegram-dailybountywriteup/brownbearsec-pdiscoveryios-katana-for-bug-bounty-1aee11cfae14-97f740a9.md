# @pdiscoveryio’s Katana for Bug Bounty.

- **Source URL:** https://medium.com/@BrownBearSec/pdiscoveryios-katana-for-bug-bounty-1aee11cfae14?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240105162820/https://medium.com/@BrownBearSec/pdiscoveryios-katana-for-bug-bounty-1aee11cfae14
- **Fetched:** 2026-12-17
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/4547 (id 4547)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# [@pdiscoveryio](http://twitter.com/pdiscoveryio)’s Katana for Bug Bounty.

--

Katana is an incredibly built go-lang based web crawler which is a great stand alone reconnaissance tool, and also works perfectly in combined with the rest of project discovery’s tool suite. In this blog, I hope to talk about how to use Katana in the reconnaissance phase in bug bounty, and hopefully explore some of the lesser used functionality it is capable of.

There are two key things to think about when using Katana.

**Firstly**, why are you using the tool in the first place? Recon, and Katana, can only be useful to you, if you know what you’re trying to get from it. Running the default `katana -u`  will get you loads of information — but [http://domain.com/](http://domain.com/`)*what are you going to do with these results*? If you can’t answer that question, you need to rethink your approach. Are you looking for parameters you can fuzz? are you looking for JavaScript files you can analyse? are you looking for new subdomains/assets/attack surface? are you just trying to get a sense of the target, what’s normal, and what’s not? Have an idea what you want from the tool before using it. You will get significantly better results.

And **secondly**, *why are you/are you not using some of the functionality*? Many modern tools are incredibly easy to use out of the box, which is great, but also it means many people fall into the trap of not exploring all of the small functionality they may offer which increases the rewards from your crawling. Next I’m going to go through some flags which are over looked, and explain why they need more consideration for effective use.

## Functionality

Some people spend their entire day fuzzing endpoints to try to find vulnerabilities, and for that those people need more endpoints, more APIs to hit, more GET and POST parameters to send payloads to. If this is your goal here are some things to consider:

- `-iqp, -ignore-query-params` Sounds counter intuitive since we want to find parameters, however this flag means we save significant time not crawling redundant pages. For example, I have spent hours crawling static pages with a URL parameter similar to `?page=content-item1.html`, `?page=content-item2.html`, and so on. Enabling this flag would mean the crawler spends more time finding new pages with new functionality on it instead.
