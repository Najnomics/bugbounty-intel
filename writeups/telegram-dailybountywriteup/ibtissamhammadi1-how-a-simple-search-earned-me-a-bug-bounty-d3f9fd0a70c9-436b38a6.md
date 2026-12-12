# How a Simple Search Earned Me a Bug Bounty

- **Source URL:** https://medium.com/@ibtissamhammadi1/how-a-simple-search-earned-me-a-bug-bounty-d3f9fd0a70c9?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251027204516/https://medium.com/@ibtissamhammadi1/how-a-simple-search-earned-me-a-bug-bounty-d3f9fd0a70c9
- **Fetched:** 2026-12-12
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11364 (id 11364)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# How a Simple Search Earned Me a Bug Bounty

## How I discovered CVE-2025–4123 in Grafana by mastering a single FOFA query — and how you can replicate the process

A single line of text was all it took. I was just a few queries into a quiet evening of research when my **FOFA** dashboard lit up. That **simple search** led me straight to a **Grafana** instance that didn’t look quite right. A few weeks later, a **bug bounty** notification landed in my account.

Here’s the exact search that started it all.

### The “Why”: Setting the Stage

I’ve always been curious about how small, overlooked details can lead to significant security findings. Instead of casting a wide net, I decided to focus on **Grafana**, a tool I use and respect. The goal was straightforward: to determine if a methodical approach could reveal something new.

### The One Tool That Made It Possible: FOFA

For those unfamiliar, **FOFA** is a search engine for digital assets. Think of it as a map that helps you discover which systems an organization is running. It’s a powerful tool for understanding your own — or others’ — attack surface, and it was the key to this entire discovery.
