# Developers Mistake Leads to Bountiesss$$$…

- **Source URL:** https://infosecwriteups.com/developers-mistake-leads-to-bountiesss-088cf2c2ce51?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250511143139/https://infosecwriteups.com/developers-mistake-leads-to-bountiesss-088cf2c2ce51
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9259 (id 9259)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# Developers Mistake Leads to Bountiesss$$$…

How the simple mistakes of developer can lead to multiple vulnerabilities and bounties

Hi geeks, ***it4chis3c*** ([Twitter](https://x.com/it4chis3c)) came-up with another bounty earning write-up in the Bug Bounty Hunting Series:

# Hardcoded Secrets in GitHub Repositories

Developers often push sensitive information such as API keys, credentials, and tokens to public repositories by mistake. These secrets can then be used to gain unauthorized access to services.

## GitHub Dorking

Using GitHub search queries (“dorks”), we can locate sensitive information:

`site:github.com "AWS_ACCESS_KEY_ID" "SECRET"`
Another example:

`site:github.com "password" OR "apikey" OR "token" language:Python`
## TruffleHog

TruffleHog is a tool that scans repositories for sensitive information:

`trufflehog --regex --entropy=True…`
