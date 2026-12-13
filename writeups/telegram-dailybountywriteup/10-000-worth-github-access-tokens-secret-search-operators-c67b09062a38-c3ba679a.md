# $10,000 worth GitHub Access Tokens | Secret Search Operators

- **Source URL:** https://infosecwriteups.com/10-000-worth-github-access-tokens-secret-search-operators-c67b09062a38?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250511143139/https://infosecwriteups.com/10-000-worth-github-access-tokens-secret-search-operators-c67b09062a38
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9354 (id 9354)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# $10,000 worth GitHub Access Tokens | Secret Search Operators

Secret but basic GitHub dorks & search operators that can lead to $10k bounty worth Acess Tokens.

Hi geeks, ***it4chis3c*** ([Twitter](https://x.com/it4chis3c)) came-up with another bounty earning write-up in the Bug Bounty Hunting Series:

Exposed GitHub tokens (e.g., Personal Access Tokens, OAuth tokens) are critical vulnerabilities. Ever wondered how bug hunters are getting high paying bounties just by finding GitHub access tokens?? Let’s see the severity levels of different types of GitHub tokens:

1. Read-only access to public repos — **Low**

2\. View private repo code — **Medium**

3\. Push code to private repos — **High**

4\. Delete repos, admin privileges — **Critical**

**Now you might be thinking that how to identify the types of these tokens?**

1. **ghp\_** : Personal Access Token (Full repo/organization access)
2. **github\_pat\_** : Fine-grained PAT (Granular access (specific repos/actions)
