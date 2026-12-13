# My Accidental Bug Bounty from a Random Query

- **Source URL:** https://medium.com/@ibtissamhammadi1/my-accidental-bug-bounty-from-a-random-query-b8ae134158ed?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251030043238/https://medium.com/@ibtissamhammadi1/my-accidental-bug-bounty-from-a-random-query-b8ae134158ed
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10475 (id 10475)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# My Accidental Bug Bounty from a Random Query

## How a 5-Minute Shodan Search Turned Into a Paid Vulnerability

It was just another Tuesday. **I was stuck in a recon rut**, scrolling through the same old targets, feeling like I’d hit a wall. Then, a friend casually said, *“Why not try Shodan? It’s like Google for hackers — but legal.”*

What happened next **shocked me**.

With zero expectations, I typed a **random Shodan query** while sipping my coffee. Five minutes later, I was staring at a vulnerability that would eventually earn me a **bug bounty on Intigriti**. No advanced tools, no secret techniques — just **luck meeting preparation**.

If you’ve ever felt like bug hunting is only for “experts,” this story is for you.

### A Coffee Break Discovery

Most breakthroughs happen when you least expect them. That day, I wasn’t even hunting seriously — just testing a **generic Shodan dork** I’d copied from a tutorial:

`html:"liferayPortalCSS"`
A list of IPs popped up. One looked odd: a **Liferay portal** (a popular enterprise system) with a **misconfigured module**. For fun, I pasted a simple XSS payload into the URL:

`/o/marketplace-app-manager-web/icon.jsp?iconURL=https:///%22%3E%3Cimg%20src=x%20onerror=ale…`
