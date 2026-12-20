# Informational Finding #1

- **Source URL:** https://medium.com/@shakthisv90/informational-finding-1-clickjacking-on-non-sensitive-action-fac4e1885202?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905140721/https://medium.com/@shakthisv90/informational-finding-1-clickjacking-on-non-sensitive-action-fac4e1885202
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10502 (id 10502)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Informational Finding #1: Clickjacking on Non-Sensitive Action

## Overview

During a routine web application review I observed that a dashboard page could be embedded in an `<iframe>` because the site did not set anti-clickjacking headers. The page only hosted non-sensitive actions, so this is informational, but hardening is recommended.

**What is Clickjacking?**

Clickjacking is a technique where an attacker tricks a user into clicking on something different from what the user perceives. This is typically done by embedding the target site inside a transparent `<iframe>` layered over deceptive content.

If the page allows this and does not set protective headers, users can be manipulated into performing unintended clicks.

## Demonstration (safe) — simple `<iframe>` example

This is a **benign** example that shows how a page can be embedded. It does **not** include overlay/opacity tricks or social-engineering content.

```
<!DOCTYPE html>
<html>
<head>
<title>Malicious Site</title>
<style>
iframe {
  position: absolute;
  top: 0;
  left: 0;
  width: 800px;
  height: 600px;
  opacity: 0.5; /* or 0 for complete invisibility */
  z-index: 1;
}
button {
  position: absolute;
  top: 50px;
  left: 20px;
  z-index: 2;
}
</style>
</head>
<body>
<h2>Malicious Site</h2>
<p>Hover over the button below to win a prize!</p>
<button>Click me!</button>
<iframe src="https://target.com/" frameborder="0"></iframe>
</body>
</html>
```
Notes:

- Modern browsers respect server headers (see below) and may prevent this iframe from loading if the remote site sets `X-Frame-Options` or `Content-Security-Policy: frame-ancestors`.
- **Do not** use opacity tricks, overlays, or misleading UI elements — those are active attack techniques and unethical/illegal when used against third parties.

## Why this matters (brief)

Even for pages with non-sensitive actions, allowing embedding can:

- Increase the risk of social engineering.
- Make future escalation easier if more sensitive features are added later.
- Create reputational risk if users are tricked on third-party sites.

## Recommended mitigation — set anti-clickjacking headers

Add these headers to responses for pages (or globally) to prevent embedding by unauthorized origins.

```
# deny all framing
add_header X-Frame-Options "DENY";
# or allow same origin only (if you embed within the same site)
# add_header X-Frame-Options "SAMEORIGIN";
# modern CSP approach (preferred): allow framing only from same origin
add_header Content-Security-Policy "frame-ancestors 'self';";
```
## Final takeaway

This finding is **informational**: it doesn’t show active exploitation, but it’s easy to fix and improves security hygiene. Add appropriate headers (CSP `frame-ancestors` or `X-Frame-Options`) and re-scan to confirm the page can no longer be embedded by other origins.
