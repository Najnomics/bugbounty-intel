# Google Monorail XS-Search

- **Source URL:** https://masimshahzad.medium.com/google-monorail-xs-search-9-400-timing-side-channel-cb4d308e6509
- **Fetched from:** https://masimshahzad.medium.com/feed
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15053 (id 15053)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
### How Luan Herrera chained a CSV export CSRF and column inflation to leak private Chromium bug paths via browser timing.

Google Monorail XS-Search bugs prove that cross-origin timing leaks can expose private security data without breaking the Same-Origin Policy. In November 2018, researcher Luan Herrera disclosed three side-channel flaws in Monorail, the issue tracker behind Chromium, V8, PDFium, and Project Zero, earning $3,133.70 each for more than $9,400 total.

*Disclosure: This story was written with the assistance of an AI writing program.*

### Vulnerability Profile

- **Vulnerability type:** Cross-Site Search (XS-Search) timing side-channel chained with export CSRF and response-size inflation
- **CWE (analytical mapping, not source-reported):** CWE-208 (Observable Timing Discrepancy), CWE-352 (Cross-Site Request Forgery)
- **CVE:** CVE-2018–10099, CVE-2018–19334, CVE-2018–19335
- **CVSS / Severity:** Not reported
- **Bounty:** $3,133.70 × 3 (over $9,400 total)

### How the Google Monorail XS-Search Worked

Monorail exposed a CSV export endpoint that accepted complex issue-search queries over authenticated GET requests without CSRF tokens. Because browsers attach session cookies on cross-site requests, an external page could trigger searches scoped to restricted security issues on behalf of a signed-in Google engineer.

One extra quirk turned that search into a reliable oracle: Monorail allowed callers to repeat column names in the colspec parameter. Repeating a verbose column many times inflated the CSV payload whenever at least one issue matched, while non-matching queries stayed tiny.

Because Chromium’s directory tree is public and Monorail tokenized path segments, an attacker page could run a binary search using OR queries over top-level folders, then narrow down subfolder by subfolder to recover exact vulnerable source file paths and line references. To read the size difference without reading the response body, the page stored the opaque response via the browser Cache API and timed repeated cache writes against a known empty baseline, filtering out network jitter.

### Business Impact

Leaking even a file path from an embargoed Chromium or Project Zero ticket hands an adversary a map straight to an unpatched zero-day. Instead of auditing millions of lines of C++, an attacker can diff or inspect a single file before a fix ships to billions of browser users.

### Developer Fixes and Defense-in-Depth

Google patched the chain by enforcing CSRF protection on CSV exports, deduplicating requested columns, and capping grid and groupby expansion. Defensively, authenticated search and export endpoints should reject cross-site navigations using Sec-Fetch-Site and SameSite cookies, require anti-CSRF tokens, and bound response amplification:

```
ALLOWED_COLUMNS = {"id", "status", "summary", "owner"}
MAX_COLUMNS = 8
def sanitize_export_request(headers, query_columns):
    fetch_site = headers.get("Sec-Fetch-Site", "")
    if fetch_site not in ("same-origin", "same-site", "none"):
        raise PermissionError("Cross-site export blocked")
    unique = []
    for col in query_columns:
        key = col.strip().lower()
        if key in ALLOWED_COLUMNS and key not in unique:
            unique.append(key)
    if not unique or len(unique) > MAX_COLUMNS:
        raise ValueError("Invalid column specification")
    return unique
```
Also set Cross-Origin-Resource-Policy: same-origin on private endpoints so cross-origin pages cannot cache or measure opaque responses.

### Key Takeaways

1. **Deduplicate and cap projection parameters:** Any endpoint that lets callers repeat fields or expand groupings creates a response-size amplifier for XS-Leaks.
2. **Treat GET exports as sensitive state reads:** Authenticated search and CSV endpoints need SameSite cookies, Sec-Fetch-Site checks, and CORP: same-origin.
3. **Timing leaks bypass body isolation:** Even when the Same-Origin Policy hides content, response size differences can leak private metadata bit by bit.

*Source credit: Original disclosure by Luan Herrera (@lbherrera\_), XS-Searching Google’s bug tracker to find out vulnerable source code (Nov 19, 2018); discovered via Awesome-Bugbounty-Writeups. This article is an original educational and defensive analysis of a historical patched vulnerability.*

Next breakdown: Airbnb SSRF via a chained LivePerson open redirect. Follow @masimshahzad for daily bug bounty breakdowns.
