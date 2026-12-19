# DNS Tunnelling — covert channels over DNS

- **Source URL:** https://medium.com/@paritoshblogs/dns-tunnelling-covert-channels-over-dns-4a1fdae35ce7?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251006091751/https://medium.com/@paritoshblogs/dns-tunnelling-covert-channels-over-dns-4a1fdae35ce7
- **Fetched:** 2026-12-19
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11179 (id 11179)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# DNS Tunnelling — covert channels over DNS

DNS tunnelling encodes non-DNS traffic (files, shell commands, C2, etc.) into DNS queries and responses so attackers can exfiltrate data or maintain covert communications through what often looks like legitimate DNS traffic.

## How it works (plain view)

DNS queries normally ask for names like `www.example.com`. In DNS tunnelling the attacker-controlled client encodes data inside parts of the queried name (for example: `X1X2X3.attacker.com`), or uses large TXT/NULL records in responses to carry payloads. The attacker controls the authoritative DNS server for `attacker.com` and decodes the embedded data from incoming queries.

This allows a remote endpoint inside a network to send/receive data through DNS lookups — bypassing many network restrictions that allow DNS.

## Common uses & tools

- **Data exfiltration:** Steal small-but-sensitive artifacts (credentials, tokens, configuration snippets) by encoding them into subdomain labels.
- **Command & Control (C2):** Receive commands and send back results (e.g., a reverse shell over DNS).
- **Firewall/captive-portal bypass:** Create connectivity where ordinary channels are blocked.
- **Tools:** `Iodine`, `dnscat2`, `dns2tcp`, and others (some originally for legitimate remote access are used offensively).

## Why it’s hard to spot

- DNS is essential and high-volume — blocking…
