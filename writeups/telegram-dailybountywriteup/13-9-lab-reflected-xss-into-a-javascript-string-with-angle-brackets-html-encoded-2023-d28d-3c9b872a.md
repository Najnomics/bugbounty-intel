# 13.9 Lab

- **Source URL:** https://cyberw1ng.medium.com/13-9-lab-reflected-xss-into-a-javascript-string-with-angle-brackets-html-encoded-2023-d28dc4fe9a62?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240731002020/https://cyberw1ng.medium.com/13-9-lab-reflected-xss-into-a-javascript-string-with-angle-brackets-html-encoded-2023-d28dc4fe9a62
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/4169 (id 4169)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 13.9 Lab: Reflected XSS into a JavaScript string with angle brackets HTML encoded | 2023

## This lab contains a reflected XSS vulnerability in the search query tracking functionality where angle brackets are encoded. The reflection occurs inside a JavaScript string. To solve this lab, perform a cross-site scripting attack that breaks out of the JavaScript string and calls the alert function | Karthikeyan Nagaraj

2 min readOct 18, 2023

# Description

This lab contains a [reflected cross-site scripting](https://portswigger.net/web-security/cross-site-scripting/reflected) vulnerability in the search query tracking functionality where angle brackets are encoded. The reflection occurs inside a JavaScript string. To solve this lab, perform a cross-site scripting attack that breaks out of the JavaScript string and calls the `alert` function.

# Pre-Requisite

# Solution

1. Submit a random alphanumeric string in the search box, then use Burp Suite to intercept the search request and send it to Burp Repeater.
2. Observe that the random string has been reflected inside a JavaScript string.
3. Replace your input with the following payload to break out of the JavaScript string and inject an alert:
4. `'-alert(1)-'`
5. Verify the technique worked by right clicking, selecting “Copy URL”, and pasting the URL in the browser. When you load the page it should trigger an alert.

If you would like to support me so that I can create more free content — [https://www.buymeacoffee.com/cyberw1ng](https://www.buymeacoffee.com/cyberw1ng)

Thank you for Reading!

Happy Hacking \~

`Author: Karthikeyan Nagaraj ~ Cyberw1ng`
Telegram Channel for Ethical Hacking Dumps — [https://t.me/ethicalhackingessentials](https://t.me/ethicalhackingessentials)
