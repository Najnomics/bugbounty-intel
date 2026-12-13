# How to Use Subfinder for Bug Bounty

- **Source URL:** https://medium.com/@jpablo13/how-to-use-subfinder-for-bug-bounty-complete-guide-with-examples-and-advanced-tips-779596c456bc?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905084346/https://medium.com/@jpablo13/how-to-use-subfinder-for-bug-bounty-complete-guide-with-examples-and-advanced-tips-779596c456bc
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9959 (id 9959)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# How to Use Subfinder for Bug Bounty: Complete Guide with Examples and Advanced Tips

4 min readJun 18, 2025

## What is Subfinder?

**Subfinder** is a powerful command-line tool developed by ProjectDiscovery, designed to passively discover subdomains using a variety of sources. It is a critical component of the reconnaissance phase of any Bug Bounty or penetration testing program, as a subdomain can often expose services, applications, or configurations that would otherwise go undetected, revealing potential vulnerabilities.

## Installation

```
# Install Go (if you don't have it)
sudo apt install golang -y
# Install Katana
go install -v github.com/projectdiscovery/subfinder/v2/cmd/subfinder@latest
# Add to PATH if you don't have it
export PATH=PATH:(go env GOPATH)/bin
```
## General Syntax

`subfinder [parámetros]`
## Main Parameters

- **-d**
- **-dL**
- **-o**
- **-oJ**
- **-nW**
