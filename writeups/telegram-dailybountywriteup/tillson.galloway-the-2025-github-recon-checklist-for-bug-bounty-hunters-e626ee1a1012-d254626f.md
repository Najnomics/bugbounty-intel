# The 2025 GitHub Recon Checklist for Bug Bounty Hunters

- **Source URL:** https://medium.com/@tillson.galloway/the-2025-github-recon-checklist-for-bug-bounty-hunters-e626ee1a1012?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250821175739/https://medium.com/@tillson.galloway/the-2025-github-recon-checklist-for-bug-bounty-hunters-e626ee1a1012
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10425 (id 10425)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# The 2025 GitHub Recon Checklist for Bug Bounty Hunters

GitHub is a goldmine for bug bounty recon. Many organizations (and their developers) unknowingly expose sensitive information through code repositories, commit history, and CI/CD workflows. According to GitGuardian, millions of sensitive secrets were exposed on GitHub in 2024 alone. By digging through GitHub, you can find API keys, credentials, private endpoints, and other juicy data that help you pivot in a penetration test or bug bounty. The following checklist is designed to help you ensure you’ve covered all the state-of-the-art GitHub recon techniques.

*Cross-posted on GitHound Explore’s blog. GitHound Explore is an advanced GitHub recon and threat hunting platform. Get started for free at http://githoundexplore.com/*

# 1. Use Open-Source Secret Scanning Tools

These tools are all good at different things and are well-maintained:

- [TruffleHog](https://github.com/trufflesecurity/trufflehog) / [GitLeaks](https://github.com/gitleaks/gitleaks) – good for scanning specific users/repos/orgs (depth-first)
- [GitHound](https://github.com/tillson/git-hound) – good for automating GitHub dorks and scanning the repos found by the dorks (breadth-first)

# 2. Targeted GitHub Dorking

GitHub’s code search feature is great for reconnaissance. GitHub dorking is similar to Google dorking. You use advanced search operators to find sensitive info in code, and can discover API keys, passwords, database dumps, or configuration files across all of GitHub. For example, searching by filename or extension can lead to sensitive files containing secrets. Hunters have [specifically found success](https://tillsongalloway.com/finding-sensitive-information-on-github/) by finding rare, company-specific keywords and using them with dorks.

**Some examples:**

`newrelic /NRAK-/``"uberinternal.com"`
# 3. Recover Deleted Forks and Commits

One lesser-known trick is checking for data from deleted forks of repositories. When someone forks a public repo, adds some commits (perhaps hard-coding an API key), and then deletes their fork, those commits aren’t gone — they can still be accessed via the original repository if you know the commit hash. This behavior is called Cross-Fork Object Reference (CFOR). Use TruffleHog’s `--object-discovery` mode or manually inspect known commit SHAs to uncover data from deleted forks. Deleted doesn't always mean inaccessible. In other cases, you can use `git log` and `git fsck` to find secrets in previous commits or dangling blobs: Use `git log` and `git fsck` to find secrets in previous commits or dangling blobs. Look for removed config files or keys that were exposed. [One hunter](/@sharon.brizinov/how-i-made-64k-from-deleted-files-a-bug-bounty-story-c5bd3a6f5f9b) recently made $65K from dangling blobs.

`trufflehog github-experimental --repo <repo> --object-discovery`
# 4. Search Commit History for Removed Secrets

Similar to fork data, “deleted” commits or files in a repository’s history can often be resurrected. Developers may remove sensitive info from the latest version, but git history remembers everything. Most open-source tools (including TruffleHog, GitLeaks, and GitHound) have a `--history` flag that allows you to search commit history for secrets.

`git fsck --lost-found`
# 5. Explore GitHub Actions

If your target utilizes GitHub Actions (GitHub’s CI/CD pipelines), these can be another source of sensitive info. The workflow files (YAML in .github/workflows/) might contain hardcoded credentials, tokens, or keys if the devs weren’t careful. For example, a poorly configured workflow might include something like an API key in a script or a plaintext password for a server deploy step. Always open those workflow files and look for any secrets being referenced. Even if they use GitHub’s encrypted secrets feature, sometimes the way they handle them could leak info (e.g., printing too much to logs). Check `.github/workflows` for leaked secrets and inspect Actions artifacts and logs. While GitHub Actions logs usually mask secret values, there have been cases where secrets slip through. For instance, certain CLI tools were found to echo credentials into logs in a way that bypassed GitHub's masking (e.g., the 2024 [LeakyCLI issue](https://orca.security/resources/blog/leakycli-aws-google-cloud-command-line-tools-can-expose-sensitive-credentials-build-logs/))

`path:.github/workflows/`
# 6. Pivot on Contributor Accounts

Developers often use corporate emails for commits or mention internal project names in their personal repositories. As a bug bounty hunter, you should identify the key contributors and pivot on their activity.

If you discover the GitHub handles of employees (through commits or the organization’s members list), check out their profile and other repositories. Often, organization members have personal projects that inadvertently reference proprietary info. For example, an engineer might reuse code snippets (with company API endpoints or keys) in a personal repo, or test code for work that got pushed to a public fork. EdOverflow’s guide points out that even if a company’s main code isn’t public, employees’ open-source projects can leak info that attackers could use against the company.

`git log --pretty=format:'%ae' | sort -u`
