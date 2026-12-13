# $750 Bounty

- **Source URL:** https://infosecwriteups.com/750-bounty-for-http-request-smuggling-on-data-gov-36b9186d9b98?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250520130910/https://infosecwriteups.com/750-bounty-for-http-request-smuggling-on-data-gov-36b9186d9b98
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9671 (id 9671)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# $750 Bounty: for HTTP Request Smuggling on Data.gov

## How a cleverly crafted desync attack revealed a hidden path to client-side compromise, JS injection and potential cookie theft

## Summary

In a detailed bug report (#726773) to GSA’s bug bounty program researcher puppykok uncovered an impactful HTTP Request Smuggling vulnerability on labs.data.gov. The flaw stemmed from a classic front-end/back-end disagreement in HTTP parsing — and opened the door to injecting attacker controlled scripts stealing cookies and defacing content for unsuspecting users.

Let’s break down how a crafted Transfer-Encoding: chunked request turned into reflected payloads across multiple areas of the website and how a vulnerable architecture quietly exposed a critical threat.

## The Root Cause: Parser Mismatch

At the heart of this issue was a misconfiguration between the front-end and back-end servers:

- Front-end: Relied on the Transfer-Encoding: chunked header to determine request body size.
- Back-end: Used Content-Length instead.

This mismatch led to request desynchronization where requests were interpreted differently at different layers allowing the…
