# Creative Steps | Reflected XSS into HTML context with nothing encoded

- **Source URL:** https://gentilsecurity.medium.com/creative-steps-reflected-xss-into-html-context-with-nothing-encoded-0a30d4f2dc24?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20250713211750/https://gentilsecurity.medium.com/creative-steps-reflected-xss-into-html-context-with-nothing-encoded-0a30d4f2dc24
- **Fetched:** 2026-12-11
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/6266 (id 6266)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# Creative Steps | Reflected XSS into HTML context with nothing encoded

# Reflected XSS into HTML context with nothing encoded

**You can watch steps with video from here**

**In the realm of real-world information security, a profound understanding of security vulnerabilities and their exploitation is crucial for enhancing security measures. Practical exercises like labs provide a platform for testing skills and comprehending security enhancement. In this article, we’ll explore how to discover an XSS vulnerability in the search input field and how it can be exploited to display harmful alerts.**

**Scenario:**

**A challenge is presented to test an XSS vulnerability in the search input field on a web page. The researcher aims to exploit this vulnerability to display an alert on the webpage.**

**Steps:**

1. **Understanding the Objective:** The researcher begins by understanding how input is utilized on the web page and whether the input sent to the search box is directly displayed on the page or not.
