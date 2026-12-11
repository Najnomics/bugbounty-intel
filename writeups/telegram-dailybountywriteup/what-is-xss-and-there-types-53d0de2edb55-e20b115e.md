# What is XSS and There types?

- **Source URL:** https://security-sphinx.medium.com/what-is-xss-and-there-types-53d0de2edb55?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20230428133350/https://security-sphinx.medium.com/what-is-xss-and-there-types-53d0de2edb55
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/2430 (id 2430)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# What is XSS and There types?

What is XSS


XSS is a type of web vulnerability that occurs when a web application takes input from a user and displays it on a web page without proper validation or encoding. It can allow an attacker to inject malicious code, such as a script or HTML, into the page, which is then executed by the victim’s web browser.

There are three types of XSS


- stored XSS
- Reflected XSS
- Dom Based XSS

Stored XSS


As the name says It stored xss which means you can save malicious javascript code in the server and when a user tries to open that file, comment, or profile where your malicious javascript code is stored it going to execute that javascript code in your victim's browser by using Stored you can stell cookies of your victim account, etc.

Reflected XSS


Reflected XSS occurs when the web application takes input from the user and reflects it to the user without properly encoding or validating it. The malicious code is included in the user’s input, such as in a URL or form input.

When the victim clicks on the link or submits the form, the malicious code is sent to the server, which then reflects it to the victim’s browser in the server’s response. The malicious code is then executed in the victim’s browser.

The malicious code can potentially steal sensitive data, such as session cookies, or take over the user’s session.

Dom Based XSS


DOM-based XSS is an attack that occurs when an attacker injects malicious code into the Document Object Model (DOM) of a web page, which is then executed by the victim’s browser. This attack can be particularly dangerous because it does not require the server to be compromised, and it can bypass traditional server-side XSS defenses.

To understand how DOM-based XSS works, it’s essential to understand what the DOM is. The DOM is a hierarchical representation of a web page’s structure, created by the browser. It allows scripts to interact with the HTML and CSS of a web page dynamically.

In a DOM-based XSS attack, the attacker injects malicious code into the DOM, typically through a vulnerable JavaScript function or event handler. The malicious code is then executed by the victim’s browser, which can result in the theft of sensitive information, such as login credentials or personal data.

If you found this article helpful, please consider supporting me by buying me a coffee.

Thank you for reading, and I look forward to sharing my knowledge with you all.
