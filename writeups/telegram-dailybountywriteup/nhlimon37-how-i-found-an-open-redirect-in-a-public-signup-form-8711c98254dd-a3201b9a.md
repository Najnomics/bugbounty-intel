# How I Found an Open Redirect in a Public Signup Form

- **Source URL:** https://medium.com/@nhlimon37/how-i-found-an-open-redirect-in-a-public-signup-form-8711c98254dd
- **Fetched from:** https://medium.com/feed/@nhlimon37
- **Fetched:** 2026-12-12
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/15046 (id 15046)
- **Method:** medium-rss-content readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
*An unauthenticated redirect vulnerability that could send users from a trusted domain to arbitrary external websites.*

### Introduction

While testing a public-facing signup form during a bug bounty engagement, I noticed something interesting about how the application handled successful submissions.

Like many signup forms, it redirected users to a confirmation destination after they submitted their information. Nothing unusual at first.

But I wanted to know one thing: **Who actually controls that destination?**

I started checking whether the redirect URL was taken from the form’s original configuration or whether the application trusted whatever the client submitted.

It turned out to be the latter.

The application accepted an externally controlled redirect destination without properly validating it. As a result, an unauthenticated user could manipulate the post-submission redirect and send visitors from a legitimate company-owned domain to an arbitrary external website.

### Vulnerability Overview

The issue affected a publicly accessible signup workflow.

The application accepted a destination URL during form submission and used it in the subsequent redirect response.

The application did not validate that the destination belonged to an approved domain or matched the form’s stored configuration.

I also discovered a related issue in a secondary confirmation page, where an externally supplied URL was displayed as the destination of a branded navigation link.

**Vulnerability:** Open Redirect

**Severity:** Low

**CVSS:** 4.3

**CWE:** CWE-601 — URL Redirection to Untrusted Site

**Authentication Required:** No

### Steps to Reproduce

**1. Obtain a valid signup-form token**

Visit a publicly available signup form and inspect its embed HTML to identify the form token.

No authentication or account access is required.

**2. Submit a crafted POST request**

Send the following request using your own email address and a valid public form token:

POST /code/lbform HTTP/1.1

Host: \<redact>

Content-Type: application/x-www-form-urlencoded

successurl=https://example.com/redirect-test&errorurl=https://\<redact>/Code/Error&token=VALID\_FORM\_TOKEN&doubleoptin=1&fldEmail=YOUR\_OWN\_EMAIL&fldfirstname=Test&fldlastname=User

**3. Observe the response**

The application responds with an HTTP 302 redirect:

HTTP/1.1 302 Found

Location: https://example.com/redirect-test

Instead of using the redirect destination configured for the form, the application uses the URL supplied in the request.

**4. Test alternative redirect formats**

I also verified that the application accepted alternative destination formats.

Protocol-relative URL:

successurl=//example.com/test

External domain resembling a trusted subdomain:

successurl=https://ui.\<redact>.evil.example/test

Both resulted in redirects to the supplied external destinations.

**5. Test the secondary affected endpoint**

The same validation issue was present in a separate confirmation page.

Send an unauthenticated GET request:

GET /Code/ThankYouOptin?url=https://evil.example/test HTTP/1.1

Host: \<redact>

The response contains the attacker-controlled URL inside the branded navigation link:

\<a href="https://evil.example/test">Back to main site\</a>

This confirms that the page also trusts an externally supplied destination when generating its navigation link.

**6. Perform a negative-control test**

Repeat the primary request with an invalid form token.

The application returns an error page without performing the external redirect.

This confirms that the observed behavior depends on a valid signup-form token rather than an unconditional redirect.

### Impact

Although this issue did not directly expose customer information or provide account takeover, it created an opportunity to abuse the reputation of a legitimate domain.

For example, an attacker could distribute a link associated with a trusted company-owned domain and use the redirect behavior to send unsuspecting visitors to a phishing website.

Potential consequences include:

- Phishing campaigns using trusted-domain links.
- Redirection to malicious landing pages.
- Brand impersonation and social engineering.
- Abuse of customer trust in legitimate company infrastructure.

The primary issue required no authentication, session, or API credentials. A publicly accessible signup form was sufficient.

### Root Cause

The root cause was trusting a client-supplied redirect destination without enforcing appropriate server-side validation.

The application should have used the redirect destination stored in the server-side form configuration instead of accepting arbitrary destinations from the request.

The secondary page also needed proper validation before incorporating externally supplied URLs into its navigation links.

### Recommended Remediation

- Use server-side form configuration to determine post-submission destinations.
- Implement exact-host allowlisting if external redirects are genuinely required.
- Reject protocol-relative URLs and unexpected URL formats.
- Apply consistent validation across all pages that accept or display destination URLs.

### Responsible Disclosure

I reported the issue through the company’s bug bounty program with technical evidence, reproduction details, impact analysis, and remediation recommendations.

The company reviewed the report and awarded a **$100 bounty**.

More importantly, they confirmed that the vulnerability had been fixed.

I also received permission to publish a high-level description of the research. Detailed proof-of-concept code and information that could make attacks against customers easier remain restricted for 30 days, until January 9, 2027.

### Final Thoughts

This was a relatively simple vulnerability, but it was a good reminder that small implementation details deserve attention during security testing.

A redirect might look like an ordinary part of a signup workflow. However, when the destination is controlled by an untrusted client, that functionality can become a tool for phishing and social engineering.

Sometimes, the interesting findings aren’t hidden behind complicated authentication mechanisms or sophisticated exploit chains. They are sitting inside everyday features that nobody thought to question.

**Reported. Rewarded. Fixed.**
