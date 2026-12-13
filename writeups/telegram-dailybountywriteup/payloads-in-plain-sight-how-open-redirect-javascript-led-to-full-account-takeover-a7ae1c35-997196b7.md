# Payloads in Plain Sight

- **Source URL:** https://infosecwriteups.com/payloads-in-plain-sight-how-open-redirect-javascript-led-to-full-account-takeover-a7ae1c359679?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250515050701/https://infosecwriteups.com/payloads-in-plain-sight-how-open-redirect-javascript-led-to-full-account-takeover-a7ae1c359679
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9522 (id 9522)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# 💣 Payloads in Plain Sight: How Open Redirect + JavaScript Led to Full Account Takeover 🔁🎯

Free [Link](https://medium.com/@iski/payloads-in-plain-sight-how-open-redirect-javascript-led-to-full-account-takeover-a7ae1c359679?sk=8441d99cb9b60b99995fa22b8e018b67)🎈

Hey there!😁

You know you’re built differently when, while everyone else is worried about Monday meetings, you’re worried about **missing an Open Redirect in your mass recon**. 😂📜

My life is basically:

**Netflix, Bug Bounties, Missed Texts, and Occasional Jackpot Bugs.** 🎯

If recon was a love language, trust me, I’d be married by now. 💍

Anyway, here’s the wild, *completely accidental* story of how I turned a boring Open Redirect into a full-blown **Account Takeover (ATO)**. 🚀

# 🔍 Phase 1: Mass Recon — Finding That Hidden “Treasure Map” 🗺️

So there I was, doing my usual **subdomain hunting + endpoint fuzzing** ritual:

```
subfinder -d target.com -silent | tee subs.txt
waybackurls target.com | grep -iE 'redirect|next|url|return|continue' | tee params.txt
ffuf -w params.txt -u https://target.com/FUZZ
```
💡 **Tip:** Always hunt for parameters like:

- `?redirect=`
- `?next=`
- `?url=`
- `?continue=`
- `?returnUrl=`
