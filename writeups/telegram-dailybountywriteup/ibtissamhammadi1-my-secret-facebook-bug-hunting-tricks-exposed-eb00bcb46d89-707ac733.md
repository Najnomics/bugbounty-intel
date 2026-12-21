# My Secret Facebook Bug Hunting Tricks Exposed

- **Source URL:** https://medium.com/@ibtissamhammadi1/my-secret-facebook-bug-hunting-tricks-exposed-eb00bcb46d89?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905085110/https://medium.com/@ibtissamhammadi1/my-secret-facebook-bug-hunting-tricks-exposed-eb00bcb46d89
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10049 (id 10049)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# My Secret Facebook Bug Hunting Tricks Exposed

## How I Found Critical Vulnerabilities & Earned $100,000 in Bounties

One SSTI flaw nearly gave me root access to Facebook’s internal servers — here’s how I stopped before crossing the line.

It all started with a **single misconfigured endpoint** on a Facebook subdomain. I wasn’t even looking for a **Remote Code Execution (RCE)** bug — but when I saw the server evaluating my input, my heart raced.

This could’ve been Facebook’s worst nightmare.

I reported it immediately. The payout? **$20,000**.

But here’s the truth: **Facebook’s security team is one of the best in the world.** They patch fast, they hunt hard, and they reward generously.

These bugs earned me over $100,000 in bounties — and today, I’m exposing my secret tricks.

### The Bugs: From Zero to Critical

**Server-Side Template Injection → RCE (Facebook’s Worst Nightmare)**

Most hunters miss SSTI because they don’t test deeply enough.

I found a Jinja2 template injection in a forgotten dev portal. By sending `{{7*7}}`, I got back `49`—confirmation.
