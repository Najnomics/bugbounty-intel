# How to Find API Keys Leaked in Public Repositories

- **Source URL:** https://medium.com/@vipulsonule71/how-to-find-api-keys-leaked-in-public-repositories-d5bfd29dedd9?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250401164126/https://medium.com/@vipulsonule71/how-to-find-api-keys-leaked-in-public-repositories-d5bfd29dedd9
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9237 (id 9237)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# How to Find API Keys Leaked in Public Repositories 🔑

# Introduction 🚀

API keys act as digital credentials, providing access to various services like cloud storage, payment gateways, and databases. Unfortunately, many developers unintentionally expose these keys by committing them to public repositories like GitHub, GitLab, and Bitbucket. Attackers can exploit these leaks to gain unauthorized access to critical resources, leading to data breaches and financial loss.

In this guide, we’ll explore various techniques to find API keys leaked in public repositories, the risks associated with such exposures, and how to prevent them.

# Why Do API Keys Get Leaked? 🤔

# 1. Accidental Commits

- Developers often push sensitive credentials by mistake while working on projects.
- Lack of awareness about secrets management.

# 2. Misconfigured Gitignore

- `.env` or `.config` files containing API keys might not be excluded from commits.
- Improper use of `.gitignore` leads to unintended exposure.

# 3. Forked and Public Repositories

- Forking a private repository and making it public can expose secrets.
- Contributing to open-source projects without sanitizing credentials.

# 4. Debugging and Logging

- API keys logged in error messages or debugging output may remain in repositories.

# 5. CI/CD Configuration Issues

- Storing sensitive credentials in plaintext within pipeline scripts.
- Hardcoding API keys in YAML files.

# How to Find Leaked API Keys 🔍

# 1. Manual Search on GitHub

GitHub’s search feature allows you to look for patterns indicating exposed credentials.

## Steps:

1. Go to [GitHub Search](https://github.com/search).
2. Use search queries like:

- `filename:.env API_KEY filename:config.json AWS_SECRET_ACCESS_KEY`

1. Look for repository history using:
