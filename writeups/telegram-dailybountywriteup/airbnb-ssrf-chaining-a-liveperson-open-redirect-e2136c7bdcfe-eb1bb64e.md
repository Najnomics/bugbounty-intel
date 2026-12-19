# Airbnb SSRF

- **Source URL:** https://masimshahzad.medium.com/airbnb-ssrf-chaining-a-liveperson-open-redirect-e2136c7bdcfe
- **Fetched from:** https://masimshahzad.medium.com/feed
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15053 (id 15053)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
### How JavaScript recon uncovered an Airbnb chat proxy that followed a third-party open redirect into full-URL SSRF.

An Airbnb SSRF disclosure from 2017 shows why trusting a third-party vendor’s HTTP responses can quietly collapse your server-side network boundary. Using automated JavaScript recon, researchers Ben Sadeghipour and Brett Buerhaus uncovered an undocumented chat proxy on Airbnb and chained it with a LivePerson open redirect to achieve full-URL Server-Side Request Forgery.

*Disclosure: This story was written with the assistance of an AI writing program.*

### Vulnerability Profile

- **Vulnerability type:** Server-Side Request Forgery (SSRF) via third-party open redirect and upstream path traversal
- **CWE (analytical mapping, not source-reported):** CWE-918 (Server-Side Request Forgery), CWE-601 (URL Redirection to Untrusted Site), CWE-22 (Path Traversal)
- **CVE:** Not reported
- **CVSS / Severity:** Not reported
- **Bounty:** Not reported

### How the Airbnb SSRF Redirect Chain Worked

While scraping Airbnb’s client-side JavaScript bundles for hidden relative paths, the researchers spotted an unlinked /chat endpoint on the support site. Probing malformed paths returned an upstream JSON error revealing that Airbnb’s server was proxying user-supplied path segments and query parameters directly to LivePerson’s REST API.

Two server-side assumptions turned this vendor integration into full-URL SSRF. First, Airbnb’s proxy concatenated raw user path input into the outbound LivePerson request, and encoded backslashes (%5C) allowed path traversal out of the intended /api/ prefix into other LivePerson endpoints. Second, Airbnb’s HTTP client automatically followed HTTP redirects returned by the upstream host.

Because LivePerson’s visitorWantsToChat action accepted an unvalidated onlineURL redirect parameter, sending a crafted request through Airbnb’s /chat proxy made LivePerson reply with a redirect to any arbitrary URL—and Airbnb’s server dutifully followed it. Airbnb patched the proxy within 30 minutes of the February 16, 2017 report, and LivePerson patched the open redirect shortly after public disclosure.

### Business Impact

Full-URL SSRF from a production web tier can reach internal microservices, admin panels, and cloud metadata endpoints that are unreachable from the public internet. Even when the initial host is a hardcoded SaaS vendor, following redirects turns a narrow integration into an open internal pivot.

### Developer Fixes and Defense-in-Depth

Never let an internal proxy forward raw user paths or follow redirects blindly. Allowlist explicit API routes, reject traversal sequences, and disable automatic redirects — or re-validate every redirect hop against an allowlist and private-IP blocklist:

from urllib.parse import urlparse

import ipaddress, socket

ALLOWED\_HOSTS = {"api.vendor.example"}

ALLOWED\_ROUTES = {"/availability", "/events", "/request"}

def safe\_vendor\_url(route, redirect\_target=None):

if route not in ALLOWED\_ROUTES:

raise ValueError("Route not allowlisted")

target = redirect\_target or f"https://api.vendor.example/api/v1{route}"

parsed = urlparse(target)

if parsed.scheme != "https" or parsed.hostname not in ALLOWED\_HOSTS:

raise PermissionError("Blocked host or scheme")

for info in socket.getaddrinfo(parsed.hostname, 443):

ip = ipaddress.ip\_address(info\[4\]\[0\])

if ip.is\_private or ip.is\_loopback or ip.is\_link\_local:

raise PermissionError("Blocked internal IP")

return target

Configure the HTTP client with allow\_redirects=False by default on every server-to-server proxy.

### Key Takeaways

1. **Disable redirects on outbound proxies:** A hardcoded vendor domain is not safe if your HTTP client follows 30x redirects to untrusted destinations.
2. **Map routes explicitly instead of concatenating paths:** Allowlisting fixed action names kills both ../ and encoded backslash traversal.
3. **Audit retired JavaScript bundles:** Unused endpoints left in frontend code often bypass modern API gateways and security reviews.

*Source credit: Original disclosure by Ben Sadeghipour and Brett Buerhaus, Airbnb — Chaining Third-Party Open Redirect into Server-Side Request Forgery (SSRF) via LivePerson Chat (Mar 9, 2017); discovered via Awesome-Bugbounty-Writeups. This article is an original educational and defensive analysis of a historical patched vulnerability.*

Next breakdown: Mozilla AWS zero-day RCE in WebPageTest via header spoofing and a ZIP cleanup race. Follow @masimshahzad for daily bug bounty breakdowns.
