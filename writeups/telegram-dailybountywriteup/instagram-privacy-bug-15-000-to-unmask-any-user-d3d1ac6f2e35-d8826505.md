# Instagram Privacy Bug

- **Source URL:** https://masimshahzad.medium.com/instagram-privacy-bug-15-000-to-unmask-any-user-d3d1ac6f2e35
- **Fetched from:** https://masimshahzad.medium.com/feed
- **Fetched:** 2026-12-18
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15052 (id 15052)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
### Pouya Darabi turned an Instagram profile button into a name, email and phone leak, then beat two fixes for three $5,000 bounties

*AI-assisted: drafted with AI help from public sources, then reviewed and edited. This is an analytical case study of a public disclosure, not my own discovery.*

*Cover: AI-generated illustration.*

This Instagram privacy bug started with a profile button and ended with a stranger’s real name, email address or phone number. Pouya Darabi showed that one click on a business profile’s “Book” button could de-anonymize the visitor. Meta fixed it twice, he bypassed it twice, and the three reports earned $5,000 each, $15,000 in total.

***Disclaimer:*** *Educational and defensive use only. Pouya Darabi reported these issues to Facebook’s bug bounty program and published the write-up in September 2026. Endpoints, parameters and redirect details are deliberately left out.*

### Vulnerability Overview

- **Type:** Missing server-side validation leading to personal data disclosure, plus referrer leakage across trusted domains
- **CWE (analytical mapping):** CWE-602 (Client-Side Enforcement of Server-Side Security), CWE-359 (Exposure of Private Personal Information), CWE-598 (Sensitive Query Strings)
- **CVE / CVSS:** Not reported
- **Bounty:** $15,000 (3 x $5,000), per the researcher

### How the Instagram Privacy Bug Worked (high level)

Instagram business accounts can add Action Buttons that link to partner services such as bookings. One option was Facebook’s own appointments integration.

Setting up a button took two steps: one request checked that the chosen URL belonged to the selected app, and a separate request saved the button. The save step never repeated the check. Darabi could store Facebook’s trusted appointment app together with a URL on his own server.

Because the app was Facebook’s, Instagram treated the destination as trusted. Visitors who tapped “Book” skipped Instagram’s link-safety interstitial and landed on his page, with an identifier for their account in the navigation. Fed to a Facebook appointment endpoint, that identifier returned the visitor’s name, email and phone number.

Meta first read it as client-side tampering, until he showed that the save request alone was enough.

**Fix one** hid the appointments option in the interface. The backend still accepted the app ID directly, so the attack returned. That bypass was also rejected at first, then reproduced and accepted.

**Fix two** added real server-side validation: URLs for that app had to sit on Facebook domains. Darabi then chained trusted pieces. A Workplace page on a Facebook subdomain lacked a strict referrer policy, a separate Facebook redirect led to Facebook’s CDN, and he could host his own HTML there. That page read the referrer, recovered the identifier and fed the same disclosure endpoint.

The write-up does not detail the final mitigation; it documents the three awards.

### Business Impact

Pseudonymous accounts protect activists, abuse survivors and journalists. Linking a profile visit to a real phone number or email turns a harmless-looking click into doxxing at scale and a serious privacy-law exposure.

### Fixing the Instagram Privacy Bug Pattern (my own analysis)

**1. Validate on every write.** A check in a “validate” endpoint protects nothing if the “save” endpoint skips it.

**2. Bind trust to the app and destination together,** and never put user identifiers in URLs that leave your origin.

**3. Fix the root, not the menu.** Hiding a UI option leaves the API open.

\# Pseudocode: the save path enforces the same policy as the preview path

TRUSTED\_APPS = {"appointments": {"book.example-platform.com"}}

def save\_action\_button(account, app\_id, url, store, policy):

host = parse\_host(url)

allowed = TRUSTED\_APPS.get(app\_id)

if allowed is not None and host not in allowed:

return error("INVALID\_DESTINATION") # trusted app, untrusted host

if allowed is None and not policy.is\_safe\_external(url):

return error("INVALID\_DESTINATION")

store.save(account.id, app\_id, url, trusted=allowed is not None)

return ok()

def open\_button(viewer, button, handles):

ref = handles.issue(viewer.id, button.app\_id, ttl=120) # opaque, single use, app-bound

return redirect(button.url, post\_body={"ref": ref}, referrer\_policy="no-referrer")

### Key Takeaways

- Validation endpoints are advice; save endpoints are enforcement.
- Each “trusted” domain is only as strict as its weakest redirect or referrer policy.
- Retest every fix. Two of these three bounties came from bypasses.

### Credit & Sources

Research by **Pouya Darabi**. Primary source: [How I De-Anonymized Instagram Users Through Facebook Services](https://www.darabi.me/2026/09/how-i-de-anonymized-instagram-users.html), September 2026. Facts come from that source; analysis and code are original.

Next breakdown: the GitHub Actions bug that broke builds with a fake commit. Follow @masimshahzad for daily bug bounty breakdowns.
