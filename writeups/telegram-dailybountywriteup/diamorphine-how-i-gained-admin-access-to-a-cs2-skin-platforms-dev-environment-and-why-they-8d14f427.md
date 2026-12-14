# How I Gained Admin Access to a CS2 Skin Platform’s Dev Environment (and Why They Refused to Pay)

- **Source URL:** https://medium.com/@diamorphine/how-i-gained-admin-access-to-a-cs2-skin-platforms-dev-environment-and-why-they-refused-to-pay-320bf64639d0?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20260508094034/https://medium.com/@diamorphine/how-i-gained-admin-access-to-a-cs2-skin-platforms-dev-environment-and-why-they-refused-to-pay-320bf64639d0
- **Fetched:** 2026-12-14
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/13505 (id 13505)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How I Gained Admin Access to a CS2 Skin Platform’s Dev Environment (and Why They Refused to Pay)

*A responsible disclosure timeline that ended with a fix — but no bounty.*

## Introduction

I am an independent security researcher. While scanning internet-facing assets, I discovered a publicly exposed server belonging to [**Upgrader.pro**](https://Upgrader.pro), a popular platform for CS2 skin upgrades and gambling. The server turned out to be a **development environment** — unprotected, unmonitored, and loaded with critical misconfigurations that gave me full administrative access to internal tooling.

I responsibly disclosed everything. They fixed the issues within less than 4 hours. Then they began playing games, pretending not to understand which vulnerability I was referring to, and eventually went silent when it came to paying a bounty.

This is the full timeline.

## Technical Findings

### **Publicly Exposed Dev Server**

I discovered the host `80.253.249.185` through an internet-wide device search engine (Censys). It turned out to be a dev environment of [Upgrader.pro](https://Upgrader.pro). The frontend was identical to production.

**Auto-Login via Hardcoded Debug Token (CWE-489)**

When the page loaded, a token (`local-dev-token`) was automatically written to `localStorage`. It was then inserted into the `Authorization: Bearer` header for all API requests. The server accepted it. Anyone could log in.

**Access to /api/users/me**

A request to the profile API with this token returned `200 OK` along with account data (most likely a test user). This confirmed the token’s validity.

**Dev Control Panel**

After authentication, I gained access to a web-based dev panel (path: /dev). Importantly, this panel was **not connected to live drops on production** — it operated within an isolated test environment. However, it fully exposed the logic and functionality of administrative tools, including management of test drop events, unlimited in-game currency for testing, and other developer-only features. I could see exactly how administrators control the platform.

### **No WAF on the Dev Server**

The dev server had **no Web Application Firewall** whatsoever. This meant any attack vector normally filtered by the production WAF (Cloudflare) — SQL injection, command injection, path traversal, etc. — could be attempted directly against this host without restrictions.

## Disclosure Timeline (May 4–7, 2026)

- **May 4** — Discovered the exposed dev server. Sent a detailed report with a video PoC demonstrating the auto-login and API access.
- **In about 4 hours** — The company closed access to the server (403 Forbidden). They then asked for my platform ID.
- **May 6** — I provided the requested ID. I also informed them about the additional findings (missing WAF, open ports) and expressed readiness to share full details once a bounty was agreed upon.
- **May 6–7** — Support suddenly started acting confused. They said they had asked for my ID just to register me in the support system.
- **May 7** — I sent a final notice to their collaboration email (`marketing@upgrader.pro`) demanding a concrete bounty offer or a clear rejection within 48 hours.
- **May 8 (today)** — No response. The deadline has passed.

They fixed a critical vulnerability I reported. Then they pretended not to understand what I wanted.

## Lessons & Takeaways

- **Never expose dev servers to the internet.** Even if isolated from production, they leak internal logic and provide a playground for attackers.
- **Exposing admin tooling logic is a security risk.** Knowing how the admin panel works can be the first step toward compromising the real platform.
- **Companies must value researchers.** If you fix a bug, you acknowledge its value. Refusing to pay after that is not only unprofessional — it tells every security researcher that your platform isn’t worth engaging with.

### **Another Origin Server with Subdomain Access**

**Open Ports Leading to Subdomains**

On a separate origin server belonging to the same company, I discovered open ports that directly exposed subdomains without any WAF protection. Unlike the dev server (which had no WAF itself), these ports were specifically linked to subdomains — meaning an attacker could bypass the main WAF entirely and target production-related services directly through unprotected ports. I did not exploit these subdomains, but I documented the configuration and saved the details for a later disclosure.

## Final Thoughts

I still hope [Upgrader.pro](https://Upgrader.pro) will reach out and settle this properly. I am open to dialogue. But my trust is gone.

If they continue to ignore me, I will proceed with a full responsible disclosure after the standard 60-day window, sharing additional technical details that I have withheld so far — **including the origin server with open ports leading to unprotected subdomains**. I remain open to dialogue and would prefer to resolve this privately, but the company’s silence leaves me no other choice.

This case illustrates why independent researchers are essential — and why some companies still don’t get it.

### Contacts:

**x.com:** *@diamorphine1337*
