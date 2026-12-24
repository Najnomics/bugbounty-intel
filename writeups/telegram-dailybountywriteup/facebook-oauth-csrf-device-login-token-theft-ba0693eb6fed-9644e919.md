# Facebook OAuth CSRF

- **Source URL:** https://masimshahzad.medium.com/facebook-oauth-csrf-device-login-token-theft-ba0693eb6fed
- **Fetched from:** https://masimshahzad.medium.com/feed
- **Fetched:** 2026-12-24
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15058 (id 15058)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
### How a missing state parameter in Facebook’s IoT device login flow let an attacker bind a victim’s OAuth code to their own session.

A Facebook OAuth CSRF disclosed in 2016 showed how secondary login flows can bypass protections enforced on main web logins. Researcher Josip Franjković audited Facebook Login for Devices, an OAuth flow built for smart TVs and IoT hardware, and found its mobile callback lacked CSRF protection. Under the right conditions, an attacker could bind a victim’s authorization code to the attacker’s device session and retrieve the victim’s access token.

*Disclosure: This story was written with the assistance of an AI writing program.*

### Vulnerability Profile

- **Vulnerability type:** Cross-Site Request Forgery (CSRF) in OAuth device authorization flow
- **CWE (analytical mapping, not source-reported):** CWE-352 (Cross-Site Request Forgery), CWE-345 (Insufficient Verification of Data Authenticity)
- **CVE / CVSS / Bounty:** Not reported in source

### How the Facebook OAuth CSRF Worked

Facebook Login for Devices splits authentication between a device and a browser. First, the device requests a user\_code and polling hash\_code from the Graph API. Next, the user visits facebook.com/device, enters the user\_code, and completes OAuth so the backend links that user\_code to an authorization code. Finally, the device polls the Graph API with hash\_code to obtain the access\_token.

Franjković noticed that the mobile linking callback at m.facebook.com/device.php accepted userCode and code in the query string with no CSRF token or OAuth state binding the request to the browser session. Worse, every app with "Login from Devices" enabled and "Web OAuth Login" disabled automatically received m.facebook.com/device.php as an allowed redirect\_uri.

An attacker could request their own user\_code and hash\_code, then send a logged-in victim to an OAuth URL whose redirect\_uri pointed to m.facebook.com/device.php with the attacker's user\_code. If the victim had previously approved that app, OAuth redirected silently, binding the victim's code to the attacker's user\_code. Polling the device endpoint then returned the victim's access\_token.

Exploitation required knowing a device-enabled app the victim already approved, or a pre-approved first-party app, which Franjković did not find. He reported the flaw on December 8, 2015. Facebook added a re-confirmation prompt and then implemented OAuth state CSRF protection, completing the fix on February 18, 2016.

### Business Impact

A stolen access token grants whatever scopes the target app holds on the victim’s account, from reading private profile data to acting as the user. Implicit redirect URI allowlisting also widened exposure across device-enabled apps.

### Developer Fixes and Defense-in-Depth

Bind every device-linking callback to a session-scoped state token and require explicit POST confirmation before activating a device code:

import hmac

def verify\_device\_callback(session: dict, state: str, code: str, is\_post: bool) -> bool:

expected = session.pop("oauth\_device\_state", None)

if not expected or not state:

return False

if not hmac.compare\_digest(expected, state):

return False

return is\_post and session.get("pending\_user\_code") == code

Never finalize device authorization via silent GET redirects, avoid auto-whitelisting shared redirect URIs, and keep device codes short-lived and single-use.

### Key Takeaways

1. **Enforce OAuth state everywhere:** Device, mobile, and legacy callbacks need the same CSRF binding as primary web logins.
2. **Require explicit confirmation:** Silent redirects for approved apps turn one click into token delegation.
3. **Audit implicit redirect\_uri defaults:** Auto-registered endpoints create cross-app attack paths.

*Source credit: Original disclosure by Josip Franjković, Stealing Facebook access\_tokens using CSRF in device login flow (July 19, 2016); discovered via Awesome-Bugbounty-Writeups. This article is an original educational and defensive analysis of a historical patched vulnerability.*

Next breakdown: Yahoo root-access SQL injection through a double URL decoding bug. Follow @masimshahzad for daily bug bounty breakdowns.
