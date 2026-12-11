# 13.1 Lab

- **Source URL:** https://cyberw1ng.medium.com/13-1-lab-reflected-xss-into-html-context-with-nothing-encoded-2023-02689f06ece6?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240731002013/https://cyberw1ng.medium.com/13-1-lab-reflected-xss-into-html-context-with-nothing-encoded-2023-02689f06ece6
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/4096 (id 4096)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 13.1 Lab: Reflected XSS into HTML context with nothing encoded | 2023

## This lab contains a simple reflected cross-site scripting vulnerability in the search functionality. To solve the lab, perform a cross-site scripting attack that calls the alert function | Karthikeyan Nagaraj

1 min readOct 10, 2023

# Description

This lab contains a simple [reflected cross-site scripting](https://portswigger.net/web-security/cross-site-scripting/reflected) vulnerability in the search functionality.

To solve the lab, perform a cross-site scripting attack that calls the `alert` function.

# Pre-Requisite

# Solution

1. Copy and paste the payload into the search bar `<script>alert(1)</script>` and click search

If you would like to support me so that I can create more free content — [https://www.buymeacoffee.com/cyberw1ng](https://www.buymeacoffee.com/cyberw1ng)

Thank you for Reading!

Happy Hacking \~

`Author: Karthikeyan Nagaraj ~ Cyberw1ng`
Telegram Channel for Ethical Hacking Dumps — [https://t.me/ethicalhackingessentials](https://t.me/ethicalhackingessentials)
