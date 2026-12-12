# How I (Accidentally) Poisoned a Cache with Just the Host Header

- **Source URL:** https://aryanstha.medium.com/how-i-accidentally-poisoned-a-cache-with-just-the-host-header-11ab55cc73fd?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251126140235/https://aryanstha.medium.com/how-i-accidentally-poisoned-a-cache-with-just-the-host-header-11ab55cc73fd
- **Fetched:** 2026-12-12
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10907 (id 10907)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How I (Accidentally) Poisoned a Cache with Just the Host Header

## Introduction

So, I was casually poking around Inzpire’s web app (as one does when you’ve had too much coffee and not enough sleep), and I stumbled upon a neat little trick: Web Cache Poisoning via the Host header.

Yes, that one boring header nobody pays attention to until it makes the cache your worst enemy.

Spoiler: my report got marked as a **duplicate** (classic bug bounty heartbreak), but hey, the bug was real, the impact was juicy, and the journey was fun. So let’s talk about it.

## How I Got Suspicious

Whenever I test apps, I like to mess with headers to see who trusts me too much. The `Host` header is particularly sneaky because if the server reflects it back into responses *and then* caches it… well, congratulations, you just became an unwilling content distributor for an attacker.

So, naturally, I decided to feed it some garbage.

**The Fun Part**

1. **Tossing Garbage Into the Host Header**

Here’s the request & response:

Nothing fancy, I just threw a random port onto the Host header, and the server basically replied, *‘Nice one, I’ll roll with it’* by happily reflecting my injected host/port back into the asset URLs.

2\. **Checking If the Cache Fell For It**

I then sent a normal request with the correct `Host` header… and guess what?

Yep. The poisoned response was still there. The cache had swallowed my malicious header and decided to serve it lovingly to every other user.

## Why This Bug is a Big Deal

Imagine if an attacker replaced those URLs with their own malicious JS:

- **XSS at scale:** Everyone loads the attacker’s script.
- **Redirects/phishing:** Users get silently shipped off to attacker-controlled sites.
- **Broken assets:** CSS/JS don’t load, and boom: instant denial of service.

One malicious request & hundreds (or thousands) of poisoned reposes.

## **How To Stop This Nonsense**

- Only accept the real Host domain, throw everything else in the trash.
- Ensure that your CDN or reverse proxy does not cache responses based on untrusted or unexpected headers to prevent cache poisoning.
- Avoid caching responses that include user-controlled data to prevent unintended exposure or manipulation.
- Implement a strict Content Security Policy (CSP).

## **References**

- [https://portswigger.net/web-security/web-cache-poisoning](https://portswigger.net/web-security/web-cache-poisoning)
- [https://capec.mitre.org/data/definitions/141.html](https://capec.mitre.org/data/definitions/141.html)

## Conclusion

Day after tomorrow,

I opened my inbox and saw the dreaded email: **“Your report has been closed as a duplicate.”** (ouch )

But honestly? I wasn’t even mad. Lesson learned**, Never underestimate headers.** The `Host` header may look boring, but if the server and cache treat it like gospel, you’re basically holding a megaphone that broadcasts to every user.

So yeah play with headers.

Sometimes all it takes is adding `:64092` to ruin someone’s day.
