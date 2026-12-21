# DNS

- **Source URL:** https://medium.com/h7w/dns-the-underestimated-attack-surface-in-networking-b418f8ced713?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250906044115/https://medium.com/h7w/dns-the-underestimated-attack-surface-in-networking-b418f8ced713
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/9946 (id 9946)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# DNS: The Underestimated Attack Surface in Networking

## How Attackers Abuse the Internet’s Phonebook for Recon, Hijacking, and Exfiltration

### Introduction

DNS — the Domain Name System — is often described as the phonebook of the internet. It’s what makes domain names like \`example.com\` work, converting them into IP addresses that browsers and apps understand. But behind this simplicity lies a massive, often overlooked, attack surface that threat actors love to exploit.

In this article, we’ll dive deep into how DNS becomes a playground for attackers, covering real-world DNS attacks, misconfigurations, and defense strategies you can apply today.

### DNS Basics: The Internet’s Glue

Before we explore the dark side, let’s refresh on how DNS works:

- Resolvers query DNS records on behalf of clients.
- Authoritative servers hold the actual records.

Common record types:

- \`A\` (IPv4 address)
- \`AAAA\` (IPv6 address)
- \`CNAME\` (alias)
- \`MX\` (mail servers)
- \`TXT\` (misc info, SPF/DKIM)
- \`NS\` (name server pointers)
