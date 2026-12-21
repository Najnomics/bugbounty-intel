# Cariddi

- **Source URL:** https://medium.com/meetcyber/cariddi-ultimate-bug-bounty-recon-354f44f8bc9d?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250821173403/https://medium.com/meetcyber/cariddi-ultimate-bug-bounty-recon-354f44f8bc9d
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10109 (id 10109)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

Featured

# Cariddi: Bug Bounty Recon

## Recon tool for bug bounty hunters & pentesters

Disclaimer: This blog is only meant for educational and ethical vulnerability research purposes. The author is not responsible for any actions and misuse!


Hey guys, I am **Legion Hunter**. Recently, I came across a new tool “CARIDDI” which can be really helpful in mass recon phase to find juicy endpoints. I tried all flags/options/features it provides and found it to be an effective tool. It has some unique features that isn’t available in other tools or framework that I tried till now!

👨💻 **Tool Author**: Edoardo Ottavianelli (aka edoardottt)

Github Repo⬇️

# Installation

*Linux (using snap)*

```
sudo apt update
sudo apt install snapd
sudo snap install cariddi
```
**1️⃣ Scan single domain or subdomain**

```
echo "https://domain.com" | cariddi
echo "https://sub.domain.com" | cariddi
```
