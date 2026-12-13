# Bug Bounty Hunting — Complete Guide (Part-110)

- **Source URL:** https://medium.com/@rafid19/bug-bounty-hunting-complete-guide-part-110-1cb2a3f076ae?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250502104049/https://medium.com/@rafid19/bug-bounty-hunting-complete-guide-part-110-1cb2a3f076ae
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8910 (id 8910)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# Bug Bounty Hunting — Complete Guide (Part-110)

# Understanding the HTTP Refresh Header

The HTTP Refresh response header instructs the browser to either refresh the current page or redirect to a different URL after a specified time interval. It’s functionally equivalent to using the \<meta http-equiv=”refresh” content=”…”> tag in HTML.

**How it Works:**

When a server sends a Refresh header, the browser waits for the specified time (in seconds) after the page has fully loaded (after the load event) and then either refreshes the page or redirects to the provided URL.

**Syntax:**

HTTP

Refresh: \<time>

Refresh: \<time>, url=\<url>

Refresh: \<time>; url=\<url>

**Directives:**

- **\<time>:** A non-negative integer specifying the time in seconds before the refresh or redirect. Fractional seconds are ignored.
- **\<url> (Optional):** The URL to redirect to. It can be quoted or unquoted. The url= prefix is case-insensitive and optional (though the semicolon is often used as a separator when the prefix is omitted).

**Examples:**

**Refreshing the page after 5 seconds:**
