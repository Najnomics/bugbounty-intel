# Bug Bounty Hunting — Complete Guide (Part-125)

- **Source URL:** https://medium.com/@rafid19/bug-bounty-hunting-complete-guide-part-125-e1adee54884d?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250330111812/https://medium.com/@rafid19/bug-bounty-hunting-complete-guide-part-125-e1adee54884d
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9194 (id 9194)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# Bug Bounty Hunting — Complete Guide (Part-125)

13 min read1 day ago

**Content Security Policy (CSP) Directives**

CSP is a security standard that allows website administrators to control the resources a user’s browser is allowed to load for a given page. This helps prevent various attacks, including cross-site scripting (XSS).

**Types of Directives:**

- **Fetch Directives:**
- These control the sources from which different types of resources (scripts, images, fonts, etc.) can be loaded.
- Examples: script-src, img-src, font-src, connect-src.
- Key concepts:
- default-src: A fallback for other fetch directives.
- Fallbacks: Some directives act as fallbacks for more specific ones.
- ‘none’: Blocks all resources of a specific type.
- Source expressions: Define valid sources for resources.
- nonce: Random values to allow specific inline scripts/styles.
- hash: Hashes of inline scripts/styles to allow them.
- ‘unsafe-inline’, ‘unsafe-eval’: Keywords to allow inline scripts/styles and dynamic code evaluation (use with extreme caution).
- ‘strict-dynamic’: Extends trust to dynamically loaded scripts.
- **Document Directives:**
- These govern the properties of the document or worker environment.
- Examples: base-uri, sandbox.
- **Navigation Directives:**
- These control where users can navigate or submit forms.
- Examples: form-action, frame-ancestors.
- **Reporting Directives:**
- These control where CSP violation reports are sent.
- report-to: the modern way to define the reporting endpoint.
- report-uri: Deprecated reporting method.
- **Other Directives:**
- require-trusted-types-for, trusted-types: for protection against DOM based XSS.
- upgrade-insecure-requests: upgrades http requests to https.
- **Deprecated Directives:**
- block-all-mixed-content: Prevents loading HTTP assets on HTTPS pages.
