# Bug Bounty Hunting — Complete Guide (Part-109)

- **Source URL:** https://medium.com/@rafid19/bug-bounty-hunting-complete-guide-part-109-1840bb5bf3e0?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250502174412/https://medium.com/@rafid19/bug-bounty-hunting-complete-guide-part-109-1840bb5bf3e0
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8905 (id 8905)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# Bug Bounty Hunting — Complete Guide (Part-109)

# Understanding the HTTP Referer Header

The HTTP Referer request header contains the address of the web page that linked to the currently requested resource. It essentially tells the server where the user came from. Note the misspelling — it should be “referrer,” but the incorrect spelling is part of the HTTP standard.

**How it Works:**

When a user clicks a link on a web page, or when a page requests a resource (like an image or script) from another domain, the browser automatically includes the Referer header in the request. This header contains the URL of the referring page.

**Syntax:**

HTTP

Referer: \<url>

**Directive:**

- **\<url>:** The absolute or partial URL of the referring page. It can include the origin (scheme, hostname, port), path, and query string. However, it *does not* include URL fragments (e.g., #section) or username/password information for security reasons.

**What Information is Included?**

The specific information included in the Referer header (origin, path, query string) is governed by the *referrer policy* set by the referring page using the Referrer-Policy header. Different referrer policies offer varying levels of…
