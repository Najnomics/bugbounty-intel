# How Did I Hack a Website Just by Reading JS Files

- **Source URL:** https://medium.com/@devanshpatel930/how-did-i-hack-a-website-just-by-reading-js-files-6d6a6a90aac1?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251027015757/https://medium.com/@devanshpatel930/how-did-i-hack-a-website-just-by-reading-js-files-6d6a6a90aac1
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11407 (id 11407)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# How Did I Hack a Website Just by Reading JS Files

For privacy reasons I’ll use \[REDACTED\] instead of the app’s real name.

That’s how I found a hardcoded JWT in production. Not glamorous, but efficient.

It began like every ordinary bug hunt: click, scan, repeat. Lots of noise, no signal. I tried the usual checks and nothing gave. Then I got bored and opened the production JavaScript bundle, because static files are where secrets go to hide.

I did not expect to find a token spelled out in plain sight.

`var socketJWT = "eyJhbGciOiJIUzI1NiIsInR5cCI6IkpXVCJ9...";`
Yes. A JWT. In production. In a client-side file. Used for WebSocket auth. Someone had literally dropped the authentication token in a place anyone can read.

*What I actually found*

- A production bundle from \[REDACTED\] contained a variable named `socketJWT`.
- That token is used to authenticate WebSocket connections to the voice/AI socket endpoint.
- The token was expired, exp: 2021–11–12, which saved them from an immediate live breach.
- Still, an expired token proves a design problem: if one expired token slipped in, a valid one could too.
