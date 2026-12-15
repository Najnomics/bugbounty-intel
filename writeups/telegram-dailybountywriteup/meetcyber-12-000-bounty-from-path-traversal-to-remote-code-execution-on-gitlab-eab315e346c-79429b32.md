# $12,000 Bounty

- **Source URL:** https://medium.com/meetcyber/12-000-bounty-from-path-traversal-to-remote-code-execution-on-gitlab-eab315e346c3?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905080711/https://medium.com/meetcyber/12-000-bounty-from-path-traversal-to-remote-code-execution-on-gitlab-eab315e346c3?source=rss------bug_bounty-5
- **Fetched:** 2026-12-15
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9600 (id 9600)
- **Method:** trafilatura readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# $12,000 Bounty: From Path Traversal to Remote Code Execution on GitLab

## How a simple file path bypass gave attackers shell access to GitLab servers

### Introduction

What if you could drop your SSH key into a server’s authorized\_keys file remotely? That’s exactly what security researcher saltyyolk achieved by chaining a path traversal vulnerability into a remote code execution (RCE) on GitLab’s Maven package registry.

This vulnerability earned a $12,000 bug bounty from GitLab under Report ID: #733072 and highlights how supply chain components can expose critical attack surfaces.

In this write up we’ll break down how the vulnerability worked why it happened and how you can hunt for similar bugs.

### The Vulnerability

A path traversal issue in GitLab’s package registry API allowed an attacker to write arbitrary files anywhere writable by the git user on the GitLab server.

The attacker could exploit this to overwrite sensitive files like \~/.ssh/authorized\_keys, effectively planting their SSH key and gaining shell access.

Vulnerable endpoint

The issue was found in:

`/api/v4/projects/:id/packages/maven/*path/:file_na…`
