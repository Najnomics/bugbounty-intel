# I Found a Critical Bug in Just 30 Minutes

- **Source URL:** https://medium.com/@ibtissamhammadi1/i-found-a-critical-bug-in-just-30-minutes-b7dd320cf38f?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250821182946/https://medium.com/@ibtissamhammadi1/i-found-a-critical-bug-in-just-30-minutes-b7dd320cf38f
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10266 (id 10266)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# I Found a Critical Bug in Just 30 Minutes

I found a critical security flaw faster than it takes to order coffee — no scanners, no scripts, just pure logic.

A few weeks ago, I was testing a **SaaS platform** (let’s keep the name confidential) as part of my **No-Tools Bug Hunting** series, where I show beginners how to find vulnerabilities **without relying on automated tools**.

I wasn’t expecting much. Just a routine check.

But **30 minutes later**, I stumbled upon a **critical bug** that could’ve **locked users out of their accounts permanently**.

And the craziest part? **It didn’t require any technical skills — just observation.**

## Context & Target

The app had a simple **OAuth sign-up flow** (Google, Facebook login). Once a user registered, their **username was auto-generated** from their email.

For example:

- Email: `jinx9@gmail.com` → Username: `jinx9`
- Email: `jinx9@yahoo.com` → Username: `jinx9`

Seems harmless, right?

**Until I asked one question:**

What happens if two users have the same local email prefix?

## The Bug Breakdown

**Steps to Reproduce (The Critical Bug)**

1. User A signs up with…
