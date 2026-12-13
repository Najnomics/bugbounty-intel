# Bug Bounty Hunting — Complete Guide (Part-106)

- **Source URL:** https://medium.com/@rafid19/bug-bounty-hunting-complete-guide-part-106-f15dc8fd13f8?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250501130341/https://medium.com/@rafid19/bug-bounty-hunting-complete-guide-part-106-f15dc8fd13f8
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8874 (id 8874)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# Bug Bounty Hunting — Complete Guide (Part-106)

# Understanding the HTTP Permissions-Policy Header

The HTTP Permissions-Policy response header (formerly known as Feature Policy) is an *experimental* mechanism that allows website owners to control the use of various browser features (APIs) within their documents and any embedded \<iframe> elements. It gives fine-grained control over which origins are allowed to access these features.

**How it Works:**

The Permissions-Policy header allows you to define a “policy” that specifies which origins are permitted to use certain browser features. If a feature is not explicitly allowed by the policy, it will be disabled. This enhances security by restricting access to potentially sensitive APIs.

**Syntax:**

HTTP

Permissions-Policy: \<directive>=\<allowlist>

- **\<directive>:** The name of the feature you want to control (e.g., geolocation, camera, microphone). See the list of directives below.
- **\<allowlist>:** A list of origins that are allowed to use the feature. The allowlist can contain:
- \* (wildcard): Allows the feature in the current document and all nested browsing contexts (iframes), regardless of origin.
- () (empty allowlist)…
