# From Boredom to Bug

- **Source URL:** https://medium.com/@ramshath1999/from-boredom-to-bug-how-one-backslash-broke-the-entire-site-8317d6007a16?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250918135746/https://medium.com/@ramshath1999/from-boredom-to-bug-how-one-backslash-broke-the-entire-site-8317d6007a16
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10053 (id 10053)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# From Boredom to Bug: How One Backslash Broke the Entire Site

## TL;DR

During a routine penetration test, I discovered a **cache poisoning vulnerability** caused by inconsistent path handling between a CDN and the origin server. A single backslash (`\`) in the request path triggered the CDN to cache a 404 response for a valid asset. The result? All users received broken pages and missing assets. This post walks through the discovery, impact, and how subtle path normalization issues can break the web.

## The Moment of Discovery

We’ve all experienced that moment during a penetration test. You’ve methodically worked through every vulnerability on your checklist — SQLi, XSS, IDOR, misconfigurations — and everything appears secure. You’re ready to wrap up the assessment, but there’s that nagging feeling: *“What if there’s something I missed?”*

That’s exactly where I found myself on a recent engagement. The application seemed rock-solid, almost suspiciously so. As boredom began to set in, I remembered something crucial about security testing: sometimes, boredom can be your greatest asset. It pushes you to explore unconventional paths.

## Finding Inspiration in the Unexpected

Instead of concluding the test, I decided to browse through HackerOne’s Hacktivity feed, looking for a spark of inspiration. Amid the usual RCE and SQLi reports, one subtle disclosure caught my attention. It wasn’t flashy or dramatic — just clever.

The report detailed how different systems interpret path separators differently, specifically the backslash (`\`) versus the forward slash (`/`). This inconsistency created a cache poisoning opportunity.

That was all I needed to reignite my curiosity.

## Understanding Cache Poisoning Vulnerability Through Real-World Discovery

I returned to the target application with fresh eyes and crafted a simple request:

```
GET /assets\js\main.js HTTP/1.1
Host: target-site.com
```
The server responded with a 404 Not Found. Fair enough — perhaps that specific path didn’t exist.

But when I tried the correct version:

```
GET /assets/js/main.js HTTP/1.1
Host: target-site.com
```
To my surprise, this also returned a 404 error.

I was now suspicious. I cleared the cache and requested `/assets/js/main.js` again from a different browser. Still 404. But this was a valid path used by the application previously.

## How CDN Cache Poisoning Affects User Experience

The realization hit me: I had just discovered a classic case of CDN cache poisoning. Here’s what happened:

1. The caching layer (likely a CDN) normalized my malformed request:

`/assets\js\main.js → /assets/js/main.js`
1. It then cached the 404 response under the normalized, correct-looking path.
2. The origin server only understood forward slashes, so when it received my backslash request, it correctly returned a 404.
3. But now, even when legitimate users requested `/assets/js/main.js`, the CDN served them the previously cached 404 response.

The impact of CDN cache poisoning extends to all users of the affected website, not just the attacker. In this case, every visitor would experience a broken website due to missing JavaScript files.

## Exploring Path Normalization Vulnerability in Modern Web Applications

This vulnerability existed because of a fundamental architectural mismatch. The CDN normalized backslashes to forward slashes for caching purposes but failed to consider that the origin server might handle these characters differently.

A path normalization vulnerability exists when different systems interpret path separators inconsistently. In this case:

- The CDN saw `/assets\js\main.js` and `/assets/js/main.js` as equivalent paths
- The origin server treated them as completely different paths
- The CDN cached the response from one path but served it for requests to the other

This subtle difference in path handling created a significant security issue that could easily go unnoticed during standard testing procedures.

## The Technical Impact: When Small Characters Cause Big Problems

The fallout from this simple character substitution was substantial:

- JavaScript files failed to load, breaking core functionality
- CSS assets couldn’t be retrieved, destroying the site’s appearance
- Critical resources became inaccessible, rendering the application unusable
- Users experienced a mysteriously broken interface with no clear error messages

From a technical perspective, this cache poisoning attack demonstrates how architectural decisions about path handling can create security weaknesses. The vulnerability required no complex exploit chain — just knowledge of how different systems process the same input.

## What This Teaches Us About Cache Security

1. **Look beyond the checklist**: The most interesting vulnerabilities often exist outside standard testing methodologies.
2. **Understand the entire request flow**: Security issues frequently arise at the boundaries between components (client → CDN → origin).
3. **Test edge cases in path handling**: Different systems may interpret special characters in URLs differently.
4. **Explore public vulnerability reports**: Other researchers’ findings can inspire new testing approaches.
5. **Trust your instincts**: That feeling that “something’s not right” is often worth investigating.

Preventing CDN cache poisoning requires understanding how your CDN normalizes and processes URLs. Organizations should ensure consistent path handling across all components of their web architecture and implement proper cache validation mechanisms.

## The Power of Subtle Vulnerabilities

Not every security breakthrough comes from discovering a novel vulnerability class. Sometimes, it’s about spotting subtle inconsistencies — how a CDN handles a malformed path differently than the origin server, or how a single character can poison a cache.

Path separator confusion between the CDN and origin server created the perfect conditions for cache poisoning. This type of issue demonstrates why security professionals need to think beyond obvious attack vectors and consider how different components in a system might interpret the same input differently.

The most powerful vulnerabilities often start with the smallest details — in this case, a single, misplaced backslash.

*Have you ever discovered a subtle bug that had a massive impact? What unexpected security issues have you encountered during testing? Share your experiences in the comments below.*
