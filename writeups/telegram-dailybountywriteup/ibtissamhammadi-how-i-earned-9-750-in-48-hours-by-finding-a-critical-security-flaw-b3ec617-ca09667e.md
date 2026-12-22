# How I Earned $9,750 in 48 Hours by Finding a Critical Security Flaw

- **Source URL:** https://medium.com/@ibtissamhammadi/how-i-earned-9-750-in-48-hours-by-finding-a-critical-security-flaw-b3ec6172a7c9?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250303215935/https://medium.com/@ibtissamhammadi/how-i-earned-9-750-in-48-hours-by-finding-a-critical-security-flaw-b3ec6172a7c9
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8884 (id 8884)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# How I Earned $9,750 in 48 Hours by Finding a Critical Security Flaw

## The step-by-step story of how I uncovered a critical vulnerability, reported it and landed a $9,750 bounty — fast

It started like any other bug bounty hunt. I was scanning a target, looking for low-hanging fruit, when suddenly — **bam!** — I found a **critical security flaw** that earned me **$9,750** in just 48 hours.

*“Sometimes, the biggest rewards come from the smallest mistakes in code.”*

In this article, I’ll walk you through exactly how I did it, step by step.

# The Power of Subdomain Enumeration

I began with **subdomain enumeration**, a technique I don’t always use but decided to try for this target. Using tools like **Subfinder**, **Findomain**, and **Assetfinder**, I gathered a list of subdomains.

To clean up the results, I used **anew** to remove duplicates and **httpx** to identify active subdomains.

*Pro Tip*: Tools like [**Eyewitness**](https://github.com/RedSiege/EyeWitness) can save time by generating screenshots of all domains, making it easier to spot interesting pages like log-in or registration forms.

One subdomain caught my eye: `test-domain-h1.app.com`. It had a login and registration page that looked promising.
