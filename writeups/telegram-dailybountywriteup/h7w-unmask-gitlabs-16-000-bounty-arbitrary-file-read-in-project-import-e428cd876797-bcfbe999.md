# Unmask GitLab’s $16,000 Bounty

- **Source URL:** https://medium.com/h7w/unmask-gitlabs-16-000-bounty-arbitrary-file-read-in-project-import-e428cd876797?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250905125500/https://medium.com/h7w/unmask-gitlabs-16-000-bounty-arbitrary-file-read-in-project-import-e428cd876797
- **Fetched:** 2026-12-21
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/10056 (id 10056)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# Unmask GitLab’s $16,000 Bounty: Arbitrary File Read in Project Import

## Master the Art of Finding and Fixing This Hidden Security Flaw

In the fast-paced world of cybersecurity, discovering hidden weaknesses in software can lead to life-changing rewards. A clever bug hunter named saltyyolk uncovered an arbitrary file read vulnerability during GitLab’s project import process, earning an impressive $16,000 bounty. This flaw, affecting both [GitLab.com](http://GitLab.com) and self-hosted instances, allows attackers to peek into sensitive server files. This article will break down what this vulnerability is, how it works, why it’s a big deal, and — most importantly — how you can find and replicate it yourself. Let’s dive into this exciting security adventure!

## What is an Arbitrary File Read Vulnerability?

An arbitrary file read vulnerability lets attackers access any file on a server, even those they shouldn’t see. In GitLab, this happened during the project import feature, which lets users bring in projects from external sources. The problem stems from a misconfigured JSON schema validator and the `open-uri` library, which also opens the door to Server-Side Request Forgery (SSRF). This means attackers can read about 250 bytes of any file, including critical credentials, making it a serious threat.
