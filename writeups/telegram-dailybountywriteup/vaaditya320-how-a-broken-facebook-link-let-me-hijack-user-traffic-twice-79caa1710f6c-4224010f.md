# How a Broken Facebook Link Let Me Hijack User Traffic — Twice

- **Source URL:** https://medium.com/@vaaditya320/how-a-broken-facebook-link-let-me-hijack-user-traffic-twice-79caa1710f6c?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250825224826/https://medium.com/@vaaditya320/how-a-broken-facebook-link-let-me-hijack-user-traffic-twice-79caa1710f6c
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10445 (id 10445)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How a Broken Facebook Link Let Me Hijack User Traffic

**TL;DR:** While doing routine recon, I discovered that a regional Facebook link on `redacted.com` pointed to an unclaimed username. I quickly registered it and confirmed that all users visiting that region-specific page were now redirected to my Facebook profile — a classic case of **Broken Link Hijacking**.


# The Setup: Regional Pages & Social Footers

During a broad-scope reconnaissance sweep for a bug bounty program, I noticed the program allowed testing on multiple domains including:

- `redacted.com`
- `example.com`
- and many more…..

The homepage of `redacted.com` had a **"Choose Region"** feature — fairly common for MNC websites. Each region served slightly different versions of the site, including **localized social media links** in the footer.

While checking each version, I landed on the **Turkey** region’s site — and that’s where I found something interesting.

# The Bug: A Typo, A Dead Link, A Handle Up for Grabs

In the Turkish version of the site, the **Facebook footer icon** linked to:

`https://facebook.com/unclaimedHandle`
The username didn’t exist — visiting the link gave a Facebook “Page Not Found” error. That’s when it hit me:

*Could I just register this Facebook username and own the traffic?*


I did.

# Impact: From Broken Link to Controlled Profile

After registering the `unclaimedHandle` on Facebook, anyone visiting the Turkey region page and clicking the Facebook icon was **redirected to my profile**. This included:

- Users
- Press
- Partners
- Potential customers

I repeated this check across other properties in scope and found **the same bug on**:

- `redacted.com` → Turkey region footer
- `support.example.com` → Romania region footer

The risk was clear: if a malicious actor took over the username, they could impersonate the brand, phish users, or post malicious content — all behind what looks like a **legitimate, trusted icon** on an official site.

# Why This Matters

While this isn’t a high-severity RCE or XSS, it’s a **sneaky form of trust abuse**. Users are conditioned to trust social icons on official sites. If a malicious actor hijacks a broken link, it turns a small oversight into a social engineering foothold.

# Bounty

Both reports were submitted and triaged as valid.

- **$275** awarded for `redacted.com`
- **$275** awarded for `support.example.com`

That’s a total of **$550** for two low-severity reports — a solid reminder that **impact beats complexity**.

# Recommendations

- **Monitor and validate social links regularly**, especially for regional versions of the site.
- **Claim all official usernames** on platforms like Facebook, Twitter, LinkedIn, even if not actively used.
- Implement tools that **automatically check for broken or unclaimed social links** across all environments.

# Why This Was Accepted (Even with a Low CVSS)

While the **CVSS was 3.8 (Low)**, the bug was accepted because of its **impact in the real world**. Broken link hijacking is especially dangerous on high-traffic, public-facing pages — and even more so when hidden in plain sight under recognizable icons.
