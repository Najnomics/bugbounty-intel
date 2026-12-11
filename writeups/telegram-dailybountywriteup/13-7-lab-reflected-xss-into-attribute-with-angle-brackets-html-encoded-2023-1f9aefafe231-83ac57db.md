# 13.7 Lab

- **Source URL:** https://cyberw1ng.medium.com/13-7-lab-reflected-xss-into-attribute-with-angle-brackets-html-encoded-2023-1f9aefafe231?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240731002025/https://cyberw1ng.medium.com/13-7-lab-reflected-xss-into-attribute-with-angle-brackets-html-encoded-2023-1f9aefafe231
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/4153 (id 4153)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 13.7 Lab: Reflected XSS into attribute with angle brackets HTML-encoded | 2023

## This lab contains a reflected XSS vulnerability in the search blog functionality where angle brackets are HTML-encoded. To solve this lab, perform a cross-site scripting attack that injects an attribute and calls the alert function | Karthikeyan Nagaraj

2 min readOct 16, 2023

# Description

This lab contains a [reflected cross-site scripting](https://portswigger.net/web-security/cross-site-scripting/reflected) vulnerability in the search blog functionality where angle brackets are HTML-encoded. To solve this lab, perform a cross-site scripting attack that injects an attribute and calls the `alert` function.

# Pre-Requisite

# Solution

1. Submit a random alphanumeric string in the search box, then use Burp Suite to intercept the search request and send it to Burp Repeater.
2. Observe that the random string has been reflected inside a quoted attribute.
3. Replace your input with the following payload to escape the quoted attribute and inject an event handler:`"onmouseover="alert(1)`
4. Verify the technique worked by right-clicking, selecting “Copy URL”, and pasting the URL in the browser. When you move the mouse over the injected element it should trigger an alert.

If you would like to support me so that I can create more free content — [https://www.buymeacoffee.com/cyberw1ng](https://www.buymeacoffee.com/cyberw1ng)

Thank you for Reading!

Happy Hacking \~

`Author: Karthikeyan Nagaraj ~ Cyberw1ng`
Telegram Channel for Ethical Hacking Dumps — [https://t.me/ethicalhackingessentials](https://t.me/ethicalhackingessentials)
