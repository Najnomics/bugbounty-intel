# I Found $3,500 in a Public Git Config

- **Source URL:** https://medium.com/@ibtissamhammadi1/i-found-3-500-in-a-public-git-config-3b9fc5e47c4b?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250821191102/https://medium.com/@ibtissamhammadi1/i-found-3-500-in-a-public-git-config-3b9fc5e47c4b
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10486 (id 10486)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# *I Found $3,500 in a Public Git Config*

## Here’s how a 5-minute check turned into my biggest bug bounty yet.

It wasn’t a hack. It wasn’t even planned. But when a simple habit led me to an exposed `/.git/config` file.

48 hours later, **$3,500 landed in my PayPal**. All because of a **public Git config** that shouldn’t have been accessible.

Here’s exactly how it happened — and how you could spot the same **goldmine** (ethically, of course).

## A Lucky Accident

While testing a website (*legally*, under a bug bounty program), a routine check for `/.git/config` returned something unexpected: the file downloaded instantly.

**“If this is exposed, what else is?”**


A **public Git config** often means the **entire repository** is accessible — **source code, API keys, passwords, even internal tools**. This wasn’t just a **Git security mistake**; it was a **treasure chest** for anyone who looked.

## How the Dots Were Connected

With one tool (`git-dumper`), the entire repository was pulled in minutes:

`git-dumper https://example.com/.git/ ./leaked-code`
Inside, **sensitive data** was sitting in plain sight:

- **Database credentials** (yes…
