# arjuns guide to discovering hidden http parameters and bug bounty 678dc66763d7

- **Source URL:** https://medium.com/meetcyber/arjuns-guide-to-discovering-hidden-http-parameters-and-bug-bounty-678dc66763d7?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251116064628/https://medium.com/meetcyber/arjuns-guide-to-discovering-hidden-http-parameters-and-bug-bounty-678dc66763d7
- **Fetched:** 2026-12-12
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/11470 (id 11470)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# Arjun’s Guide to Discovering Hidden HTTP Parameters and Bug Bounty

## Tool for discovering hidden HTTP parameters in web apps (GET/POST, JSON, XML). Essential for Bug Bounty.

## What is Arjun?

Arjun is a specialized tool for discovering **hidden HTTP parameters** in web applications. Often, vulnerable parameters are not visible in the URL or in forms, but the application uses them internally in API calls, POST requests, or in poorly documented *endpoints*.

The detection of these parameters is crucial in the field of *Bug Bounty*, as they can be the key to exploiting vulnerabilities such as:

- SQL Injection
- XSS
- File Inclusion
- Open Redirect
- Privilege Escalation

Arjun automates this process using optimized *wordlists* and testing in both **GET** and **POST** requests, with support for formats like JSON, XML, and multipart/form-data.

## Installation and Requirements

To use Arjun, **Python 3.6 or higher** and **Git** must be installed on the system.
