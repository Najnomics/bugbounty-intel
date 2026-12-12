# “The $10,800 Typo

- **Source URL:** https://infosecwriteups.com/the-10-800-typo-how-a-single-dot-broke-twitters-authentication-f485e6dc0f04?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251016063152/https://infosecwriteups.com/the-10-800-typo-how-a-single-dot-broke-twitters-authentication-f485e6dc0f04
- **Fetched:** 2026-12-12
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11279 (id 11279)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# “The $10,800 Typo: How a Single Dot Broke Twitter’s Authentication”

While researching web authentication vulnerabilities, I came across a fascinating case study that demonstrates how a tiny implementation flaw can compromise an entire authentication system. This wasn’t a complex cryptographic break — it was a simple regex mistake in Twitter’s “Sign in with Digits” feature that allowed complete account takeover.

### The Vulnerability: When a Dot Becomes a Wildcard

The issue was in Twitter’s Digits SDK, specifically in how it validated message origins between the authentication service and client websites. The vulnerable code looked like this:

```
onReceiveMessage: function(t) {
    this.config && -1 !== this.config.get("sdk_host").search(t.origin) && this.resolve(t.data)
}
```
At first glance, it seems like it’s checking if the message origin matches `https://www.digits.com`. But there's a critical flaw in how JavaScript's `String.prototype.search()` works.

The Devil in the Details:

- `search()` converts its parameter to a regular expression
- In regex, dots (.) match any single character
- So `"https://www.digits.com".search("www.d.gits.co")` actually returns a match position…
