# How I Found 5 Logic Flaws on One Main Domain

- **Source URL:** https://medium.com/@ibtissamhammadi1/how-i-found-5-logic-flaws-on-one-main-domain-a67a0ccd23c0?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250829033155/https://medium.com/@ibtissamhammadi1/how-i-found-5-logic-flaws-on-one-main-domain-a67a0ccd23c0
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10610 (id 10610)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# How I Found 5 Logic Flaws on One Main Domain

## *A case study on cookie manipulation, flawed server-side validation, and the importance of hunting beyond the first bug.*

Have you ever stared at a target, feeling like the biggest vulnerabilities are just out of sight? This hunt was a powerful reminder that sometimes, the most critical **logic flaws** are hidden in the simplest oversights, waiting in features everyone else might have overlooked.

A **business logic vulnerability** isn’t a complex code error; it’s a mistake in the application’s decision-making process.

It’s when the application does exactly what it’s told, but what it’s told doesn’t make any security sense.

In this **bug bounty writeup**, you won’t just see a list of flaws. You will learn the exact, repeatable methodology that led to each discovery.

By the end, you will know how to spot these patterns yourself, proving that **finding vulnerabilities without authentication** is often a matter of patience and a curious mind.

### The Methodology: A Hunter’s Mindset

Before a single request was sent, a simple mental framework was followed. This pre-hunt checklist is the secret sauce.
