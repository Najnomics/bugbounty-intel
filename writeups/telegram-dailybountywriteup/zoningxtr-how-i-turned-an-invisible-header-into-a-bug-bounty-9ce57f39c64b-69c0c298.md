# How I Turned an “Invisible” Header into a $$$ Bug Bounty!

- **Source URL:** https://medium.com/@zoningxtr/how-i-turned-an-invisible-header-into-a-bug-bounty-9ce57f39c64b?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905083103/https://medium.com/@zoningxtr/how-i-turned-an-invisible-header-into-a-bug-bounty-9ce57f39c64b
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10528 (id 10528)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 🚀 How I Turned an “Invisible” Header into a $$$ Bug Bounty! 💰💻

By

*Sometimes, the best vulnerabilities are hidden in plain sight — or rather… hidden in HTTP headers! 📡 This is the story of how I discovered a* 

***Cache Poisoning Attack***

*using the*

***X-Original-URL***
*header, exploited it, and bagged a sweet*

***bug bounty reward***

*🏆💸.*

D*isclaimer: This content is for educational purposes only. The author is not responsible for any use or misuse of the information provided. You are solely responsible for your actions. Always act ethically and ensure you have proper authorization.*

## 🕵️ Step 1 — Recon: Sniffing for Hidden Headers

While testing a target website in a Bug Bounty program, I intercepted requests via **Burp Suite** 🔍.

Most requests looked normal — nothing suspicious — but then I noticed something odd… the backend sometimes responded **differently** when I added a special header:

`X-Original-URL: /test`
💡 *Pro tip:* `X-Original-URL` is often used by reverse proxies (like IIS or certain load balancers) to rewrite or override the requested path **before** it hits the backend server.

## 🧪 Step 2 — Testing the Behavior

I tried sending:

```
GET / HTTP/1.1
Host: target.com
X-Original-URL: /admin
```
🔥 **Boom!** The response suddenly showed a **403 Forbidden** admin page — meaning the backend *was* parsing `X-Original-URL` instead of the actual path in the request line.

This meant the cache could be tricked into **storing** the wrong content.

## 🌀 Step 3 — Poisoning the Cache

The site used a CDN for speed ⚡. CDN caches responses based on the URL path… but here’s the problem:

- The cache key didn’t include the `X-Original-URL` header 🤦♂️
- This means if I could store malicious content in cache, **all users** would get it

I sent:

```
GET / HTTP/1.1
Host: target.com
X-Original-URL: /evilpage
```
…and got a **cached** HTML error page back.

When I reloaded **without** the header — `/` — I still saw the same **error page**.

🎯 Cache Poisoning successful!

## 1️⃣ Understanding the Target Setup

The target website was sitting behind **a CDN or reverse proxy** (like Cloudflare, Akamai, Fastly, or a custom Varnish setup).

This setup had **two important behaviors**:

1. **CDN caching based on the URL path only** 🗂

- For example: `/home` and `/about` are treated as different cache entries.
- The cache key looked something like:
- (No consideration of certain headers)

1. **Backend trusting** **X-Original-URL**
 **for routing** 🔄

- If `X-Original-URL` is present, the backend **ignores** the request path in the HTTP request line and instead uses the header’s value to decide what content to return.

## 2️⃣ How This Caused Poisoning

Here’s what happened step-by-step:

### a) First Request — Poisoning the Cache

```
GET / HTTP/1.1
Host: target.com
X-Original-URL: /evilpage
```
- **CDN viewpoint:**
“Ah, this is a request for`/` — I’ll forward it to the origin and cache the result for `/`.”
(It ignores`X-Original-URL` in deciding the cache key)
- **Origin server viewpoint:**
“Oh! They sent`X-Original-URL: /evilpage`. I’ll serve the `/evilpage` content.”
(Maybe`/evilpage` doesn’t exist → returns an error, or attacker-controlled content)
- **Result:**
The CDN stores this**error/malicious page** under the cache key `/`.

### b) Second Request — Victim Fetches Page

```
GET / HTTP/1.1
Host: target.com
```
- **CDN viewpoint:**
“I already have`/` cached from earlier — I’ll just serve it!”
(The poisoned content is delivered to all users requesting`/`)
- Victim sees the **malicious/error content** instead of the legitimate homepage.

## 3️⃣ Why the Caching Happened

The caching happened because:

1. **Cache Key Mismatch:**
The caching layer**did not include the** **X-Original-URL**
 **header** in its cache key calculation.
2. **Different Interpretation:**

- The **cache layer** thought the request was `/` (normal homepage)
- The **backend** thought the request was `/evilpage` (due to `X-Original-URL` override)

**Result:**

The CDN cached content for `/` that **wasn’t actually the homepage** — enabling **cache poisoning**.

## 🕷 Step 4 — Potential Impact

With this bug, an attacker could:

- Serve **phishing pages** to legitimate visitors 🎭
- Inject **fake login forms** for credential harvesting 🔑
- Deliver **malicious scripts** (XSS via cached content) 💣

It was a serious **high-severity vulnerability** 🚨.

## 🏆 Step 5 — Reporting & Reward

I documented:

- HTTP requests/responses
- The caching behavior
- Potential exploitation scenarios

I sent my report to the program with a **clear Proof of Concept (PoC)**.

A week later… **Cha-ching!** 💵 — I received a **$2,000 bounty** for finding and responsibly disclosing the bug! 🎉

## 🛡 Mitigation 🛡

To fix this issue, the dev team:

- Disabled parsing of **X-Original-URL**
- Updated the CDN cache key to **include all request headers** affecting the response
- Added WAF rules to block suspicious `X-Original-URL` usage

## 🔑 Lessons Learned

- Always check for **non-standard headers** (like `X-Original-URL`, `X-Forwarded-Host`, etc.)
- Test how these headers affect backend routing and caching
- Cache Poisoning is sneaky… but when found, it can mean $$$ in bug bounties 💎

**💬 Moral of the Story:**

That “invisible” header you’re ignoring? It might just be your **next big bounty**! 🏹💰
