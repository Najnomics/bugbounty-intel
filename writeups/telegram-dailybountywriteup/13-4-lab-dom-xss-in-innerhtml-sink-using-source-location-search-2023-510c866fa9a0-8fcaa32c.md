# 13.4 Lab

- **Source URL:** https://cyberw1ng.medium.com/13-4-lab-dom-xss-in-innerhtml-sink-using-source-location-search-2023-510c866fa9a0?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240731002006/https://cyberw1ng.medium.com/13-4-lab-dom-xss-in-innerhtml-sink-using-source-location-search-2023-510c866fa9a0
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/4124 (id 4124)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 13.4 Lab: DOM XSS in innerHTML sink using source location.search | 2023

## This lab contains a DOM-based XSS vulnerability in the search blog functionality. It uses an innerHTML assignment, which changes the HTML contents of a div element, using data from location.search. To solve this lab, perform a XSS attack that calls the alert function

# Description

This lab contains a [DOM-based cross-site scripting](https://portswigger.net/web-security/cross-site-scripting/dom-based) vulnerability in the search blog functionality. It uses an `innerHTML` assignment, which changes the HTML contents of a `div` element, using data from `location.search`.

To solve this lab, perform a [cross-site scripting](https://portswigger.net/web-security/cross-site-scripting) attack that calls the `alert` function.

# Pre-Requisite

# Solution

1. Paste the payload into the Search box `<img src=1 onerror=alert(1)>`
2. Click “Search”.

The value of the `src` attribute is invalid and throws an error. This triggers the `onerror` event handler, which then calls the `alert()` function. As a result, the payload is executed whenever the user's browser attempts to load the page containing your malicious post.

If you would like to support me so that I can create more free content — [https://www.buymeacoffee.com/cyberw1ng](https://www.buymeacoffee.com/cyberw1ng)

Thank you for Reading!

Happy Hacking \~

`Author: Karthikeyan Nagaraj ~ Cyberw1ng`
Telegram Channel for Ethical Hacking Dumps — [https://t.me/ethicalhackingessentials](https://t.me/ethicalhackingessentials)
