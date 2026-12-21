# How I Earned $1700 from Stripe Bug Bounties

- **Source URL:** https://medium.com/@Rinkesh_Patidar/how-i-earned-1700-from-stripe-bug-bounties-28173e8b0a56?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250821171735/https://medium.com/@Rinkesh_Patidar/how-i-earned-1700-from-stripe-bug-bounties-28173e8b0a56
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9507 (id 9507)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# How I Earned $1700 from Stripe Bug Bounties

**Namaste!**

I’m **Rinkesh Patidar**, a bug bounty hunter from India. Today, I want to share the story of how I received **$1700 in bounties from Stripe** during **January and February** — a time when bug hunting was not going great for me.

# The Situation Before Stripe

At the start of the year, **HackerOne** wasn’t sending many private program invites — not just to me, but to many hunters I know. When I asked them about this during a HackerOne event, they told me they were **improving their invitation system** to give more hackers a chance, not just the ones already getting regular bounties and invites.

During this dry spell, I was influenced by hunters who focus on **self-hosted programs**. These hunters don’t always get high-paying bounties, but they manage to report a lot of valid bugs.

So, I decided to try the same approach.

# My Self-Hosted Program Experiment

For one full month, I hunted only on **self-hosted programs**. I reported **45 bugs** during that period. I was enjoying the process, but my **bank account wasn’t**.

## The Results?

- **23 bugs** got no response.
- Many were marked as **duplicates**.
- One program had **12 IDORs**, but only one was accepted — the rest were marked duplicate.
- I received **just $300 total** for all the work that month.

Honestly, it was disappointing.

# Back to HackerOne Public — Stripe Time!

So I switched back to **HackerOne public programs** and decided to test **Stripe**.

Stripe has a domain like `notgivingyou.com` (not the real one) and their scope clearly said:

*Only High and Critical bugs are eligible for bounties. Low and Medium are out-of-scope.*


I started testing the main site. Within 2 days, I reported two **High** severity bugs. Unfortunately, both were **duplicates**.

but one bug. It was marked **Medium** severity and was also marked duplicate. But I believed this bug had a **serious impact on customers and businesses** using Stripe.

So I pushed back and explained the real-world risk. Stripe’s team **agreed** and accepted the bug as **Medium** severity — still duplicate, but here’s the catch:

*Now, the program started accepting Medium severity bugs, and only I knew about it at that point.*


# Time to Chain Bugs — Mass Assignment + IDOR

With that insight, I continued testing and found a **Mass Assignment vulnerability**. But instead of reporting it right away, I looked for **ways to chain it**.

Here’s how the final chain looked:

# Bug 1 — Mass Assignment:

Allowed me to **bypass live mode activation** without going through verification.

# Bug 2 — IDOR:

By changing in request `"storeid":1111}` to `{"storeid":1112}`, I could **transfer domains between stores**.

# Bug 3 — Domain Hijack:

Using the two bugs together, I could **add a verified domain** to **another user’s store**, potentially affecting live e-commerce sites.

I reported all these findings:

- **Total bugs reported:** 5
- **Duplicates:** 2
- **Resolved and rewarded:** 3

This chain was accepted, and I received a **total bounty of $1700 from Stripe.**

# Final Thoughts

Bug hunting is fun and rewarding, but let’s be honest — getting paid sometimes depends on **timing, program policy, and a little bit of luck**.

So if you’re in a low phase, **don’t give up**. Keep learning, keep hunting, and look for smart ways to **chain bugs** and **recheck program scopes**. You never know when one clever insight can lead to **$1700 or more** 💵.

**Thanks for reading!**

If you enjoyed this write-up, feel free to connect with me. Until next time — happy hunting!
