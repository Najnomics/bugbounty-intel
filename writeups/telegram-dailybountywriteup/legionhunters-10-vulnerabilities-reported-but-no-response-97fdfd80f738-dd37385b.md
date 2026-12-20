# 10+ Vulnerabilities Reported but no Response

- **Source URL:** https://medium.com/legionhunters/10-vulnerabilities-reported-but-no-response-97fdfd80f738?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251121184205/https://medium.com/legionhunters/10-vulnerabilities-reported-but-no-response-97fdfd80f738
- **Fetched:** 2026-12-20
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10650 (id 10650)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

Featured

# 10+ Vulnerabilities Reported but no Response till now

It was the first week of August 2025, woke up and started my system. Quickly checked all new updates, and received a offer from one of my Indonesian teammate asking whether I would be interested to join in a Indonesian gov initiated program/engagement. As it was offering monetary rewards and all subdomains in scope, since I like wildcards, I can’t refuse to say no , no matter how busy and tight my daily schedule looks like.

In brief, I can say i applied only two core things:

- Deep Dorking via google,shodan,fofa,zoomeye
- Directory bruteforcing using dirsearch tool on IPs without WAF. Mostly people uses `ffuf` but unknowingly my fingers automatically inclines towards typing dirsearch instead of ffuf may be due to some muscle memory and love towards dirsearch colored output

Demonstrating how we found each vulnerability and steps we took for it below in REDACTED format of course. (Email screenshots by teammates)

### **1️⃣ Laravel Debug Mode Enabled leads to sensitive internal data**

I have written about this already, but okay I am compiling everything for this target in one place for quick future reference.

```
#fofa dork
body="new PhpDebugBar.DebugBar("
#zoomeye dork…
```
