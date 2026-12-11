# Fuzzing ends with XSS

- **Source URL:** https://jeyabalaji700.medium.com/fuzzing-ends-with-xss-3c8652b410a?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250506161107/https://jeyabalaji700.medium.com/fuzzing-ends-with-xss-3c8652b410a
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/2691 (id 2691)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# Fuzzing ends with XSS

This is the blog that I found XSS by fuzzing directories

Whenever we got a target, Just fuzz the web directories with low thread

You can use custom word lists or default word lists.

Tools for fuzzing: ffuf, gobuster, rustbuster, dirbuster or drb

Personal preference: FUFF

While fuzzing directories I found phpMyadmin. So I tried to bypass it but I can’t. So Again I started fuzzing with the phpMyAdmin endpoint. Here I got interesting file setup, Which is accessible without authenticate.

This is also one of the issue. But I tried to create to more impact. So I start research more about it. I got to know its vulnerable to [CVE-2022–23808](https://nvd.nist.gov/vuln/detail/CVE-2022-23808).

Boom We got Popup..
