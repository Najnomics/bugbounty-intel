# httpx for bug bounty complete guide to detecting subdomains and active hosts 22fa015dbedd

- **Source URL:** https://medium.com/@jpablo13/httpx-for-bug-bounty-complete-guide-to-detecting-subdomains-and-active-hosts-22fa015dbedd?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905085749/https://medium.com/@jpablo13/httpx-for-bug-bounty-complete-guide-to-detecting-subdomains-and-active-hosts-22fa015dbedd
- **Fetched:** 2026-12-13
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9987 (id 9987)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# httpx for Bug Bounty: Complete Guide to Detecting Subdomains and Active Hosts

## What is httpx?

httpx is an open-source tool developed by ProjectDiscovery, designed for rapid scanning and detection of active HTTP/S servers. It is extremely useful in web reconnaissance, allowing bug bounty hunters to quickly identify which targets are online, obtain key information about the technologies used, and filter relevant results for deeper analysis. Its speed and versatility make it an indispensable tool in the workflow of any cybersecurity professional. It is an HTTP/S *probe* that takes a list of URLs, domains, or IP addresses and determines if they are accessible via HTTP or HTTPS. In addition to checking accessibility, it can extract valuable information such as:

- HTTP status codes.
- Web page titles.
- Detected technologies.
- Redirects.
- Content size.
- HTTP body hashes.
- IP addresses and CNAMEs.
- Open ports.

## Installation

```
# Install Go (if you don't have it)
sudo apt install golang -y
# Install httpx
go install github.com/projectdiscovery/httpx/cmd/httpx@latest
# Add to PATH if you haven't already
export PATH=$PATH:$(go env GOPATH)/bin
```
