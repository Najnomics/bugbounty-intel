# Open Redirect via Unvalidated POST Parameter on a Contact Form Controller

- **Source URL:** https://medium.com/@betigetin/open-redirect-via-unvalidated-post-parameter-on-a-contact-form-controller-dd28a4140df9?source=rss------bug_bounty-5
- **Fetched from:** https://medium.com/feed/@betigetin
- **Fetched:** 2026-12-10
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15030 (id 15030)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
**Rewarded: €€€**

### Background

Open redirects are sometimes dismissed as low severity, but the actual risk depends heavily on context: which endpoint, what access is required, and what other weaknesses are present alongside it. This one was unauthenticated, bypassed CAPTCHA entirely, accepted javascript: URIs without restriction, and sat next to a Content Security Policy that was effectively disabled by a wildcard. That combination puts it firmly in medium severity territory, which the team confirmed.

### The Vulnerable Endpoint

The contact form controller at the target accepted a POST parameter called contactFormularPage, which was used to determine where to redirect the user after form submission. The server reflected this value verbatim into a 302 Location response header with no domain allowlist, no scheme validation, and no check that the destination belonged to the platform's own origin.

What made it worse: the redirect fired on the CAPTCHA failure path, before and independently of any CAPTCHA validation. No token was required to trigger it.

POST /marcapo\_platform/cms/friadent/controller/formcontroller\_kontaktformular.jsp

### Three Variants, All Confirmed

I tested three redirect payloads to map exactly how much the server was validating.

**Variant 1: Absolute HTTPS redirect**

curl -si -X POST 'https://\[redacted\]/formcontroller\_kontaktformular.jsp' \

-H 'Content-Type: application/x-www-form-urlencoded' \

-d 'contactFormularPage=https://evil.attacker.com&salutation=1&firstname=Test\

&lastname=Test&email=test%40test.de&phone=01234&subject=Test&message=Test'

Response: 302 Location: [https://evil.attacker.com](https://evil.attacker.com)

The attacker-supplied URL was reflected verbatim. No validation of any kind.

**Variant 2: Protocol-relative prefix**

-d 'contactFormularPage=//evil.attacker.com&...'

Response: 302 Location: //evil.attacker.com

Browsers resolve // against the current protocol, so this navigates to https://evil.attacker.com. This variant defeats any filter that only checks for an https:// prefix at the start of the value, since // does not start with [https://.](https://.)

**Variant 3: javascript: URI**

-d 'contactFormularPage=javascript%3Aalert%28document.domain%29&...'

Response: 302 Location: javascript:alert(document.domain)

The javascript: URI was accepted and reflected without stripping. This confirmed there was no scheme allowlist at all. Browsers that follow a javascript: Location header execute the URI in the page context, making this directly usable for XSS chaining.

### The CSP Made It Worse

The response headers included a Content Security Policy:

default-src data: blob: \* 'unsafe-inline' 'unsafe-eval'

The wildcard \* in default-src means every host is permitted as a source. That nullifies CSP as a mitigation. Any browser-enforced protection that might have blocked the javascript: redirect execution was absent here.

Additionally, the response included x-frame-options: sameorigin, but the CSP contained frame-src \*. In modern browsers, the more permissive directive wins, meaning the application could be framed from any origin. Combined with the open redirect, this contributed to a viable clickjacking chain.

### Why This Matters Beyond “It Just Redirects”

Open redirects on trusted domains are phishing primitives. The redirect originates from the platform’s own domain, so the victim’s browser history and referrer header show the legitimate domain as the source. A phishing link that starts at a trusted domain and silently redirects to an attacker-controlled page is significantly more convincing than a bare attacker domain in a phishing email.

The CAPTCHA bypass adds another dimension: the redirect requires no human interaction from the attacker’s side and can be triggered programmatically at scale to generate redirect chains.

### Remediation

The correct fix for this class of vulnerability is to remove the redirect destination from client control entirely. Store the post-submission redirect URL server-side and hardcode it. If a dynamic destination is genuinely required, validate the value against a strict allowlist limited to the platform’s own origin, reject all absolute URLs that do not match, reject // prefixed values, and allow only the https: scheme.

The CSP should also be corrected by replacing the wildcard with explicit source allowlists.

### Takeaway

When testing contact forms, it is worth checking what happens to any URL-shaped parameters in the POST body, particularly ones named after pages, paths, or redirect destinations. Developers often wire these up directly to redirect logic without considering that the value comes from the client. The CAPTCHA bypass here was a bonus: the redirect path executed before validation, which is a common pattern when redirect logic and form validation are handled in separate code paths.

The javascript: URI test is always worth including. If a server reflects a redirect destination without scheme filtering, and the CSP is misconfigured or absent, an open redirect becomes an XSS primitive.
