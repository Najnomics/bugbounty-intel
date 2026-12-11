# 13.25 Lab

- **Source URL:** https://cyberw1ng.medium.com/13-25-lab-reflected-xss-in-canonical-link-tag-2024-c4478a82b466?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240731002432/https://cyberw1ng.medium.com/13-25-lab-reflected-xss-in-canonical-link-tag-2024-c4478a82b466
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/5705 (id 5705)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 13.25 Lab: Reflected XSS in canonical link tag | 2024

## This lab reflects user input in a canonical link tag and escapes angle brackets. To solve the lab, perform a cross-site scripting attack on the home page that injects an attribute that calls the alert function. Please note that the intended solution to this lab is only possible in Chrome | Karthikeyan Nagaraj

# Description

This lab reflects user input in a canonical link tag and escapes angle brackets.

To solve the lab, perform a [cross-site scripting](https://portswigger.net/web-security/cross-site-scripting) attack on the home page that injects an attribute that calls the `alert` function.

To assist with your exploit, you can assume that the simulated user will press the following key combinations:

- `ALT+SHIFT+X`
- `CTRL+ALT+X`
- `Alt+X`

Please note that the intended solution to this lab is only possible in Chrome.

# Solution

1. Visit the following URL, replacing `YOUR-LAB-ID` with your lab ID:
[https://YOUR-LAB-ID.web-security-academy.net/?%27accesskey=%27x%27onclick=%27alert(1)](https://your-lab-id.web-security-academy.net/?%27accesskey=%27x%27onclick%3D%27alert%281%29)
2. This sets the `X` key as an access key for the whole page. When a user presses the access key, the `alert` function is called.
3. To trigger the exploit on yourself, press one of the following key combinations:

- On Windows: `ALT+SHIFT+X`
- On MacOS: `CTRL+ALT+X`
- On Linux: `Alt+X`

A YouTube Channel for Cybersecurity Lab’s Poc and Write-ups

Telegram Channel for Free Ethical Hacking Dumps

Thank you for Reading!

Happy Ethical Hacking \~

`Author: Karthikeyan Nagaraj ~ Cyberw1ng`
