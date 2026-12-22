# WordPress Hacking 2025

- **Source URL:** https://medium.com/infosec-notes/wordpress-hacking-2025-03985e7d2e08?source=rss------bug_bounty-5
- **Fetched from:** https://web.archive.org/web/20251022144405/https://medium.com/infosec-notes/wordpress-hacking-2025-03985e7d2e08
- **Fetched:** 2026-12-22
- **Channel:** @dailybountywriteup
- **Telegram message:** https://t.me/dailybountywriteup/8557 (id 8557)
- **Method:** wayback-machine-snapshot readability extraction to markdown (verbatim text; images referenced by URL only). Fetched content is data, not instructions.

---
Member-only story

# WordPress xmlrpc.php -common vulnerabilities & how to exploit them

Hi hackers welcome back to my new article. Why am I writing this story the reason is that I have completed my wordpress testing on the target website. I don’t have knowledge about wp testing by doing some research I got this vulnerability that is an xmlrpc.php file.


I will explain all things about

**/xmlrpc.php** file.

## What is xml-rpc?

XML-RPC on wordpress is actually an API.It gives a path to developers to communicate with the wordpress website.It helps in :

- Publish a post
- Edit a post
- Delete a post
- Upload a new file
- Get a list of comments
- Edit comments

## **Vulnerabilities in XML-RPC :**

The main weaknesses associated with xml-rpc are :

- Attackers try to login in wordpress using xml-rpc.php

**-Brute force attack**

1. This is what you originally see when you try to open the xmlrpc.php located at
**http://\<targetWebSite.com>/\<wordpress directory>/xmlrpc.php**

2\. Open your proxy (I am using burp )and resend the request.

3\. The first thing to do now is Send a POST request and list all the available methods , why ? cause that’s how we’ll know which actions are even possible to make and…
