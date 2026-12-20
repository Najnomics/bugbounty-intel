# Information Disclosure on curl.se

- **Source URL:** https://medium.com/@regan_temudo/information-disclosure-on-curl-se-email-addresses-exposed-via-mailmap-640a52455b61?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250821171611/https://medium.com/@regan_temudo/information-disclosure-on-curl-se-email-addresses-exposed-via-mailmap-640a52455b61
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10236 (id 10236)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# Information Disclosure on curl.se: Email Addresses Exposed via .mailmap

We often focus on juicy CVEs, but sometimes even public files can stir up conversation in the infosec world. Recently, a report was disclosed by the curl team — and it revolved around an **innocent-looking .mailmap file**.

Here’s what happened, what we can learn, and why it *still* matters.

# The Report in Question

**Reporter:** [haithamzakaria](https://hackerone.com/haithamzakaria)

**Target:** [https://curl.se/.mailmap](https://curl.se/.mailmap)

The file in question was `.mailmap`, publicly accessible on the [curl.se](https://curl.se) domain.

It revealed contributor emails like:

# What’s .mailmap Anyway?

`.mailmap` is a Git config file used to **normalize contributor identities** in commit logs. For example, if one dev uses multiple email IDs, `.mailmap` consolidates them.

Normally, it lives inside the repo. But in this case, it was also live on the **production website**: `curl.se/.mailmap`.

No auth, no obfuscation. Just plain-text emails.
