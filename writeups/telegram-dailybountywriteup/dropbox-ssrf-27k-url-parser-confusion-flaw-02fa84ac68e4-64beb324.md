# Dropbox SSRF

- **Source URL:** https://masimshahzad.medium.com/dropbox-ssrf-27k-url-parser-confusion-flaw-02fa84ac68e4
- **Fetched from:** https://masimshahzad.medium.com/feed
- **Fetched:** 2026-12-25
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15059 (id 15059)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
### How two URL parsers that disagreed about a backslash let a branded-sharing logo fetch read internal Dropbox endpoints.

A Dropbox SSRF worth $27,000 came down to one character. On February 19, 2021, HackerOne user Kumar Saurabh reported a critical server-side request forgery in Dropbox’s branded sharing feature. The endpoint checked that an image URL pointed at an approved Dropbox host, then fetched it. The check and the fetch used different URL parsers, and a crafted URL made each parser see a different host. Dropbox declared an internal security incident and fixed it in about eight hours.

*Disclosure: This story was written with the assistance of an AI writing program.*

### Vulnerability Profile

- **Vulnerability type:** Server-side request forgery (SSRF) caused by inconsistent URL parsing between validation and fetch
- **CWE (analytical mapping, not source-reported):** CWE-918 (Server-Side Request Forgery), CWE-436 (Interpretation Conflict)
- **CVE / CVSS:** Not reported in source
- **Bounty:** $27,000 (stated by Dropbox)

### How the Dropbox SSRF Worked

Branded sharing lets Dropbox teams and Pro users put a logo and background on shared links and share emails. When an admin saves branding, the client sends an img\_url, and the server fetches that image with curl. The URL was supposed to point only at dl-web.dropbox.com, and the code checked its authority.

The weakness was in how that authority was read. Dropbox’s in-house URI library parsed the URL with a modified RFC 3986 regular expression and supplied the value that was checked. A separate helper built the curl request and parsed the same string with Python's urllib.parse. With a backslash placed before the @ sign, the first parser treated the approved Dropbox host as the authority and passed the check. The second treated the text after the backslash as the real host. The fetch therefore went wherever that second half pointed, including internal production endpoints.

The response was not discarded. The fetched data was saved as the team logo or background and could be read back from the corresponding team URL, turning a blind fetch into a readable SSRF. Dropbox noted most internal services speak gRPC with built-in authentication, limiting what plain GET requests could reach, yet it still valued the bug at $27,000. Dropbox reported no evidence of exploitation and no user data at risk. Its analysis followed on September 20, 2022.

### Business Impact

A readable SSRF lets an outsider borrow the server’s network position. Even when internal services authenticate callers, any plain HTTP listener, debug endpoint, or metadata service becomes reachable, and stored responses give attackers an easy way to read results.

### Developer Fixes and Defense-in-Depth

Parse once, with the same parser the HTTP client uses, then rebuild the request URL from trusted parts instead of forwarding user input:

from urllib.parse import urlsplit, urlunsplit

TRUSTED\_HOST = "images.example-cdn.com"

def safe\_fetch\_url(raw: str) -> str:

if any(c in raw for c in "\\@ \t\r\n") or any(ord(c) \< 0x20 for c in raw):

raise ValueError("Ambiguous or unsafe characters in URL")

u = urlsplit(raw)

if u.scheme != "https" or u.hostname != TRUSTED\_HOST:

raise ValueError("URL is not on the trusted image host")

if u.port not in (None, 443):

raise ValueError("Unexpected port")

return urlunsplit(("https", TRUSTED\_HOST, u.path or "/", u.query, ""))

Dropbox’s preferred fix followed the same idea: build the URL from the intended domain plus the caller’s path and query. Beyond the patch, Dropbox routed egress through an Envoy proxy with an HTTP RBAC filter, rebuilt libcurl without non-HTTP protocols, and launched Auth Everywhere to require authenticated connections between production services.

### Key Takeaways

1. **Two parsers are one bug waiting to happen:** If validation and fetching disagree on URL syntax, attackers only need an input both read differently.
2. **Rebuild, don’t just validate:** Constructing the outbound URL from a fixed host removes the ambiguity entirely.
3. **Enforce egress centrally:** A proxy that blocks private address ranges protects every language and library, including third-party code.

*Source credit: Primary disclosure by Dropbox engineering (Po-Ning Tseng), Defending against SSRF attacks (with help from our bug bounty program) (Sep 20, 2022), crediting researcher Kumar Saurabh. This case is not listed in Awesome-Bugbounty-Writeups; it was found through independent web search. This article is an original educational and defensive analysis of a historical patched vulnerability.*

Next breakdown: PlayStation Now RCE through a local WebSocket server. Follow @masimshahzad for daily bug bounty breakdowns.
