# Open Redirect Bug Bounty

- **Source URL:** https://medium.com/@ryuzakiryuga31/open-redirect-bug-bounty-9680759035ba?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20230129153222/https://medium.com/@ryuzakiryuga31/open-redirect-bug-bounty-9680759035ba
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/1550 (id 1550)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Open Redirect Bug Bounty

What is an open Redirect?

# What is an open redirect?

An open redirect vulnerability occurs when an application allows a user to control a redirect or forward to another URL. If the app does not validate untrusted user input, an attacker could supply a URL that redirects an unsuspecting victim from a legitimate domain to an attacker’s phishing site.

Attackers exploit open redirects to add credibility to their phishing attacks. Most users see the legitimate, trusted domain, but do not notice the redirection to the phishing site.

Although this vulnerability doesn’t always directly impact the legitimate application, the company’s reputation can be negatively impacted. In addition, open redirects may not seem like a high impact on the organization itself, it’s important to avoid damaging the trust users have in the business. It’s worth noting, an open redirect in your own site may very well be used against your own employees!

# How did you find the vulnerability?

First, after doing the usual checking of services, ports and their links I used a tool “ًwaybackurls” and searched for “url=”

```
waybackurls Target.com Grep | "url="
```
The link was [https://Target.com/url=api.target.com](https://Target.com/url=api.target.com)

The strange thing is that when you put the link after deleting their link, the conversion is not done permanently, but when you modify the link to that link Target.com/http://attacker.com

Go to the attacker’s page

# impact :=

Access Control


The user may be redirected to an untrusted page that contains malware which may then compromise the user’s machine. This will expose the user to extensive risk and the user’s interaction with the web server may also be compromised if the malware conducts keylogging or other attacks that steal credentials, personally identifiable information (PII), or other important data

Access Control

Confidentiality

Other


The user may be subjected to phishing attacks by being redirected to an untrusted page. The phishing attack may point to an attacker controlled web page that appears to be a trusted web site. The phishers may then steal the user’s credentials and then use these credentials to access the legitimate web site
