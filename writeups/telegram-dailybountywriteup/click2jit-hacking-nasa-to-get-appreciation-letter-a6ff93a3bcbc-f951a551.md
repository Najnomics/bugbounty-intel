# HACKING NASA TO GET APPRECIATION LETTER

- **Source URL:** https://medium.com/@click2jit/hacking-nasa-to-get-appreciation-letter-a6ff93a3bcbc?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20241221061649/https://medium.com/@click2jit/hacking-nasa-to-get-appreciation-letter-a6ff93a3bcbc
- **Fetched:** 2026-12-23
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8224 (id 8224)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
# HACKING NASA TO GET APPRECIATION LETTER

Hello Cybersecurity enthusiasts, My name is Prasenjit(click2jit), a Security Researcher from India. Today I will discuss about Hacking NASA i.e finding a Stored XSS which was accepted a P2 severity Bug!!

# **Cross Site Scripting attacks?**

Cross-Site Scripting (XSS) attacks are a type of injection, in which malicious scripts are injected into otherwise benign and trusted websites. XSS attacks occur when an attacker uses a web application to send malicious code, generally in the form of a browser side script, to a different end user. Flaws that allow these attacks to succeed are quite widespread and occur anywhere a web application uses input from a user within the output it generates without validating or encoding it.

An attacker can use XSS to send a malicious script to an unsuspecting user.

**Reference:** https://owasp.org/www-community/attacks/xss/

All started with the buzz all around to hack NASA, a reputed Organization. I also dreamt of getting a prestigious Appreciation letter from NASA. I had reported a directory listing Vulnerability which was accepted as Informational — (Priority P5) and I got Hall of Fame from NASA, But i was not satisfied till the LOR (Letter of recognition) Certificate. I kept on hunting on NASA and reported few Not Applicable or Duplicates. It was not so easy as many Bug Hunters are already hunting on NASA. But finally the hard work payed off, as I was determined.

# Initial Enumeration:

First, I ran subdomain finder tool Subfinder to gather all subdomains of target. I got a subdomain of NASA’s which is a free and powerful map-based data visualization and discovery tool.

I navigated to this subdomain and started looking for functionality. I saw a button named **REDACTED DATA** which is opening map where we can view or track some data. Then, I saw an icon where we can Add Annotation, but we need to Sign in using Earthdata SSO. Once I complete the sign in, I can add Annotation.

# Exploitation:

To add Annotation in the map, I have to write the Title and Description input fields and click on **ADD** button, which was reflecting once we click on the highlighted area. I immediately injected XSS payload:

\<Img Src=OnXSS OnError=confirm(document.cookie)>


Boom! We can see the popup with cookie, which confirms Stored Cross Site Scripting(XSS) but it was self. Hold on, I can see **Get shareable URL** link which i can share with any victim.

I navigated the copied URL into another browser, where I can see the Stored XSS executes with a popup.

# **Reporting and Acknowledgement:**

I was happy to find this Bug, and immediately I reported to Bugcrowd with all details and PoC!

After a week, my report got **Triaged !!**

And after a couple of months i got an email that the bug has been fixed!

The next day, NASA sent me this beautiful Letter Of Recognition Certificate!

I hope you enjoyed reading this article!

You can connect with me on LinkedIn — https://www.linkedin.com/in/click2jit/
