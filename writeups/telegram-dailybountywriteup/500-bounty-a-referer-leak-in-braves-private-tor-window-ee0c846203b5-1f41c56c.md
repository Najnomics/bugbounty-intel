# $500 Bounty

- **Source URL:** https://infosecwriteups.com/500-bounty-a-referer-leak-in-braves-private-tor-window-ee0c846203b5?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250517153358/https://infosecwriteups.com/500-bounty-a-referer-leak-in-braves-private-tor-window-ee0c846203b5
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9660 (id 9660)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# $500 Bounty: A Referer Leak in Brave’s Private Tor Window

## When Anonymity Isn’t Anonymous: $500 Bounty for Revealing a Brave Referer Exposure

Brave Browser has built its reputation around privacy. But what happens when its most private browsing feature Private Window with Tor ends up leaking sensitive referrer data? Security researcher kkarfalcon explored this very concern and uncovered a subtle yet impactful information disclosure vulnerability.

## The Feature in Focus: Brave’s Private Tor Window

Brave’s integration with the Tor network allows users to browse more anonymously. When using this mode, Brave is expected to follow strict privacy policies including not sending referer headers when navigating from one site to another. This is especially important in Tor contexts where onion URLs can reveal a user’s intent or identity.

## The Vulnerability: Information Disclosure via Referer Leak

The issue lies in how the Referer header is handled when users browse through the Private Window with Tor. While users expect that Brave would strip or omit the referer when redirecting, it fails to do so in some scenarios.

**Actual Behavior: When navigating from a Tor window**…
