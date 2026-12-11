# Payloads — subdomain-takeover

_Verbatim payload / request patterns extracted from findings in this repo. Nothing invented._

## 1. How I Found and Claimed a Subdomain Takeover (My First Article)
- Source: `telegram writeups (verbatim excerpts)`

```
# 1. Enumerate subdomains for all wildcard domains
cat wildcard.txt | while read domain; do subfinder -d "$domain" -o "${domain}_subs.txt"; done
```
