# Amass

- **Source URL:** https://medium.com/@jpablo13/amass-complete-guide-to-subdomain-recognition-and-attack-surface-mapping-c1736db05f88?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250820010908/https://medium.com/@jpablo13/amass-complete-guide-to-subdomain-recognition-and-attack-surface-mapping-c1736db05f88
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10571 (id 10571)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# Amass: Complete Guide to Subdomain Recognition and Attack Surface Mapping

4 min readJust now

# What is Amass?

Amass is an open-source tool developed by OWASP (Open Worldwide Application Security Project). Its main function is to map an organization’s attack surface, discovering subdomains, IP addresses, and other digital assets. Its primary use is in the passive and active reconnaissance phases of pentesting and bug bounty programs.

Key features:

- Subdomain enumeration (passive and active)
- Network and ASN discovery
- Infrastructure mapping
- Port and service reconnaissance

# Installation

- **Linux (Go installed):**

The recommended method is `go install`, but it requires Go to be configured correctly.

`go install -v github.com/owasp-amass/amass/v4/...@master`
- **From repositories (Debian/Ubuntu):**

A simple way for users of these distributions.

`sudo apt install amass`
# Modes of Operation

Amass works in modules (subcommands). The main ones are:

- **enum**
