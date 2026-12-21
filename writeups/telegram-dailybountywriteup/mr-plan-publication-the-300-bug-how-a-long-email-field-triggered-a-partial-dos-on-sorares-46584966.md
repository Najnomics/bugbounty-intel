# The $300 Bug

- **Source URL:** https://medium.com/mr-plan-publication/the-300-bug-how-a-long-email-field-triggered-a-partial-dos-on-sorares-backend-e1455f11ac3f?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905104609/https://medium.com/mr-plan-publication/the-300-bug-how-a-long-email-field-triggered-a-partial-dos-on-sorares-backend-e1455f11ac3f
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10123 (id 10123)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# The $300 Bug: How a Long Email Field Triggered a Partial DoS on Sorare’s Backend

## **When Length Becomes a Weapon — Exploiting Insufficient Input Validation to Exhaust Resources and Trigger Service Downtime**

When we talk about denial-of-service (DoS) vulnerabilities, we often picture massive DDoS attacks. But sometimes, all it takes is a single field — left unchecked — to crash a backend.

Security researcher [@tinine](https://hackerone.com/tinine) discovered a simple yet impactful DoS vulnerability in Sorare’s production API. The flaw? No input length validation on an email parameter — allowing attackers to abuse server resources and generate 503 errors through long email addresses.

The result: a $300 bug bounty for a very real vulnerability that could impact availability and inflate infrastructure bills.

## What is Sorare?

Sorare is a fantasy football game powered by blockchain and NFTs, boasting millions of users globally. Behind the scenes, it relies on several public-facing APIs to handle user interactions, including authentication.
