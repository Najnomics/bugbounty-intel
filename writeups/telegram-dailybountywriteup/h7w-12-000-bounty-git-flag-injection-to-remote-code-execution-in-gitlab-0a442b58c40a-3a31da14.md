# $12,000 Bounty

- **Source URL:** https://medium.com/h7w/12-000-bounty-git-flag-injection-to-remote-code-execution-in-gitlab-0a442b58c40a?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905192215/https://medium.com/h7w/12-000-bounty-git-flag-injection-to-remote-code-execution-in-gitlab-0a442b58c40a?source=rss------bug_bounty-5
- **Fetched:** 2026-12-15
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9743 (id 9743)
- **Method:** trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# $12,000 Bounty: Git Flag Injection to Remote Code Execution in GitLab

## How a Misused ref Parameter and a Git CLI Quirk Let Attackers SSH into GitLab Servers Without Authentication

### Introduction

In a high impact report to GitLab, security researcher vakzz discovered a critical vulnerability that started with an innocent-looking search API parameter and escalated all the way to remote code execution via SSH. The issue? A Git CLI flag injection made possible through the ref parameter in GitLab’s Search API allowing attackers to overwrite arbitrary files including SSH keys.

This led to a $12,000 bug bounty and a perfect example of how command-line injection in backend tooling can turn a low-risk vector into a full system compromise.

### Vulnerability Summary

- GitLab exposes a /search API that allows users to search within project wikis using the wiki\_blobs scope.
- This API accepts a ref parameter meant to specify Git references like branches or tags.
- But instead of sanitizing this input, GitLab passes it directly as an argument to the git CLI.
- That opens the door to flag injection (e.g., — output=/tmp/file), letting the attacker control…
