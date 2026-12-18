# 10 Google Dorks for Sensitive Data

- **Source URL:** https://infosecwriteups.com/10-google-dorks-for-sensitive-data-9454b09edc12?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250512183421/https://infosecwriteups.com/10-google-dorks-for-sensitive-data-9454b09edc12
- **Fetched:** 2026-12-18
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/2420 (id 2420)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# 10 Google Dorks for Sensitive Data

## *Discover Exposed Documents on Cloud Platforms with Google Dorks for Cybersecurity*

# 1. Google Docs 📄

Unearth sensitive data just by swapping `example.com` with your target:

`site:docs.google.com inurl:"/d/" "example.com"`
# 2. OneDrive ☁️

Microsoft’s cloud storage solution for files and photos. Score big by finding internal presentations and private photos that were accidentally made public:

`site:onedrive.live.com "example.com"`
# 3. Dropbox 🔗

Reveal Dropbox links containing source code, proprietary information, and even customer data:

`site:dropbox.com/s "example.com"`
# 4. Box 📦

Discover sensitive files like internal reports and client contracts by searching for Box-hosted files:
