# 13.13 Lab

- **Source URL:** https://cyberw1ng.medium.com/13-13-lab-stored-dom-xss-cross-site-scripting-2024-f4c9a21ea262?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240731002336/https://cyberw1ng.medium.com/13-13-lab-stored-dom-xss-cross-site-scripting-2024-f4c9a21ea262
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/5592 (id 5592)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 13.13 Lab: Stored DOM XSS Cross Site Scripting | 2024

## This lab demonstrates a stored DOM vulnerability in the blog comment functionality. To solve this lab, exploit this vulnerability to call the alert() function | Karthikeyan Nagaraj

2 min readMar 18, 2024

# Description

This lab demonstrates a stored DOM vulnerability in the blog comment functionality. To solve this lab, exploit this vulnerability to call the `alert()` function.

# Solution

1. Post a comment containing the following vector:
`<><img src=1 onerror=alert(1)>`
2. In an attempt to prevent XSS, the website uses the JavaScript `replace()` function to encode angle brackets.
3. However, when the first argument is a string, the function only replaces the first occurrence.
4. We exploit this vulnerability by simply including an extra set of angle brackets at the beginning of the comment.
5. These angle brackets will be encoded, but any subsequent angle brackets will be unaffected, enabling us to effectively bypass the filter and inject HTML.

A YouTube Channel for Cybersecurity Lab’s Poc and Write-ups

Telegram Channel for Free Ethical Hacking Dumps

Thank you for Reading!

Happy Ethical Hacking \~

`Author: Karthikeyan Nagaraj ~ Cyberw1ng`
