# Web Cache

- **Source URL:** https://medium.com/@eddinesaad122/web-cache-6065a266ae95?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250515161227/https://medium.com/@eddinesaad122/web-cache-6065a266ae95?source=rss------bug_bounty-5
- **Fetched:** 2026-12-15
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9626 (id 9626)
- **Method:** trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Web Cache

2 min read2 days ago

# Web Cache: An Overview

A web cache is a technology that stores copies of web resources (like HTML pages, images, files) to reduce bandwidth usage, server load, and perceived lag when accessing content.

# Types of Web Caches

1. **Browser Cache**: Stores resources locally on a user’s device

- First visit: Downloads from server
- Subsequent visits: Loads from local cache if still valid

**2. Proxy Cache**: Intermediate cache (often at ISP or corporate network level)

- Serves multiple users
- Example: Squid, Varnish

**3. CDN Cache**: Content Delivery Network edge servers

- Distributes cached content geographically closer to users
- Examples: Cloudflare, Akamai, Fastly

# How Web Caching Works

- When a request is made, the cache checks if it has a fresh copy
- If available and valid, serves the cached version
- If not, fetches from origin server, stores a copy, and serves it

# Cache Control Mechanisms

HTTP headers control caching behavior:

- `Cache-Control`: max-age, no-cache, no-store, etc.
- `Expires`: Absolute expiration time
- `ETag`: Validation token
- `Last-Modified`: Timestamp for validation

# Benefits of Web Caching

- Faster page loads for users
- Reduced bandwidth costs
- Lower server load
- Improved availability during traffic spikes

# Potential Issues

- Stale content if not properly invalidated
- Privacy concerns with sensitive data
- Cache poisoning attacks if improperly configured
