# From 403 Forbidden to PII Exposure

- **Source URL:** https://medium.com/@arrasgotcha/from-403-forbidden-to-pii-exposure-how-i-escalated-a-low-severity-bug-to-a-high-p2-915a9b814ce6?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250821175851/https://medium.com/@arrasgotcha/from-403-forbidden-to-pii-exposure-how-i-escalated-a-low-severity-bug-to-a-high-p2-915a9b814ce6
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9460 (id 9460)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# From 403 Forbidden to PII Exposure: How I Escalated a Low-Severity Bug to a High P2

Recently, while testing a web application, I stumbled upon an interesting vulnerability that led to a high-severity data exposure. Here’s a breakdown of the full journey, from initial curiosity to reporting a P2-level issue (and teasing an even bigger finding soon!).

# Reconnaissance Phase

Before diving into the specific functionality, I performed some recon steps to understand the application better:

- Mapped the application structure by manually browsing all accessible sections.
- Enabled **Burp Suite** to passively capture traffic while interacting with different features.
- Looked through JavaScript files loaded in the browser to identify potential hidden endpoints.
- Checked Common endpoints and JavaScript comments for any unreferenced paths.
- Noticed interesting areas! a ( **Portal User Guide )**, which hinted at downloadable PDF guide.
- Observed URL patterns and noted any parameters that could be manipulated.

This groundwork helped me identify promising targets and prepare for deeper exploitation.

# Step 1: The Discovery

After logging into the portal, I navigated to the **Portal User Guide** section and clicked on the “View More” option (“portaluser.png”). At this point, I enabled **Burp Suite Proxy Intercept** to…
