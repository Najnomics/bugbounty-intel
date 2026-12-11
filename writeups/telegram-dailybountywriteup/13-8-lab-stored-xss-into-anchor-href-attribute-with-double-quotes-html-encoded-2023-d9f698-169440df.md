# 13.8 Lab

- **Source URL:** https://cyberw1ng.medium.com/13-8-lab-stored-xss-into-anchor-href-attribute-with-double-quotes-html-encoded-2023-d9f698f43817?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20240731002022/https://cyberw1ng.medium.com/13-8-lab-stored-xss-into-anchor-href-attribute-with-double-quotes-html-encoded-2023-d9f698f43817
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/4162 (id 4162)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# 13.8 Lab: Stored XSS into anchor href attribute with double quotes HTML-encoded | 2023

## This lab contains a stored XSS vulnerability in the comment functionality. To solve this lab, submit a comment that calls the alert function when the comment author name is clicked | Karthikeyan Nagaraj

2 min readOct 17, 2023

# Description

This lab contains a [stored cross-site scripting](https://portswigger.net/web-security/cross-site-scripting/stored) vulnerability in the comment functionality. To solve this lab, submit a comment that calls the `alert` function when the comment author name is clicked.

# Pre-Requisite

# Solution

1. Post a comment with a random alphanumeric string in the “Website” input, then use Burp Suite to intercept the request and send it to Burp Repeater.
2. Make a second request in the browser to view the post and use Burp Suite to intercept the request and send it to Burp Repeater.
3. Observe that the random string in the second Repeater tab has been reflected inside an anchor `href` attribute.
4. Repeat the process again but this time replace your input with the following payload to inject a JavaScript URL that calls alert:
5. `javascript:alert(1)`
6. Verify the technique worked by right-clicking, selecting “Copy URL”, and pasting the URL in the browser. Clicking the name above your comment should trigger an alert.

If you would like to support me so that I can create more free content — [https://www.buymeacoffee.com/cyberw1ng](https://www.buymeacoffee.com/cyberw1ng)

Thank you for Reading!

Happy Hacking \~

`Author: Karthikeyan Nagaraj ~ Cyberw1ng`
Telegram Channel for Ethical Hacking Dumps — [https://t.me/ethicalhackingessentials](https://t.me/ethicalhackingessentials)
