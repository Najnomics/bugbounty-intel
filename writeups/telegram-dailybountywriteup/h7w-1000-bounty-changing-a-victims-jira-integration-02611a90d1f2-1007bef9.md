# $1000 Bounty

- **Source URL:** https://medium.com/h7w/1000-bounty-changing-a-victims-jira-integration-02611a90d1f2?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250821171658/https://medium.com/h7w/1000-bounty-changing-a-victims-jira-integration-02611a90d1f2
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10295 (id 10295)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# $1000 Bounty: Changing a Victim’s JIRA Integration

## How I Chained UI Confusion, SAML Redirect, and CSRF to Hijack JIRA Sync

# Introduction

Bug bounty platforms are expected to enforce the highest standards of security, especially when it comes to integrations that synchronize sensitive data between systems. In this case, multiple subtle bugs within HackerOne’s JIRA integration workflow allowed an attacker to hijack and replace the victim’s JIRA instance with their own. This wasn’t just a single vulnerability — it was a chain of multiple design flaws, each amplifying the risk of the next. When combined, they allowed a malicious actor to silently exfiltrate all incoming HackerOne reports to a JIRA project they controlled.

This article unpacks how a bounty hunter chained several overlooked issues — ranging from a lack of integration visibility, token misbinding, link protection bypass, to CSRF attacks — into a powerful attack vector. The report was rewarded with a $1000 bounty.

Let’s break it down.

Vulnerability Overview


By leveraging a combination of five different issues, it was possible to completely swap the JIRA instance connected to a HackerOne program and silently redirect report syncing to an external attacker-controlled JIRA…
